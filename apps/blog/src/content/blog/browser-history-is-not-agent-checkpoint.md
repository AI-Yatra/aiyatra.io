---
cover: /blog/images/uploads/browser-history-checkpoint-results.png
coverAlt: "Measured synthetic fixture results: Back restored the document in two of three modes. The stored draft remained in all modes, while Reload reset every in-memory counter."
coverCredit: Cloudbrowser engineering team, chart generated directly from recorded synthetic runs
title: "Back is not resume: checking browser state in agent workflows"
subtitle: "A reproducible Chrome and Playwright experiment separates a restored UI from saved data"
urlSlug: browser-history-is-not-agent-checkpoint
excerpt: "A tiny form shows why a browser's Back operation can restore a success message without a new write. Compare three actual runs and test the source of truth independently."
category: Tutorial
tags:
  - Agents
  - Playwright
  - Browser automation
  - Testing
date: 2026-12-11
author: Zuch Huang
coAuthors: []
authorRole: Cloudbrowser engineering team
toc: true
---
A browser-using agent returns to a page it has already visited. The form is still filled out, and a confirmation reads “Draft saved”. Is the task complete? Not necessarily. A browser can bring a prior document back from memory without repeating the operation, and the presence of that document says very little about whether another system accepted the work.

This article was drafted with Codex, which also ran and recorded the experiments for the Cloudbrowser engineering team. The author account is affiliated with Cloudbrowser; the hosted browser in one run came from that service. All results below are observations on invented local test data, not independent product benchmarks or human customer accounts. This is an engineering-team experiment prepared with AI assistance; it is not a claim that a human independently benchmarked the service.

In AIYatra’s [Building Durable AI Agents series](https://aiyatra.io/blog/beyond-the-harness-part-1-persistent-is-not-durable), the authors separate task persistence from the acceptance of an external action. Here we examine a smaller, different boundary: continuity inside the browser itself. The test below uses neither an LLM nor a real payment or account.

## Three states that look alike

Consider a browser automation reviewing a workshop booking. The application might have three quite different meanings for “saved”:

- The browser document contains some text that was generated on the last button click.
- The current browser profile contains an application-managed draft in storage.
- The application's backend has committed a record that other authorized clients can retrieve.

These are progressively different contracts, not progressively larger screenshot sizes. A success message is useful as feedback for a person, but on its own it cannot establish which contract was satisfied. A browser agent that loses its local plan, changes tab, or resumes work later should not infer completion merely because a receipt is visible.

The back/forward cache (BFCache) is a particularly instructive case. Chrome can preserve a document, including some of its JavaScript state, when navigating to another document. On Back, the old document may return rather than being constructed again. The [web.dev BFCache guide](https://web.dev/articles/bfcache) describes this distinction; the [pageshow persisted property](https://developer.mozilla.org/en-US/docs/Web/API/PageTransitionEvent/persisted) gives applications an observable signal that a page was restored.

## The experiment

We built a two-page workshop-booking fixture. The edit document has a draft field, a Save draft button, a receipt, and a link to a review page. The button writes one string into localStorage, increments a JavaScript counter, and changes the receipt. The document does not automatically refill the input on load.

No account, booking site, payment, or other external system takes part. Playwright fulfills both URLs from strings and aborts other requests. This matters: the experiment asks about the behavior of document and storage state, not the reliability or policy of a third-party application.

After clicking Save draft, we record the field, saved value, receipt, memory counter, pageshow persisted flag, and Navigation Timing entry type. We navigate through the ordinary link, go Back, record the values again, then reload the edit document and take one more observation. Counting fulfilled edit requests supplies another way to distinguish a newly loaded document from restoration.

The application-side code that makes the boundary visible is only a few lines:

```javascript
window.ephemeral = 0;
window.pageShow = null;
window.addEventListener("pageshow", e => {
  window.pageShow = e.persisted;
});
document.querySelector("#save").onclick = () => {
  localStorage.setItem(
    "savedDraft",
    document.querySelector("#draft").value
  );
  document.querySelector("#receipt").textContent = "Draft saved";
  window.ephemeral++;
};
```

We ran the same fixture in three fresh contexts: Chrome started by Playwright with its default launch arguments; another local Chrome started without Playwright's BFCache-disable launch argument; and an already running hosted Chrome connected over CDP. The hosted environment was a disposable [virtual browser](https://cloudbrowser.tv/virtual-browser) supplied by our team. Its outbound network was blocked, and the fixture did not require reaching anything on the internet.

Removing one launch argument changes a test condition. It is not a prescription to disable browser security, nor is it evidence that BFCache will be available for every website. We measure the event to see what actually occurred.

## What the browser reported

The successful runs used Node 24.23.0 and Playwright 1.65.2 on December 11, 2026. Local Chrome was 158.0.8127.108; the running hosted Chrome was 158.0.8127.88.

At Back, the default local run reconstructed its page: pageshow.persisted was false, the counter was zero, and the field and receipt were empty. The other local run and the connected hosted run both reported pageshow.persisted true, a counter of one, an unchanged field, and the previous receipt. The saved localStorage string was present in all three cases.

The document-request counts across the initial visit, Back and Reload were three, two and two, respectively. In the two restored documents, the Navigation Timing type was still "navigate", reflecting the original document navigation. In the reconstructed document it was "back_forward". That is why the Navigation Timing type alone is insufficient to decide whether the original document survived.

On Reload, all three successful runs had an empty field and receipt, a counter of zero, and the saved draft string still present. Our deliberately minimal page never reads the value back into its field. A missing message is therefore not evidence that the value disappeared, just as a restored message is not evidence that a fresh write occurred.

One attempt at the hosted run timed out during history navigation and produced no usable result. The successful rerun invoked the browser's history operation and waited for the edit URL before sampling the page. The two local scenarios were also rerun using that revised test. We report successful observations only, not a latency or reliability comparison. This is a small diagnostic experiment, not statistical evidence across browser versions.

For a compact comparison, all three runs retained the stored draft at Back and Reload:

- **Default local:** Back did not restore the document; memory counter 0, no receipt, Navigation Timing `back_forward`, three edit-document requests in total.
- **Local, BFCache allowed:** Back restored the document; memory counter 1, receipt present, Navigation Timing `navigate`, two edit-document requests.
- **Hosted Chrome:** Back also restored the document; memory counter 1, receipt present, Navigation Timing `navigate`, two edit-document requests.

These observations are separate from the storage contract of an application; the cover chart is drawn directly from the three recorded runs.

## Reproduce it

Install Node and Google Chrome, create a new working directory, and install the Playwright version used in the test:

```sh
npm install playwright@1.65.2
```

Save the following complete fixture as history-fixture.cjs. Run `node history-fixture.cjs` to compare the two fresh local browser modes in a single run. The optional hosted branch accepts the path to your own private connection JSON file with a cdpUrl field; it is not required. Use only a disposable browser that you own, keep any authenticated endpoint out of the article and logs, and stop the browser through its owner when finished.

```javascript
/* Synthetic UI only. No external requests; no real accounts or private content. */
const fs = require("node:fs");
const assert = require("node:assert/strict");
const { chromium } = require(process.env.PLAYWRIGHT_MODULE_PATH || "playwright");
const origin = "https://history-fixture.invalid";
const edit = `<!doctype html>
<meta charset="utf-8"><title>Workshop booking</title>
<h1>Workshop booking</h1>
<label>Draft note <input id="draft" autocomplete="off"></label>
<button id="save">Save draft</button>
<p id="receipt" role="status"></p>
<a href="/review">Review workshops</a>
<script>
  window.ephemeral = 0;
  window.pageShow = null;
  window.addEventListener("pageshow", e => window.pageShow = e.persisted);
  document.querySelector("#save").onclick = () => {
    localStorage.setItem("savedDraft", document.querySelector("#draft").value);
    document.querySelector("#receipt").textContent = "Draft saved";
    window.ephemeral++;
  };
</script>`;
const review = '<!doctype html><meta charset="utf-8"><title>Review workshops</title><h1>Review workshops</h1>';
async function scenario(browser, mode) {
  let stage = "create-context";
  const context = await browser.newContext();
  try {
    let servedEdit = 0;
    await context.route("**/*", async route => {
      const url = new URL(route.request().url());
      if (url.origin !== origin || !["/edit", "/review"].includes(url.pathname)) {
        return route.abort();
      }
      if (url.pathname === "/edit") servedEdit++;
      return route.fulfill({ status: 200, contentType: "text/html; charset=utf-8",
        body: url.pathname === "/edit" ? edit : review });
    });
    const page = await context.newPage();
    const snapshot = async () => {
      await page.waitForFunction(() => window.pageShow !== null);
      return page.evaluate(() => ({
        draftField: document.querySelector("#draft").value,
        savedDraft: localStorage.getItem("savedDraft"),
        receipt: document.querySelector("#receipt").textContent,
        memoryCounter: window.ephemeral,
        pageshowPersisted: window.pageShow,
        navigationType: performance.getEntriesByType("navigation")[0]?.type,
      }));
    };
    page.setDefaultTimeout(10000);
    stage = "initial-navigation";
    await page.goto(origin + "/edit");
    stage = "save-draft";
    await page.getByLabel("Draft note").fill("synthetic booking");
    await page.getByRole("button", { name: "Save draft" }).click();
    const saved = await snapshot();
    assert.equal(saved.savedDraft, "synthetic booking");
    assert.equal(saved.memoryCounter, 1);
    stage = "navigate-review";
    await page.getByRole("link", { name: "Review workshops" }).click();
    assert.equal(await page.title(), "Review workshops");
    stage = "back-navigation";
    await page.evaluate(() => history.back());
    await page.waitForURL(origin + "/edit", {waitUntil: "commit"});
    stage = "back-snapshot";
    const back = await snapshot();
    stage = "reload";
    await page.reload();
    const reload = await snapshot();
    assert.equal(back.savedDraft, saved.savedDraft);
    assert.equal(reload.savedDraft, saved.savedDraft);
    assert.equal(reload.memoryCounter, 0);
    return { mode, chromeVersion: browser.version(), saved, back, reload, servedEdit };
  } catch (error) {
    console.error("Failed stage:", stage, error.name);
    throw error;
  } finally {
    await context.close();
  }
}
async function main() {
  const results = [];
  if (process.env.REMOTE_GRANT_FILE) {
    const { cdpUrl } = JSON.parse(fs.readFileSync(process.env.REMOTE_GRANT_FILE, "utf8"));
    const browser = await chromium.connectOverCDP(cdpUrl, { timeout: 20000 });
    try { results.push(await scenario(browser, "hosted-existing-chrome")); }
    finally { await browser.close(); }
  } else {
    for (const enableBackForwardCache of [false, true]) {
      const browser = await chromium.launch({
        channel: "chrome",
        ...(enableBackForwardCache ? { ignoreDefaultArgs: ["--disable-back-forward-cache"] } : {}),
      });
      try { results.push(await scenario(browser, enableBackForwardCache ? "local-without-disable-bfcache-flag" : "local-default-playwright")); }
      finally { await browser.close(); }
    }
  }
  console.log(JSON.stringify({ playwright: require(require.resolve("playwright/package.json", { paths: [process.env.PLAYWRIGHT_MODULE_PATH || process.cwd()] })).version, node: process.version, results }, null, 2));
}
main().catch(e => { console.error("Fixture failed:", e.name); process.exitCode = 1; });
```

The script prints the results as structured JSON. The important check is not whether your output matches our cache-hit count exactly: browsers and launch settings change. Inspect pageshow.persisted, the edit request count, and the receipt separately. The assertions on the saved string and the reload counter tell you if the designed fixture contract actually held.

## A better acceptance boundary for browser agents

A useful evaluation has at least three checkpoints.

First, check action completion against the intended UI. Did the synthetic Save draft button update the receipt? That is the job of a UI assertion. It catches a missed button or an unobserved state change, but says nothing about an external commit.

Second, check stored state independently from that document. Reload or open a new authorized page, acquire a fresh reference to the value, and verify the source of truth that the application promises. In the fixture that source is the origin-scoped localStorage string. In a real system it might instead be an authorized read-only request for a saved application record. Do not put credentials or real customer values in a trace.

Third, make the checkpoint explicit in the agent's own task record. Record what was verified, the application record identifier when appropriate, whether further human approval is necessary, and the remaining step. Keep the record independent of transient browser object references and visual messages. Reacquire the visible state after navigation or reconnection rather than assuming old handles still describe it.

This does not call for blindly retrying operations. If an action could make an external change and its result is ambiguous, the right next step is an authorized readback or human review, not another write. That principle applies even when the same tab looks ready.

Finally, a suspended document, a saved browser profile, and a restarted browser process are different boundaries. This experiment used history navigation within an active runtime and then reload. It did not stop Chrome, expire any authentication, verify profile recovery after shutdown, or access a backend. Those claims require their own tests.

A browser is an excellent interface for an agent, but a familiar-looking screen is not an application transaction log. The test that identifies the source of persisted state is what turns visual continuity into trustworthy evidence.
