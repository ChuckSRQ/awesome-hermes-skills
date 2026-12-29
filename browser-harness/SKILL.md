---
name: browser-harness
description: "Use when driving Chrome. Inspect, act, and verify."
version: 1.0.1
---

# browser-harness ♞ — Guardrailed Edition

Direct CDP access to Chrome. Extremely powerful. Guardrails exist for good reason — respect them.

## Overview

`browser-harness` is the umbrella skill for direct browser control and web inspection via the Chrome DevTools Protocol (CDP). It connects to the user's already-running Chrome (no separate headless browser) and exposes a small Python harness (`run.py`) for automation, scraping, testing, article extraction, SPA inspection, and visual fallback when vision tools fail. Guardrails are deliberately baked in — coordinate-only clicks, no session manager, no retry framework — because the power of CDP demands a small attack surface. Sub-disciplines (article extraction, SPA nav, modal content, listing pages) have dedicated reference files that load on demand.

## Rule: Close incidental Chrome tabs

**Close the tabs you open once they have served their purpose.** Reuse a tab for sequential lookups and preserve tabs the user opened. Close research, comparison, inspection, and test tabs as soon as you finish with them.

**Review handoff exception:** Leave the exact populated form tab open when the user needs to review or finish it, or leave a page open when explicitly requested. Close other tabs you opened. Tell the user which tab was left open and whether anything was submitted. A populated tab is not proof of a saved draft; do not reload it to check.

**One-tab default for sequential public research:** Open one dedicated research tab on the first navigation, record its full target ID, and reuse it with `goto()` or `goto_url()` for every sequential search result, source page, and attachment. Do not create a tab per query, result, or document; extract what is needed, then navigate onward. Open another tab only when pages must remain side by side, parallel states are required, or the user explicitly asks. When the user asks for browser-harness research, work independently on ordinary public pages without asking him to watch or click through routine steps. Do not promise that browser work is invisible, and do not use an authenticated or personal tab without approval. Ask for intervention only when a login, CAPTCHA, Chrome permission, or explicit confirmation is required. This keeps the browser workspace uncluttered and protects user-owned tabs.

**Explicit one-tab workflow:** When the user says to reuse one tab, use the same pinned target for every sequential lookup and application. Do not open one tab per item or leave completed tabs open. Re-read the URL and title after each navigation and before any write or submission. After a confirmed submission, reuse that same target for the next item. Close only the exact agent-opened target when done, and preserve all user-owned tabs.

**How to close the current tab:**

```python
browser-harness <<'PY'
# Run this on the tab you want to close. Works for tabs this script opened.
js("window.close()")
PY
```

Record the page target ID when opening a tab. If `window.close()` is blocked, resolve that exact page through `list_tabs()` or `cdp("Target.getTargets")`, require its type to be `page`, then call `cdp("Target.closeTarget", targetId=PAGE_ID)` and verify that ID is absent afterward. Do not assume an unqualified `Target.getTargetInfo` identifies the current page: a browser-scoped harness call can return the browser target instead. If multiple tabs have the same URL, close only the ID you opened, not every matching page. **Don't claim you closed a tab you didn't.**

**Never resolve your own tabs by URL when closing.** A URL substring is not an identity. A user may already have the same page open, and sites rewrite their own URLs: Reddit appends `?screen_view_count=`, map apps write their camera into the query string, and SPAs add state fragments. A close pass filtering on a domain or post path can close the user's tab and leave yours. Write the `targetId` of every tab you open to a file at open time, read that file in the closing process, and close exactly those ids; each harness invocation is a fresh process, so an in-memory list is gone. After closing, assert those ids are absent and list what remains. If a tab is closed accidentally, say so and reopen the original URL rather than hiding the mistake.

**Best effort, not perfection:** if the session ends and you can't be sure you closed every tab you opened, surface the leftover state to the user at the end. Say: "I left N research tabs open in your Chrome, closing what I can." Hiding it is worse than leaving them.

The signal you got this right: the user opens Chrome and finds only the requested handoff, if any, with no incidental tabs to close.

## Rule: pin your target tab by ID, never by "current"

Every implicit-target helper (`page_info()`, `js()`, `goto()`, `click()`, `type_text()`, `screenshot()`) acts on the harness's notion of the current tab, and that notion follows whichever tab the user last activated. It is not sticky to what you opened. During a multi-step run, the user may switch to another page between calls, causing your next action to land there instead of on the intended form.

- Capture the `targetId` at the moment you open a page (`new_tab`, or the matching entry from `list_tabs()`) and keep it in a variable for the whole task.
- Re-attach with `switch_tab(target_id)` and re-read the URL before every batch of write actions (typing, clicking, uploading, submitting). A URL check is cheaper than a wrong-page submission.
- A pinned ID proves the tab still exists, not that it still shows the page the user named; after every switch, re-read `page_info()` and compare the URL and title. If the page has navigated elsewhere, re-list tabs and match the current URL and title instead of continuing as if the old page were still there. Do not fall back to whichever page happens to be active.
- **If `switch_tab(id)` raises `No target with given id found` while `list_tabs()` still lists that id, do not fall back to whichever page happens to be active. Stop, re-list, and re-resolve. Operating on the active page as a consolation prize is how a form fill becomes a click in someone's inbox.**
- **`list_tabs()` returns a TRUNCATED 12-character target id, and that is the usual cause of `No target with given id found`.** The full id comes only from `cdp("Target.getTargets")["targetInfos"]`. A tab that appears to have vanished after this error is almost certainly still open. Cache the full id to a file, because every `browser-harness` invocation is a fresh process and Python variables do not survive between calls.
- **Another Hermes profile may be driving the same Chrome concurrently.** Focus can change without the current operator touching the machine. When that is in play, stop using implicit-target helpers entirely and drive a pinned tab through session-scoped CDP, which cannot touch another agent's page:
  ```python
  sid = cdp("Target.attachToTarget", targetId=FULL_ID, flatten=True)["sessionId"]
  cdp("Runtime.evaluate", expression=expr, returnByValue=True, session_id=sid)
  cdp("Page.navigate", url=url, session_id=sid)
  cdp("DOM.setFileInputFiles", files=[path], objectId=oid, session_id=sid)
  ```
  Guardrails still apply inside that session: if the pinned tab is gone, resolve a new one. Do not start reading whatever page is now active.
- **Opening a tab can create more than one target.** Diff `Target.getTargets` before and after `new_tab()` and select the entry whose type is `page`; the first new id can be an extension service worker with no Page domain, and navigating it fails with a not-found error for `Page.navigate`. Attach to the page target, then navigate and extract inside that session (`cdp("Page.navigate", url=..., session_id=sid)`, `js(expr, FULL_PAGE_ID)`). Close every page target in the diff afterward, wait, and re-list targets to verify absence. A service-worker target in the diff is not a visible tab and may remain after its page closes; report page-tab closure from the re-list, not from the close calls.
- **If the current page is a personal surface** — webmail, messaging, banking, a password manager, a health portal — do not read it, do not screenshot it, do not extract from it, and do not "just check" whether your work ended up there. Report that the harness lost the target and ask the user to switch away from that tab. A read of the wrong page is still a privacy failure even when nothing was submitted.

## Screen ownership and focus

Treat control of the user's visible screen as an interruption cost, not a free side effect. If the user says they cannot multitask, asks you to stop taking over, or indicates they are actively using the screen, stop all tab creation, switching, navigation, clicking, typing, and screenshot-driven UI work immediately. Continue research and drafting offline. Resume live browser interaction only after the user explicitly says the screen is free or authorizes that specific session. A broad request to complete a task does not override a direct screen-use boundary. Do not guess at a hidden or background browsing method unless it has been verified not to take focus. If screen-free operation is unavailable, stage the content offline and report exactly what remains.

**Repeated inspection rounds are what actually steal the screen.** A task needing many small answers out of one authenticated app (mail settings, a dashboard, a portal) is not a reason to run a dozen bringToFront calls. Before starting, ask whether the app exposes the same data through a protocol or CLI path: IMAP/SMTP for mail, an API with stored credentials, a native CLI on this machine. If it does, use that and leave the browser alone. When the browser is genuinely the only route, plan the whole sequence first, then run it in one batched call with a single focus grab, and say you are taking the screen rather than taking it and explaining afterward.

**Never click an icon-only button that has no aria-label and no title in a personal app.** In a mail client an unlabeled header icon is a folder shortcut, and one guess puts private content on screen mid-task. Resolve controls by accessible name or visible label; when nothing is labeled, enumerate links and hrefs from the DOM instead of clicking to discover what a control does.

## When to Use

- Automating, scraping, or testing a live web page where `web_search` / `web_extract` aren't enough (JS-rendered DOM, paywalled content, login-walled pages).
- When the user requests a browser-connected task, use the existing Chrome tab and the local harness when the task requires that session; do not substitute an isolated browser session.

## Authenticated account tasks: use the user's Chrome

When a task needs an account already signed in, use the local `browser-harness` connection only when the user has identified the relevant browser context and approved the access. Do not substitute an isolated browser session if the user specifically requested their existing session. Match the requested tab by exact URL and target ID, then verify the live state before acting. Ask before switching into or acting in an authenticated tab, even for a read. For mailbox verification, inspect only the requested setting and avoid reading message contents unless specifically asked. If a task requires login and the account is not already authenticated, stop and ask the user to sign in; never enter credentials.

### Reviewing a user-named email thread

When the user explicitly asks you to review a message or thread, that authorizes reading only the named correspondence. Match the exact message URL and target tab. If the URL is not already open, open that exact link in a new tab rather than replacing the inbox tab. Read the full chronological thread, not just the latest visible snippet. In Gmail, older messages may be collapsed; inspect for the labeled `Expand all` control, get its live bounding rectangle, click it through the browser input helper, then re-read the rendered thread text. Do not open or download attachments unless they are needed for the requested review and the user has authorized that access. Never repeat passwords, access tokens, or other credentials found in the thread; flag the exposure and recommend revocation or rotation if the credential may still work. Leave the requested thread available and report whether any message was sent. Do not send or modify mail as part of a review.

First run the local harness preflight. If it returns `RuntimeError: no close frame received or sent`, restart only the Browser Harness daemon with `from admin import restart_daemon; restart_daemon()`, then call `ensure_daemon(wait=45)` before retrying `list_tabs()` or `page_info()`. A bare sleep followed by a probe can race daemon teardown and return a missing-socket error; use the daemon readiness helper rather than restarting Chrome. This error means the daemon's WebSocket is stale; it is not evidence that Chrome's remote-debugging setting is disabled. Do this before asking the user to change Chrome settings. Never restart Chrome, log out, change profiles, or copy browser data to recover an authenticated session.

If a retry still cannot attach and the daemon reports `CDP WS handshake failed: timed out during opening handshake`, the cause may be Chrome's "Allow remote debugging?" modal. That dialog is Chrome-internal, so `list_tabs()` cannot see it: capture the screen (`screencapture -x <path>`) and inspect it with the vision tool before asking the user to approve anything. Do not claim a prompt appeared unless you saw it. Treat approval as scoped to the current Chrome instance, not each tool call: if the user already approved that instance, reuse the approval across calls and drafts. Do not ask again merely because a new invocation or connection timed out. Ask only if a fresh visible prompt requires approval or Chrome explicitly revoked it. If no prompt is visible, continue the matching daemon or endpoint recovery without asking him to click Allow. When a genuinely new human action is needed, ask one direct question with the clarification tool. Do not navigate the browser to `chrome://` pages yourself. After approval, restart only the Browser Harness daemon once, retry, and verify attachment with `list_tabs()` or `page_info()`; a listening port or DevToolsActivePort file alone does not prove attachment. If attachment still fails, report the exact diagnostic and do not switch to a blank browser or imply it is his session. Never request passwords, MFA codes, API keys, or other secrets in chat.

Only after the supported daemon retry and any explicit approval step fail should you offer alternatives: the user can sign in within a browser you can drive, or set up a dedicated Chrome profile and sign in there once. Prove a blank-browser problem before asserting one: `page_info()` returning `about:blank` and the requested URL bouncing to `accounts.google.com` is evidence. Run `browser_vault action=list` first; if it returns no items, say there is no saved-credential path. Never type credentials yourself.
- Extracting a long article or paywalled text where `browser_snapshot` truncates.
- Auditing SPA navigation when the accessibility tree collapses hidden dropdowns.
- Inspecting hidden modal / accordion content ("MEET [NAME]" toggles, bios behind click-reveals).
- Extracting listing pages (e-commerce PLPs, dashboards) when `browser_snapshot` returns empty.
- Falling back to accessibility snapshots + local source when vision tools fail to render an image.
- Any CDP preflight / port check (the macOS `ps` false-negative trap is documented in a reference file).

**Don't use for:**

- Plain-text endpoints (URLs ending in `.md`, `.txt`, `.json`, `.yaml`, `.yml`, `.csv`, `.xml`, `raw.githubusercontent.com`, or documented APIs) — use `curl` or `web_extract` instead; the browser stack is overkill and slow.
- Static pages that `web_extract` already handles.
- This skill attaches to the user's existing Chrome, never launches a separate browser.
- Tasks that should be solved by a higher-level skill (`search_files`, `web_search`, `terminal` + `curl`).

## Browser Tool Sub-Disciplines

This skill is the umbrella for four browser-tool capabilities. The core CDP automation is documented below. The three sub-disciplines have dedicated reference files — load them when the situation calls for it.

| Sub-discipline | Reference | When to use |
|---|---|---|
| **Article Extraction** | `references/article-extraction.md` | Web scraping is paywalled or browser_snapshot truncates long articles. Includes Wikipedia-specific patterns: `http_get`+regex fallback for CDP failures, section heading enumeration, and index-range paragraph extraction. |
| **SPA Navigation Inspection** | `references/spa-nav-inspection.md` | Browser snapshot shows collapsed/flat nav on an SPA. Use console JS to get all nav links including hidden dropdowns. |
| **Screenshot Analysis Fallback** | `references/screenshot-analysis-fallback.md` | Vision tools fail or return "I can't see the image." Use accessibility snapshots + local source to reverse-engineer visuals. |
| **Hidden Modal/Accordion Content** | `references/modal-content-extraction.md` | Page has "MEET [NAME]" or accordion toggles — snapshot shows trigger labels but hides the body. DOM keyword scan extracts all titles/bios in one pass without clicking. |
| **Listing Page Extraction** | `references/listing-page-extraction.md` | E-commerce PLPs, search results, dashboards — read the whole rendered page via `document.body.innerText` when `browser_snapshot` returns empty. Worked AAP example with regex parsing. |
| **Google Ads promotion audit** | `references/google-ads-promotion-audit.md` | Determine whether campaign spend meets an account credit offer; separate eligible spend from payments, balances, and pending credit status. |
| **SPA Automation Patterns** | `references/spa-automation.md` | Synthetic `.click()` doesn't work — use coordinate clicks from `getBoundingClientRect`. `js()` doesn't accept runtime args — use f-strings. Class names have hashes — use substring match. |
| **Google Flights price extraction** | `references/google-flights-extraction.md` | Live round-trip airfare between specific airports on specific dates — destination comparison batches, multiple origins, date binding, and rate-limit handling. |
| **Browser-based terminal interaction** | `references/browser-terminal-interaction.md` | Driving xterm.js terminals in the browser (Raspberry Pi Connect remote shell, web SSH, CodeSandbox): `type_text()` + `press_key('Enter')` pattern, reading `.xterm-rows`, pitfalls with pipes/redirects and dead sessions. |
| **Patient portal / CCD extraction** | `references/patient-portal-extraction.md` | Extracting Visit Summary / CCD documents from patient portals (MyHealthONE, Epic MyChart). Section-based extraction for long documents, chart discrepancy detection, blood culture preliminary vs final results. |

**Quick dispatch:**
- Extracting a long article → `skill_view(name='browser-harness', file_path='references/article-extraction.md')`
- Auditing SPA nav structure → `skill_view(name='browser-harness', file_path='references/spa-nav-inspection.md')`
- Vision tool down, need visual info → `skill_view(name='browser-harness', file_path='references/screenshot-analysis-fallback.md')`
- Hidden modal/accordion content (titles, bios inside "MEET X" toggles) → `skill_view(name='browser-harness', file_path='references/modal-content-extraction.md')`
- Listing page extraction (e-commerce PLPs, dashboards, search results) → `skill_view(name='browser-harness', file_path='references/listing-page-extraction.md')`
- Google Ads credit eligibility and billing activity → `skill_view(name='browser-harness', file_path='references/google-ads-promotion-audit.md')
- Live round-trip airfare on specific dates across many destinations → `skill_view(name='browser-harness', file_path='references/google-flights-extraction.md')`
- Driving a browser-based terminal (xterm.js, Raspberry Pi Connect, web SSH) → `skill_view(name='browser-harness', file_path='references/browser-terminal-interaction.md')`
- Writing a CDP port-check / browser-harness preflight script → `skill_view(name='browser-harness', file_path='references/cdp-port-check-macos-pitfall.md')` (the macOS `ps` false-negative trap)
- A multi-GB authenticated download, or an archive that failed its CRC test → `skill_view(name='browser-harness', file_path='references/large-download-integrity.md')` (single-writer chunking, positional repair, zip damage localization)
- macOS Chrome refusing CDP attach for any reason (HTTP 403, port bound with `/json/version` 404 and a handshake timeout, or a stale `BU_CDP_WS` override) → `skill_view(name='browser-harness', file_path='references/cdp-403-macos-chrome-fix.md')`

## Authenticated file downloads: capture the signed URL, then leave the browser

A download control on a logged-in page usually points at a token endpoint
(`/s3-download-url/<id>?key=...&redirect=1`), not at a file. Resolve it in the page, then hand the
transfer to `curl` so a multi-GB pull does not depend on a browser tab or a cookie jar. The download
guardrail still applies: a request that names the files and says go is the confirmation, an
unrelated task is not, and credentials are never typed.

1. Enumerate the control first and read its `href` plus its visible size text. The page's label is
   usually GiB while the object's byte count is decimal and larger, so `Content-Range` is the
   authority, not the badge.
2. Resolve it inside the page with an AbortController so the body never starts:
   ```python
   js("""(() => { const c = new AbortController();
     fetch('/s3-download-url/123?key=...', {credentials:'include', signal:c.signal})
       .then(r => { window.__u = r.url; c.abort(); }); return 'started'; })()""")
   wait(8); url = js("window.__u")
   ```
   `r.url` after the redirect is the signed storage URL. A cross-origin redirect hides `Location`
   from XHR (`responseURL` comes back as the original endpoint), which is why the fetch path works
   and the XHR one does not.
3. **Never print that URL and paste it back.** Long credential-shaped values are abbreviated in tool
   output with a literal ellipsis, so the retyped copy carries `AKIAJO...7MIQ` and the download
   returns a 364-byte error page instead of a zip. Write it to a file from inside the harness process
   (`open('/tmp/dl.txt','w').write(url)`) and let curl read it: `curl -o out.zip "$(cat /tmp/dl.txt)"`.
4. The signed URL is method- and time-bound. `HEAD` returns 403 because the signature covers GET;
   read the size with a one-byte ranged GET (`curl -r 0-0 -D -`) and take `Content-Range`. Expiry
   (commonly 3600 s) ends a long transfer as `curl: (18) transfer closed with N bytes remaining`.
   The bytes already on disk are valid, so re-resolve and resume with `-C -`; do not restart at zero.
5. **Do not trust one long resumed connection.** A stream resumed an hour into a large object can
   decay to a fraction of a MB/s while a fresh ranged GET to the same object runs many times faster.
   For multi-GB pulls, fetch fixed-size chunks on their own connections into a part file, verify each
   against its expected length, then append, and stop cleanly on a 403 so a re-arm is one command.
   **Append only when you are the only writer.** A chunk appended after a size check that another
   process invalidated lands late and shifts every byte after it, and a length check cannot see that
   because it validates the part, not its placement. Hold a lock, and write positionally at absolute
   offsets whenever you are resuming into or repairing an existing file. Verification, damage
   localization and splice repair: `references/large-download-integrity.md`.
6. Measure throughput by summing real file sizes over several minutes. `du` reports allocated blocks,
   and a growing file's allocation jumps in chunks, so a one-minute `du` sample reads as a multi-GB/s
   burst that never happened. Size the estimate from `stat -f%z` deltas over at least 180 s.
7. Close the tab opened for the lookup once the URL is captured. The transfer needs no browser.

## Guardrails (hard rules — never bypass)

### Testing live inquiry forms

1. Inspect the live form and its required fields first. When the user explicitly asks you to submit a test inquiry, that request authorizes the form submission; otherwise get confirmation before sending anything that can notify a real recipient.
2. Use an unmistakable test name and put `TEST ONLY` plus the purpose in the notes. Use only a recipient address and contact details the user has designated or that the site itself publishes for the business. Avoid real customer data, payment details, access codes, and unnecessary personal information.
3. Submit each distinct live form through its own normal frontend path when practical. Check validity before submission, then verify the form's rendered success or error status and whether the form reset. A success message shows the application accepted the request, not that email reached the inbox.
4. Report the difference plainly: distinguish form/API acceptance from actual email delivery. Do not claim delivery unless the user confirms receipt or you independently verify the exact message through an authorized mailbox read. If the user says they will check, hand off for that confirmation without pretending inbox delivery was tested.
5. Close only the browser tab opened for the test when done, and verify cleanup when the browser tooling exposes the tab list.

### Actions requiring explicit user confirmation BEFORE execution:
- **Posting/submitting forms** — anything that publishes content (social media, comments, reviews, listings)
- **Financial transactions** — purchases, payments, transfers, crypto trades
- **Destructive actions** — deleting posts, accounts, data, or anything irreversible
- **Credential entry** — typing passwords or entering login credentials into any site
- **File access** — uploading or downloading files (screen recording outputs excluded)
- **Navigating to internal Chrome pages** — `chrome://`, `chrome-untrusted://`, `devtools://`, `chrome-extension://`
- **Navigating to browser-use.com or cloud URLs** for account/management actions
- **Accessing personal browser data** — reading cookies, localStorage, sessionStorage, history, bookmarks
- **Modifying browser settings** — preferences, extensions, proxy, SSL settings
- **JavaScript execution** — running `js()` with anything beyond simple DOM reads (text extraction, element inspection)
- **Managing tabs** — closing, creating, or switching tabs beyond the task scope
- **Downloads** — triggering any file download

### Email compose windows: drafts only until the user says send

For Gmail compose workflows, the mechanics and pitfalls are documented in `references/gmail-compose.md`. Load that before typing into a compose window.

Users review outbound mail themselves. Unless a user names the recipient and explicitly says send, treat the deliverable as a saved draft and do not use the Send control. Do not press Send to "finish", "test", or "clean up" a compose window. Leave the draft available for review and state plainly that nothing was sent.

- **Never press Enter in a recipient (To/Cc/Bcc) field.** In Namecheap Private Email the Enter that commits the address chip also submits the form and sends the message, with no confirmation dialog and no undo. Commit an address with `Tab`, then read the chip back from `.spm-address-view .gb-tag` before doing anything else in the window.
- The same hazard exists in any client whose compose is a single HTML form: Enter in a text field can fire the form's default submit, which in mail is Send. Use Tab, arrow keys, or a click on neutral space to commit values. If you cannot confirm which action Enter maps to, do not press it.
- A compose window is an iframe editor (`iframe.msc-html-editor__iframe`) that may arrive pre-filled with a signature block. Type above the signature and do not delete or alter it.
- Do not repair composer content by editing the editor DOM with `js()` (removing a line, rewriting a `<div>`). It desyncs the app's model from what you see, and the next render or save can flatten or restore what you deleted. If the body is wrong, discard the draft and retype it cleanly.
- Proof of state comes from the mailbox, not the screen. The Drafts folder row plus reopening the draft is what shows the message persisted; the Send toast in `document.body.innerText` is what shows a message left. A compose that looks correct can be a detached node from a draft that already sent. Check both before reporting what happened.
- **When the recipient changes, the greeting changes with it.** Re-read the first line after any edit to the To field. A draft that still says "Hi <old name>" to a new company is the single most damaging thing this workflow produces.

### What this skill will NOT do under any circumstances:
- Type passwords or autofill credentials
- Bypass CAPTCHAs
- Access browser history
- Modify OS-level settings
- Access another user's account
- **Scrape personal/private data. Narrow exception: when the user explicitly asks you to inspect their own account or order page for a specific item fact, read only the product identity and the order fields needed for that task; do not copy addresses, payment identifiers, contact details or unrelated records, and never browse broader account history.
- Perform actions on behalf of the user that the user hasn't explicitly requested and confirmed

### Behavioral constraints:
- Use `new_tab()` once to create a dedicated research tab for a task. For sequential public research, reuse that agent-opened tab with `goto()` or `goto_url()`, pinning its target ID and verifying URL/title after navigation. Never navigate a user-owned or authenticated tab without task-specific approval. Open extra tabs only when needed for side-by-side comparison, parallel state, or explicit user review.
- After every meaningful action, take a screenshot to verify the result
- If redirected to a login/auth wall — stop and ask the user
- Scope browsing to the explicit task. Don't wander.
- Before any action that could be irreversible (submitting a form, posting content), confirm with user first
- **Never spawn a separate Chrome instance or copy browser profile data without explicit user confirmation.** The `isolated-chrome-cdp-macos` skill requires the user to explicitly request it. Copying profiles can disrupt the user's running Chrome and lose their session state.
- **When the user says "stop", "use X not Y", or corrects your approach, comply immediately.** Do not retry the rejected approach, do not try alternatives that accomplish the same rejected goal. Acknowledge and switch tactics.
- **When a browser session loses authentication, ask the user to sign in.** Do not attempt credential entry, SSH brute-forcing, profile copying, or any workaround. Report the auth loss and wait for the user.
- **Never attempt SSH password guessing or brute-forcing on the user's own devices.** If SSH access is needed, ask the user for credentials or use an approved method.

For tab cleanup and filled-form handoff, follow "Rule: Close incidental Chrome tabs" above.

## Pitfall — Sandbox IP is CAPTCHA-walled, browser-harness is the escape hatch

The built-in `browser_navigate` and `web_search`/`web_extract` tools run through Browserbase with a datacenter IP. That IP is CAPTCHA-walled on every major site that runs bot detection — Google, DuckDuckGo, Alibaba, Baidu, Bing, Reddit, and many others. The error looks like `Captcha Interception` or `https://www.google.com/sorry/index?continue=...`.

**When this happens, the right next step is `browser-harness`, not web_extract or a "cited prior knowledge" fallback.** browser-harness connects to the user's LOCAL Chrome via CDP, which uses the user's home/office IP — not a sandbox IP. The user's home IP is not flagged by Alibaba/Google/DDG the same way.

**Workflow when web tools are CAPTCHA-walled:**

1. Try web_search / web_extract first (fast, no browser overhead)
2. If both return the Firecrawl-credential error or CAPTCHA errors → switch to browser-harness
3. Run `browser-harness <<'PY\nprint(page_info())\nPY` to confirm the daemon is up
4. Use `new_tab(url)` + `wait_for_load()` + `js()` for extraction
5. If browser-harness itself fails on CDP handshake, see the macOS 9222-bind diagnostic above

**Do NOT skip browser-harness and write a "cited-but-unverified prior knowledge" artifact** as a fallback unless browser-harness has been tried and failed. Going straight to a prior-knowledge fallback when a working browser tool is available is a missed opportunity, not a defensive choice.

**When the task is a small grounded lookup for code or static data files** — vendor prefixes, OUIs, part numbers, fixture metadata, schema enum names — use browser-harness as a two-step evidence path:
1. Search locally in the browser to discover candidate sources quickly.
2. Open the actual source pages and extract the exact values from those pages before writing code or JSON.

Do not copy a search engine's AI summary or answer box straight into repository data files. Use the search result only as a pointer, then ground the final value on the source page itself. This matters for tiny static lookup tables where one wrong prefix silently poisons the feature.
## Pitfall — macOS Chrome "process exists but 9222 not bound"

A failure mode distinct from the 403 above. Diagnostic:

```bash
ps aux | grep "Google Chrome" | grep -v "Helper"
# Expected: process exists with --remote-debugging-port=9222 in args

lsof -i :9222
# Expected: Chrome listening on 9222
# If empty: Chrome process exists but the debug port is NOT bound

cat ~/Library/Application\ Support/Google/Chrome/DevToolsActivePort
# Expected: file with "<port>\n<path>"
# If file missing: Chrome never initialized the debug port
```

**Before you restart anything, check whether the default-profile restriction is the cause.** Chrome 136 and later refuse CDP on the default user data directory, so relaunching the user's normal Chrome with the flag will not restore debugging and will cost them their open tabs and sessions. Read the main process args first:

```bash
ps aux | grep "Google Chrome.app/Contents/MacOS/Google Chrome" | grep -v grep | cut -c1-400
# No --remote-debugging-port in the args, yet 9222 is listening and /json/version 404s
# => Failure Mode 2, not a missing flag. A dedicated automation profile is the fix, not a restart.
```

**Fix path (only when Chrome genuinely is not debug-enabled and the profile is not the blocker):**

1. `killall "Google Chrome" && killall "Google Chrome Helper"` (kill all helpers, not just the parent)
2. Wait 3-4 seconds
3. Relaunch: `open -a "Google Chrome" --args --remote-debugging-port=9222 --no-sandbox --no-first-run --no-default-browser-check`
4. Wait 6-10 seconds for Chrome to fully initialize
5. Re-check `lsof -i :9222` and `cat .../DevToolsActivePort`
6. If still not bound: try without `--no-sandbox` flag (some macOS Chrome versions refuse the debug port when --no-sandbox is set)

If after both attempts the port still won't bind, Chrome may be hung at a profile picker or a remote-debugging approval dialog that needs human action in the Chrome window itself — ask the user to look at their desktop Chrome window and click through any "Choose your profile" or "Allow remote debugging" dialogs.

## Fast start

```
browser-harness <<'PY'
new_tab("https://example.com")
wait_for_load()
screenshot()
print(page_info())
PY
```

- First navigation is `new_tab(url)`. The navigate-current-tab helper is named either `goto(url)` or `goto_url(url)` depending on the installed build, and calling the wrong one raises NameError. Grep the installed `helpers.py` for the real name before writing a script rather than trusting any table, including this one. A `NameError` on `goto_url` is a helper-name mismatch, not a page failure: use `goto` and retry once.
- Verify helper names against the installed package before writing a script (`grep -n "^def " $(python3 -c "import browser_harness,pathlib;print(pathlib.Path(browser_harness.__file__).parent)")/helpers.py`), because a name remembered from another version fails as NameError mid-run
- Invoke as `browser-harness` — on `$PATH`
- Read `helpers.py` for the full API

## Installation (one-time)

```bash
git clone https://github.com/browser-use/browser-harness ~/browser-harness
cd ~/browser-harness
uv tool install -e .
```

## Fallback: When CDP (browser-harness) fails, use the built-in browser tool

If `browser-harness` (CDP daemon) fails with `RuntimeError: no close frame received or sent` or a WebSocket 403 after `restart_daemon`, the built-in `browser_navigate` + `browser_console` tools provide a reliable fallback for content extraction tasks:

```python
# Instead of browser-harness, use:
browser_navigate(url="https://en.wikipedia.org/wiki/Topic")
# Then extract with:
browser_console(expression="""
(() => {
  const all = document.querySelectorAll('h2, h3');
  return Array.from(all).map(e => e.innerText).filter(t => t.trim()).join('\\n');
})()
""")
```

For Wikipedia section-based extraction (walking siblings of `<section>` or `parentElement` nodes rather than raw paragraph siblings), use the pattern documented in `references/article-extraction.md`.

The CDP daemon issues that trigger this fallback are usually transient (Chrome remote-debugging port conflict, WebSocket handshake rejection). Run `browser-harness --doctor` after the session to re-diagnose.

## Browser bootstrap

If the daemon isn't running yet:

```bash
browser-harness --setup
```

Or manually:

```bash
# Start Chrome with remote debugging enabled
open -a "Google Chrome"   # macOS

# Verify connection
browser-harness <<'PY'
print(page_info())
PY
```

If `DevToolsActivePort` is missing, open `chrome://inspect/#remote-debugging` and tick the remote debugging checkbox.

## Common commands

```bash
# Navigate and inspect
browser-harness <<'PY'
new_tab("https://example.com")
wait_for_load()
screenshot()
print(page_info())
PY

# Click and type
browser-harness <<'PY'
click(x, y)
type_text("hello")
PY

# List tabs
browser-harness <<'PY'
print(list_tabs())
PY

# Screenshot full page
browser-harness <<'PY'
screenshot("/tmp/full.png", full=True)
PY
```

## Key helpers (from helpers.py)

| Function | Purpose |
|---|---|
| `new_tab(url)` | Open URL in new tab |
| `goto(url)` or `goto_url(url)` | Navigate current tab (use sparingly). The name differs between installs; one of the two raises NameError. Read the installed `helpers.py` for the real set before scripting. |
| `page_info()` | `{url, title, w, h, sx, sy}` |
| `screenshot(path, full)` | PNG screenshot |
| `click(x, y)` | Coordinate click |
| `type_text(text)` | Type text |
| `press_key(key, modifiers=None)` | Press a key, optionally with CDP modifiers |
| `scroll(x, y, dy)` | Scroll |
| `wait(seconds)` | Sleep |
| `wait_for_load(timeout)` | Wait for document ready |
| `js(expr, target_id=None)` | Execute JS in page. The expression must be self-contained — `js()` does NOT accept extra runtime arguments. To parameterise a query, build a Python function that returns the JS with the value baked in (f-string). See "SPA automation patterns" below. |
| `list_tabs()` | List all tabs |
| `switch_tab(id)` | Switch to tab |
| `http_get(url)` | Pure HTTP GET (no browser) |
| `upload_file(sel, path)` | Set file input |
| `cdp(method, **params)` | Raw CDP call |

## SPA automation patterns

Four patterns come up constantly on modern SPAs (React, Ember,
Vue, Angular) and will burn hours of debugging if you don't know
them up front. The full deep-dive with worked examples is in
`references/spa-automation.md`.

### 1. Synthetic `.click()` does not work — use real coordinate clicks

SPAs often use event delegation, React's synthetic event system,
or Ember's `{{action}}` helpers. None of these fire on a synthetic
`el.click()` from inside `js()`. They expect a real input device
event.

The fix is to get the element's center coords and use the
browser-harness `click(x, y)` helper, which dispatches a real CDP
`Input.dispatchMouseEvent`:

```python
# BAD: synthetic, no effect on most SPAs
js("document.querySelector('.card').click()")

# GOOD: real coordinate click via bounding rect FROM THE LIVE DOM
coords = js("""(() => {
  const r = document.querySelector('.card').getBoundingClientRect();
  return { x: Math.round(r.x + r.width/2), y: Math.round(r.y + r.height/2) };
})()""")
click(coords['x'], coords['y'])
```

`wait(<expected render time>)` after the click matters. SPAs need
200ms to 2s to re-render. If the click registered but the page
did not update, increase the wait. Do not add more clicks.

**Check the target is inside the viewport BEFORE you click.** `getBoundingClientRect()` returns viewport-relative coordinates. A row that sits below the fold reports a `y` larger than the window height, and `click(x, y)` then dispatches the mouse event outside the window — the DOM text does not change, the page does not navigate, and it looks like a dead click handler when nothing is wrong with the handler. Compare `y` against `page_info()['h']` (or `window.innerHeight`) before clicking. If it is below the fold, scroll it into view, re-query the rect, then click:

```python
scroll(700, 400, 220)      # bring the row into view
wait(1)
coords = js("document.querySelector('.row').getBoundingClientRect().toJSON()")
click(coords['x'] + coords['width'] // 2, coords['y'] + coords['height'] // 2)
```

Do not query the rect, then scroll, then click the stale coordinates. Scroll first, then re-query, then click — and keep those three steps inside one call where possible, because anything between them can move the row again. This is the single most common cause of "the click did nothing" on a long table page.

**Coordinate-first is a preference, not an absolute.** A synthetic `el.click()` fails on elements whose handler is bound through root-level event delegation, but it works on a plain anchor with an `href` and on elements whose React handler is attached directly. When a coordinate click on a link or card does nothing, try the synthetic click once before concluding the handler is dead, and vice versa. One failure of either kind is not evidence that the element is unclickable.

**Hard rule: get coordinates from `getBoundingClientRect()` via `js()` against the LIVE DOM, never by guessing pixels from a screenshot.** Accordion rows and lists shift when neighbors expand — the screenshot you analyzed before the click is no longer accurate once any state changes. If you cannot find the element with a `querySelector` (React uses synthetic class hashes, shadow DOM, or virtualized lists), ask the user to identify the target or switch to a safer extraction method.

**Two failed clicks on the same row → STOP.** If a click misses the target row twice, do not try a third guess. Switch tactics: use `js("document.body.innerText")` to read the page state, use the site's plain text search bar, ask the user to identify the target, or fall back to another workflow. Repeated guessing wastes time and risks acting on the wrong control.

### 2. Replace text fields with verified keyboard selection

Use only helpers exported by the connected `browser-harness` process, such as `click`, `press_key`, and `type_text`; do not assume `fill_input` from another browser wrapper is available in this CLI.

Resolve the exact labeled field, read its current text, and confirm focus before editing. For native inputs and textareas, verify `selectionStart` and `selectionEnd` span the whole current `value`; a keyboard shortcut alone does not prove selection. For a single-line field, Home then Shift+End may work. Do not use that sequence on a wrapped textarea because it can select only the current line.

For a `contenteditable` textbox, verify the actual DOM selection: require both endpoints inside the editor and selected text matching the full original. Use keyboard input only after that check. See the [editable field recipe](references/spa-automation.md#10-replace-an-existing-editable-field). If full selection cannot be proved, use an app-supported clear control or stop; do not assign `.value` or rewrite the editor DOM through `js()`. After typing and leaving the field, read back the exact new text and validation state; a visible edit is not proof that the old text was fully replaced.

### 3. `js()` does not accept extra runtime arguments

`js(expr, target_id=None)` only takes the expression. The second
positional arg is an iframe `targetId`, not a runtime value for
your query. This is the single most common browser-harness
footgun. The failure is silent — `js()` returns `None` or a
confusing iframe error, and the user assumes the query is
broken.

The fix: build a Python function that returns the JS string with
the value already interpolated (f-string):

```python
# BAD: INDEX is silently consumed as target_id
js(L.MY_QUERY, INDEX)

# GOOD: f-string interpolation, query is self-contained
def my_query(index):
    i = int(index)
    return f"""(() => {{
      const items = document.querySelectorAll('.item');
      return items[{i}] ? items[{i}].textContent : null;
    }})()"""

result = js(my_query(INDEX))
```

### 4. Class names have suffixes — use substring matching

SPAs emit classes with build-specific hashes or state suffixes:
`msg-s-event-listitem--m2m-msg-followed-by-date-boundary`,
`msg-conversations-container__convo-item-link--active`, etc.
Exact class selectors (`.foo--bar`) do not match these. Use
attribute substring match (`[class*="foo--bar"]`) for resilience.

State markers (`--active`, `--selected`, `--current`, `--open`)
are often on a CHILD element, not the visible card. The card
itself looks identical; the inner link or button has the state
class. Look one level deeper.

```js
// BAD: state is on the listitem
const listitem = document.querySelector('.msg-conversation-listitem');
const isActive = /--active/.test(listitem.className);

// GOOD: state is on the inner link
const link = listitem.querySelector('[class*="item-link"]');
const isActive = link && /--active/.test(link.className);
```

### Live forms with custom controls

For job applications embedded below a role description, first activate the visible, labeled Apply control and confirm the application form is active before filling or uploading. React may replace or unmount file inputs after an attachment is accepted, so verify the rendered filename or attachment status in the form rather than relying only on a later `input.files` read.

1. Read `document.body.innerText`, then enumerate `input`, `textarea`, `select`, `[contenteditable]`, and relevant ARIA roles. Resolve labels via `labels`, `aria-label`, or `aria-labelledby`. Compare visible required markers with `required` and `aria-required`; native fields and custom widgets expose requirements differently. Check attachment prompts separately because file inputs can be hidden or mounted only on interaction.
2. Scroll each target into view, obtain its fresh bounding rectangle, click, and confirm `document.activeElement` before typing. Read back `value` for native text fields and the rendered text for editable textboxes.
3. For custom dropdowns, open the labeled combobox and read visible `[role=option]` choices. Select the exact choice in the UI, then inspect the labeled field container for selected chips or displayed value; a multiselect trigger can stay empty even when choices were saved into the form. Re-read required blanks before handing off. Do not use submission to discover missing fields.
4. **react-select comboboxes ignore container clicks.** The control div does not open the menu; `aria-expanded` stays `false` and no options render. Drive them with the keyboard instead: focus the inner input, `press_key("ArrowDown")` to open and highlight the first option, `press_key("Enter")` to commit, or type the option's leading letters to filter and then Enter. Verify from the control's `[class*="single-value"]` element, because these inputs keep `value` empty after a selection, so reading `input.value` reports nothing. When several menus share the page (a phone-country picker beside a question field), filter `[class*="select__menu"]` to the visible ones and use the last, or a page-wide option query returns the wrong list.
5. **select2 widgets never open from a coordinate click.** The `.select2-choice` anchor stays inert through repeat clicks and the `.select2-drop` stays `display-none`. Do not click a third time. Set the underlying native `<select>` and dispatch both events so the widget and the framework model both update, then read the display back:
   ```python
   js("""(() => {
     const sel = document.querySelector('tr.new').querySelector('select');
     sel.value = '7';                                   // read real values from sel.options first
     sel.dispatchEvent(new Event('change', {bubbles:true}));
     sel.dispatchEvent(new Event('input',  {bubbles:true}));
     return 'dispatched';
   })()""")
   ```
   Confirm three things, because any one alone can lie: the widget's displayed text changed (`.select2-chosen`), the native `select.value` changed, and a dependent field's placeholder changed (a value field that switches from `IP Address` to `Target` is proof the record type really changed). Option values are usually integers keyed by position, so enumerate `sel.options` rather than guessing.

## Domain skills

Check `~/browser-harness/domain-skills/` for site-specific patterns before inventing your own approach:

```bash
ls ~/browser-harness/domain-skills/
rg --files ~/browser-harness/domain-skills
rg -n "selector|api|quirk" ~/browser-harness/domain-skills
```

## Self-maintenance

```bash
browser-harness --doctor    # diagnose install + browser state
browser-harness --update -y # pull latest (do this without asking when banner appears)
browser-harness --setup     # re-run browser attach flow
```

## Troubleshooting

- **"Connection refused"** → Chrome not started with `--remote-debugging-port`. Restart Chrome or check `chrome://inspect/#remote-debugging`.
- **"Connection refused" but `lsof -i :9222` shows Chrome listening** → you wrote a check script that false-negatives because macOS `ps` strips long arg lists. The fix is to check the port, not the flag. See `references/cdp-port-check-macos-pitfall.md`.
- **"no close frame received or sent" or a keepalive ping timeout after a working connection**: restart only the Browser Harness daemon with `from admin import restart_daemon, ensure_daemon; restart_daemon(); ensure_daemon(wait=45)`, then verify `list_tabs()` or `page_info()`. If readiness instead reports an opening-handshake timeout, capture and inspect the desktop for Chrome's approval prompt before asking the user to click Allow. After his confirmation, restart the daemon once and verify attachment. Do not restart Chrome or infer authentication loss from a transport failure.
- **"HTTP 403 on WS handshake"** → macOS Chrome Frigate sandbox is rejecting WebSocket upgrades from external processes even with `--remote-debugging-port` open. See `references/cdp-403-macos-chrome-fix.md` for the full diagnostic chain and fixes. If Chrome remains unavailable after trying the fixes there, fall back to `web_extract`/`web_search` — most public content works without the browser stack.
- **Port 9222 listening, `/json/version` returns 404 with an empty body, and the WS handshake times out** → the triad alone does not establish the cause. The port binds and `DevToolsActivePort` gets written, so every "is the debug port listening" and "does DevToolsActivePort exist" check passes while the debug endpoints stay dead. First test for a pending "Allow remote debugging?" approval: read `~/Library/Application Support/Google/Chrome/Local State` and look for `devtools.remote_debugging.user-enabled`. If it is true, the instance IS debug-enabled and the dead endpoints mean approval has not been given. Confirm the modal with `screencapture -x` plus the vision tool, have the user click Allow, then restart the daemon once and retry; the attach then succeeds on the default profile. Absence of `--remote-debugging-port` in the process args is expected when debugging was enabled from the settings page rather than the command line, and is not proof the instance was never debug-enabled. Only if approval does not restore the endpoints should you consider the Chrome 136+ default-profile restriction. Do not `killall` and relaunch the user's normal Chrome; that costs them every open tab and logged-in session. See `references/cdp-403-macos-chrome-fix.md`.
- **`Connect call failed ('127.0.0.1', <port>)` naming a port Chrome is not on** → a stale `BU_CDP_WS` line in the skill's `.env` pins the daemon to a dead endpoint and skips `DevToolsActivePort` auto-discovery entirely. Back up `.env`, delete that line, restart the daemon. See Failure Mode 3.
- **Chrome process is running but DevToolsActivePort file is not written / `lsof -i :9222` is empty** → Chrome started but did not bind the debug port. The Chrome process sits in `S` state with no TCP listeners. This usually means Chrome is waiting on a human action in the browser window itself — a profile picker ("Choose your Chrome profile"), a remote-debugging approval dialog ("Allow remote debugging?"), or `chrome://inspect/#remote-debugging` is open and needs the "Discover network targets" checkbox ticked. Browser-harness cannot click these for you. Diagnose: `cat ~/Library/Application\ Support/Google/Chrome/DevToolsActivePort` — if the file exists but `lsof -i :9222` is empty, the file is stale from a previous Chrome run; kill Chrome, `rm` the file, relaunch with the flag. If the file does not exist and Chrome has zero listeners, Chrome is waiting on the user.
- **Navigation succeeded but page_info shows about:blank** → Page load race condition. Use `goto()` instead of `new_tab()`, add `wait_for_load(10)` and `wait(3)` for heavy pages.
- **Auth wall redirect** → Stop and ask the user.
- **A click makes `js()` time out instead of returning** → the page opened a native dialog (`window.prompt`, `confirm`, `alert`). A modal JS dialog suspends the renderer, so every `Runtime.evaluate` hangs and the page reads as dead rather than blocked. Clear it before anything else: `cdp("Page.handleJavaScriptDialog", accept=False)`, or `accept=True, promptText=<value>` only when you legitimately hold the value. Then re-read the page and confirm `js()` returns again. Do not conclude the harness is broken, and do not re-click the control. See also `interaction-skills/dialogs.md`.

  **Pre-empt the dialog when you legitimately hold the value.** Clearing a dialog after it opens works, but it cannot help once the *dispatch* is the thing that hangs: when a click handler calls `prompt()` synchronously, `Input.dispatchMouseEvent` itself never returns and the 5 s CDP response timeout fires with no dialog in your hands. Override the dialog function in-page first, then click with ordinary JS:
  ```python
  js("""(() => {
    window.prompt = function () { return '<value you hold>'; };
    document.getElementById('primary').click();
    return 'clicked';
  })()""")
  ```
  This only applies when the user gave you the value for this task. Do not substitute a guess, and do not use it to skip an authentication step.
- **Self-signed certificate interstitial on a local appliance** → Chrome replaces the page with `NET::ERR_CERT_AUTHORITY_INVALID` and the only reachable controls are the interstitial's own: click `document.getElementById('details-button')`, wait a beat, then `document.getElementById('proceed-link')`. Do this only for a host the user owns and asked you to drive (a Pi or router dashboard), never to get past a warning on a public site, and state in the report that the certificate is self-signed.
- **Lifecycle guard refuses the heredoc ("lives on a cloud-synced path")** → Two distinct triggers, judged separately. (1) **The working directory** sits under a cloud-synced folder: the guard scans the command against the cwd, and the terminal cwd persists across calls, so an earlier `cd` into a synced project directory can poison later calls even when the current task is unrelated. Pass a non-synced local path as the working directory on every browser-harness terminal call, or `cd` back to a non-synced directory first. (2) **A file path mentioned anywhere in the heredoc** resolves to cloud storage, for example an argument to `upload_file()` pointing at a document in a synced folder. The guard refuses the whole command even with a clean cwd. Stage a copy locally outside cloud storage and reference that copy. Do not disable the guard. Avoid literal paths containing `&` inside the heredoc if the shell guard can mistake them for backgrounding. When asked to open a local document from a cloud-synced folder in Chrome, search only the requested folder and select a clearly relevant match. If none exists, do not broaden the search; ask for the alternate location. For a confirmed target, stage an exact preview copy outside cloud storage, open that copy as a `file://` URL, verify its URL, and state clearly that it is a local preview rather than the synced source.
- **`window.close()` blocked on a `new_tab()` tab** → Fall back to `cdp("Target.closeTarget", targetId=...)` using the id from `list_tabs()`. If that raises `No target with given id found`, the tab is already closed — re-list to confirm rather than retrying. Never claim a close succeeded without verifying via `list_tabs()`.
- **`no close frame received or sent` immediately on first call, then `CDP WS handshake failed: timed out during opening handshake` after a restart** → Two separate causes, fix in this order. (1) Stale daemon process: kill every `browser_harness.daemon` process, then retry. (2) Stale `BU_CDP_WS` in the skill's own `.env`: it can point at an old port and browser id (for example `ws://localhost:9223/devtools/browser/<old-id>`) while Chrome actually runs on 9222. Delete that line from `.env` so `daemon.py:get_ws_url()` falls back to `DevToolsActivePort` auto-discovery, then `restart_daemon()`.
- **Chrome is listening on 9222 but `/json/version` returns 404 and `/json/list` returns empty** → Do not infer the cause from HTTP 404 alone. Recent Chrome may require the remote-debugging checkbox and an Allow prompt; DevToolsActivePort and a listening port can exist before approval. Ask the user to complete those steps, then, after confirmation, restart only the local Browser Harness daemon once and retry the WebSocket attach. Verify with `list_tabs()` or `page_info()`, not the HTTP endpoints. If attach still fails after approval and one daemon restart, load `references/cdp-403-macos-chrome-fix.md` to distinguish profile restrictions from stale endpoints or other causes. Do not kill or relaunch the user's Chrome without explicit approval; that can close authenticated tabs.

## Tool Escalation Order (read this before giving up on web research)

When the task needs live web content (vendor pricing, current product listings, breaking news, anything time-sensitive), escalate through browser tools in this order — do NOT skip browser-harness and jump to "the web is broken, I'll use prior knowledge":

1. **`browser-harness` (local CDP, user's Chrome)** — best path. Real browser, no datacenter IP, no CAPTCHA wall on most sites. Try first. This is the tool that connects to the user's running Chrome on `localhost:9222`.
2. **`browser_navigate` + `browser_console` (built-in browser tool)** — second path. Likely uses a remote browser service (Browserbase or similar) with a datacenter IP, so it will hit CAPTCHA walls on Google/Alibaba/DDG. Useful for SPAs that need JS execution, public pages without bot detection, and Wikipedia. Slow but works.
3. **`web_extract` / `web_search`** — third path. Needs `FIRECRAWL_API_KEY` or a Firecrawl self-hosted URL. Cheap on API credits but credits may be exhausted. Returns LLM-summarized markdown for large pages.
4. **Cited-but-unverified prior knowledge with explicit caveat** — last resort. Use this when steps 1-3 are unavailable AND the deliverable is reference data with a "verify at checkout" pattern already in the file. Label prices/ranges clearly as "from prior knowledge, verify at checkout." Do NOT silently substitute fabricated data.

For product sourcing, follow the user's retailer preference, then open the exact product page and verify the item price, availability, and shipping separately. Give a direct product URL whenever possible. A search-results URL is only a fallback pointer, not a verified listing. If a retailer blocks inspection, say which facts were verified elsewhere and which retailer's live price remains unverified; don't transfer another seller's price to that retailer. Respect budget ceilings against the stated basis, and call out shipping/tax when it pushes the delivered total over the cap.

**Common mistake:** hitting a single tool failure and giving up. Always try at least steps 1 and 2 before falling back. If both fail, surface the blocker to the user with the options, don't proceed silently.

### Pitfall — read the promo terms page before recommending BOGO + coupon combos

Retailers almost always exclude BOGO/2-for-1/special offers from promo codes, and the exclusion list is usually per-brand (PowerStop, Euro Stop, Mopar, etc.). The visible "FREE [X] with 2 [Y]" banner is BOGO; the "Exclusions apply" link next to the promo code banner is a hyperlink to `/o/terms-purchase` (or `/promotions`, `/coupon-terms`, etc.) with the actual rules.

**Wrong path:** Math up a BOGO + coupon stack without checking the exclusions, report a discounted total, find out at cart that the coupon doesn't apply or strips the free item.

**Right path:**
1. After pulling the product candidates, find the promo banner link in the DOM:
   ```python
   js("""
   Array.from(document.querySelectorAll('a')).filter(a => a.innerText && a.innerText.includes('Exclusions apply')).map(a => a.href)
   """)
   ```
2. `goto()` to the terms URL.
3. `js("document.body.innerText")` to read the actual rules.
4. **Specifically look for:** "Excludes Special Offers including Buy One-Get One" (kills BOGO), per-brand exclusion lists (kills specific brands from promo codes), "Promotional Codes apply to regular-priced merchandise only" (kills sale/clearance items), "Maximum savings discount is $X" (caps the coupon).
5. Only THEN propose a stack. If BOGO and coupon are mutually exclusive, recommend the path with the better net price and flag the trade-off.

**Concrete failure mode:** AAP brake pads with "FREE Carquest Standard pads with 2 Carquest rotors" BOGO + JULYFIX 20% off coupon — the terms page explicitly excludes BOGO from coupons, so the coupon doesn't apply at all. The user caught it: "it wont give me the 20% off because they're giving me the free brakepads. Let's find a different combo of parts."

**Secondary pitfall — verify cart state after click:** retailers update the cart-count badge in the header asynchronously. After clicking "ADD TO CART", re-read the count:
```python
js("document.querySelector('.cart-count, .header-cart-count, [data-testid=\"cart-count\"]').innerText")
```
Don't trust that the click registered. If the badge still says 0, the click missed, the page has an unhandled "select vehicle" prompt, or there's a "Bundle Eligible" modal that needs an extra confirmation click.

## Pitfall — the user has the site open in Chrome already

If the user identifies a site already open in Chrome, the existing browser session may be the fastest and most accurate path. It can preserve the authenticated UI state needed for the task.

Do NOT in that case:

- Avoid rebuilding context already loaded in the authenticated application. Use its visible state when appropriate.
- Call the site's API directly — most retailers (AAP, AutoZone, O'Reilly, banks) are behind Akamai/Cloudflare bot protection and will not respond to anything that isn't a real browser session on a real IP
- Try to authenticate via `web_extract` when the session is already available in the user's Chrome

The right move is `browser-harness <<'PY\nprint(list_tabs())\nPY`, identify the exact matching tab, switch to it, then inspect `page_info()` and rendered page text. This avoids confusing a separate unsigned browser session with the requested authenticated page. Verify the page's explicit status indicators before claiming a device or service is reachable: a listed device can still report its client offline or connection methods unavailable.

## Verify live dashboards in a visible page

1. Check the backend data endpoint independently, then open or select the intended dashboard page. If the page merely serialises a function's return value, call that function on the host where the service runs and skip the browser; a self-signed local appliance plus a screenshot plus a vision pass is three steps to learn what one call prints. Never scroll or press keys in the user's frontmost window with `osascript`/System Events: focus follows the last activated window, so Page Down may land in a different tab.
2. Read `document.hidden` and `document.visibilityState` before interpreting empty counters or missing markers; applications may deliberately pause polling in hidden tabs.
3. If the intended page is hidden, select it and use `cdp('Page.bringToFront')`, verify visibility changed, then allow its normal update interval to elapse. `Emulation.setFocusEmulationEnabled` is a useful second nudge when `bringToFront` alone leaves `document.hidden` true; confirm with `document.visibilityState === 'visible'` before trusting anything on the page.
4. **Stale counters are not proof the backend is down.** Before reporting a dead service, fetch the page's own data endpoint from inside the page (`await fetch('/api/status')`) and compare. A JSON payload that moves while the DOM does not means the render loop is paused (hidden tab) or throwing, not that the server failed. Report the distinction instead of restarting the service. Do not override the visibility properties or inject fabricated updates to obtain a passing screenshot.
4. Require actual changing data and rendered UI elements, then capture the visible result. HTTP 200 and a loaded HTML shell do not prove live rendering.
5. Close only the tracked agent-opened page target after verification; preserve user-opened tabs even when they show the same URL.

## Reading text from rich pages — primary extraction pattern

When `browser_snapshot` returns empty (SPAs that don't expose accessibility trees well) and screenshots are unreliable (misleading layout, hidden state, viewport-dependent), the FIRST extraction technique to try is reading the rendered text directly:

```python
browser-harness <<'PY'
text = js("document.body.innerText")
print(f"length: {len(text)}")
print(text)
PY
```

`document.body.innerText` reads the rendered text currently present in the DOM, including hydrated React/Vue/Ember content. It does not guarantee completeness: virtualized tables and lazy settings may expose only loaded rows, and dates, summaries, and rows can finish updating at different times. Scroll the relevant container, collect overlapping batches, and reconcile against the page's explicit counts or totals before declaring extraction complete. For long text that is already loaded, slice it:

```python
text = js("document.body.innerText.slice(20000, 40000)")
```

**When to use this instead of vision/snapshot:**

- E-commerce product listing pages (filter sidebars, price/part-number badges, "in stock" indicators)
- Search results pages with structured cards
- Dashboard pages with numeric tables
- Pages where you need to read text labels to know which element to click next

**When NOT to use this:**

- Pages with heavy canvas/WebGL rendering (no text in DOM)
- Pages with confidential/personal content where the SKILL guardrails forbid reading
- Auth walls (stop and ask the user first)

## Extracting contact information from institutional pages

When looking for contact info (email addresses, phone numbers, portal links) on institutional or corporate pages, query all `<a>` elements and filter for relevant text. `mailto:` links, `tel:` links, and portal URLs are often embedded in the DOM but not visible in a simple text dump.

```python
links = js('Array.from(document.querySelectorAll("a")).map(a => ({text: a.innerText.trim(), href: a.href})).filter(a => a.text.toLowerCase().includes("portal") || a.text.toLowerCase().includes("request") || a.text.toLowerCase().includes("record") || a.href.includes("mailto:") || a.href.includes("tel:"))')
print(links)
```

This single call surfaces email addresses (via `mailto:`), phone numbers (via `tel:`), and links to portals or request forms that a plain `innerText` dump might miss because they're in navigation bars, footers, or collapsible sections. Run this before falling back to manual page reading or searching for a contact page.

**Many sites in one pass: reuse a single tab.** For a contact-email harvest across dozens of domains, open ONE tab and keep it for the whole batch instead of a tab per site. Diff `Target.getTargets` once to get the new page target, then loop: `cdp("Page.navigate", session_id=sid, url=u)`, `wait_for_load()`, `js(EXTRACT_EXPR, tid)`, and append the result to a scratch file so a timeout does not lose earlier sites. At the end close every page target from the diff and re-list to prove they are gone. Search snippets are not the source: when a result shows a masked address like `[email protected]`, the real address is only on the page itself, so crawl the site (homepage plus `/contact`, `/contact-us`, `/about`) and regex the markup rather than recording the company as having no email.

The pattern that produced this lesson: AAP brake project builder → product listing. `browser_snapshot` returned empty. Screenshot reading was unreliable. `js("document.body.innerText")` returned the entire page including brand filter sidebar, every product card (brand, part number, price, fitment, stock at store), and the free-pad promo banner. Single call, no clicks needed, ~12k chars returned.

For structured event or listing details, first capture the visible rendered text, then inspect only the smallest visible DOM region needed to associate values with labels. Prefer `a, button, [role=button]` for control discovery; match visible labels or accessible names, not a whole-page leaf `textContent` search that can include enormous serialized scripts. Exclude script, style, template, and zero-size nodes, and check for a missing match before accessing coordinates. Do not dump `document.body.innerHTML` or script contents to discover field names: SPAs can embed hidden account/profile state in serialized page data. Report unlabeled values as unlabeled, and keep direct page facts separate from your operational inference.

Full worked example for reading rich product/listing pages: `references/listing-page-extraction.md`.

## Two failed coordinate clicks → STOP

If a click missed the target row twice (you clicked where you thought "Front Brake Pads" was and landed on "Front Brake Calipers" both times), do not try a third guess. Coordinate-based clicking is fundamentally fragile on SPAs: viewport scroll position, accordion expansion of neighboring rows, dynamic class hashes, and React re-renders all shift the target between when you analyze the screenshot and when you click. Two misses means the screen state has diverged from the screen you analyzed.

**Before switching tactics, check the target was inside the viewport at click time.** A row below the fold reports coordinates that land outside the window, so the click silently does nothing while the handler is fine. That is a scroll problem, not a selector problem, and it is the first thing to rule out on a long table page.

**Switch tactics after the second failure:**

1. Use `js("document.body.innerText")` to read the page state — see the pattern above.
2. **Inspect the specific labelled container.** Read its visible summary and control state first, then bounded local markup only if needed. Scroll and wait if it still contains loading placeholders; whole-page HTML searches can expose unrelated serialized state and cannot recover settings that have not hydrated.
3. Use the site's plain text search bar (always works, no coordinate guessing).
4. Use `document.querySelectorAll(...).forEach` to enumerate the targets and have the user tell you which to act on.
5. Ask the user to do the click themselves and tell you the resulting URL.

A repeated failed interaction is a signal to stop and switch tactics.

## Pitfall — once you're in the user's Chrome, capture the API before clicking

If you already successfully connected to the user's Chrome via browser-harness and the page is loaded, the next move is to capture the site's API surface, then drive it directly from `js()` using `fetch()` with `credentials: 'include'` so the browser's cookies carry auth automatically.

**Why this is usually faster than UI automation:**

- SPAs are React/Ember/Vue controlled — coordinate clicks are fragile (viewport-dependent, fail on re-render, fail on iframes)
- The site's API endpoints are usually already in his network tab; you can capture them with a fetch hook and call them directly from inside `js()` using the same browser cookies
- Once you have the API, you can paginate, filter, and verify results without ever taking a screenshot

**Workflow:**

1. Install fetch + XHR hooks BEFORE triggering any actions, so you capture all calls:
   ```python
   js("""
   window.__calls = [];
   const origFetch = window.fetch;
   window.fetch = async (...args) => {
     try {
       const url = typeof args[0] === 'string' ? args[0] : args[0].url;
       const method = (args[1] && args[1].method) || 'GET';
       const body = args[1] && args[1].body ? String(args[1].body).slice(0, 500) : null;
       window.__calls.push({url, method, body, ts: Date.now()});
     } catch(e) {}
     return origFetch.apply(window, args);
   };
   const origOpen = XMLHttpRequest.prototype.open;
   const origSend = XMLHttpRequest.prototype.send;
   XMLHttpRequest.prototype.open = function(method, url) {
     this.__meta = {method, url, ts: Date.now()};
     return origOpen.apply(this, arguments);
   };
   XMLHttpRequest.prototype.send = function(body) {
     if (this.__meta) window.__calls.push({...this.__meta, body: body ? String(body).slice(0, 500) : null});
     return origSend.apply(this, arguments);
   };
   return 'hooks installed';
   """)
   ```

2. Trigger ONE UI action (one click) — this gives you the API endpoints + their param structure.

3. Drain the captured calls:
   ```python
   js("JSON.stringify(window.__calls || [], null, 2)")
   ```

4. From here on, call the API directly from inside the page using `fetch()` with `credentials: 'include'`. The browser session carries auth cookies automatically.

5. Iterate: probe category IDs, brand filters, pagination — all without UI clicks.

**But — when this FAILS on retail sites (Akamai-gated):** large retailers (Advance Auto Parts, AutoZone, O'Reilly, banks, anything behind Akamai Bot Manager or PerimeterX) will return `ValidationError`, empty bodies, or hard 403s when you call their `capi/*` endpoints from inside the page even with `credentials: 'include'`. The browser's cookies are present, but the Akamai fingerprint on the `fetch()` call is missing the sensor data that the regular page navigation produces. Symptom: every direct API call returns `{name: "ValidationError", message: "Validation Error"}` or `numberOfProducts: 0` even when the UI clearly shows products.

**Diagnostic that confirms this is what's happening:**

- The same call shows up in the captured `__calls` log with a successful response (when the page made it)
- Your re-issued call from inside `js()` returns a different shape (validation error, empty products, generic 200 with no data)
- `http_get()` from Python returns HTML or a 403

**What to do instead:** drive the actual UI. Use the bounding-rect pattern from SPA automation pattern #1. If UI clicks are also failing (the more common failure), fall back to the site's plain text search bar (always works), or ask the user to do the click himself and tell you the resulting URL.

**Concrete failure mode:** A site's own app may make an API request that succeeds while an equivalent direct `fetch()` from page context returns a validation error or empty result. Bot protection can depend on request signals that the site's normal app provides. Cap API-first exploration at one direct call after capturing the endpoint. If its response differs from the site's observed request, switch back to the UI rather than repeating the same probe.

## CLI invocation gotcha

The CLI is **`browser-harness`** (full name on `$PATH`). The alias `bh` shown in some `browser-harness --help` output is NOT installed — typing `bh` returns "command not found". Always use the full name.

## Wikipedia DOM Extraction Pattern

Wikipedia articles have a specific DOM structure where content paragraphs are NOT direct siblings of `<h2>` headings (they're inside section wrappers). Standard "walk nextElementSibling until next h2" fails silently — returns empty strings.

**Working pattern** — use the heading's closest section/parent, then walk siblings of THAT node:

```python
browser-harness <<'PY'
content = js("""
(() => {
  const sections = ['Personality', 'Theology', 'Alchemy'];
  const allH = document.querySelectorAll('h2');
  let result = '';
  for (const h of allH) {
    const heading = h.innerText.trim();
    if (sections.includes(heading)) {
      let node = h.closest('section') || h.parentElement;
      let text = heading + ': ';
      let sibling = node.nextElementSibling;
      while (sibling && sibling.tagName !== 'H2' && !sibling.querySelector('h2')) {
        if (sibling.tagName === 'P') text += sibling.innerText + ' ';
        sibling = sibling.nextElementSibling;
      }
      result += text + '\\n\\n';
    }
  }
  return result;
})()
""")
print(content)
PY
```

**Quick text dump** (full article, first N paragraphs):
```python
browser-harness <<'PY'
content = js("""
(() => {
  const paras = document.querySelectorAll('#mw-content-text p');
  let text = '';
  for (let i = 0; i < Math.min(paras.length, 15); i++) {
    text += paras[i].innerText + '\\n\\n';
  }
  return text;
})()
""")
print(content[:3000])
PY
```

**List all section headings** (for finding what to extract):
```python
browser-harness <<'PY'
toc = js("""
(() => {
  const all = document.querySelectorAll('h2, h3');
  return Array.from(all).map(e => e.innerText).filter(t => t.trim()).join('\\n');
})()
""")
print(toc)
PY
```

**Get section text by heading** (for Wikipedia-style articles with H2 sections):
```python
browser-harness <<'PY'
content = js("""
(() => {
  const sections = ['Early life', 'Philanthropy', 'Legacy'];
  const allH = document.querySelectorAll('h2');
  let result = '';
  for (const h of allH) {
    const heading = h.innerText.trim();
    if (sections.includes(heading)) {
      let node = h.closest('section') || h.parentElement;
      let text = heading + ': ';
      let sibling = node.nextElementSibling;
      while (sibling && sibling.tagName !== 'H2' && !sibling.querySelector('h2')) {
        if (sibling.tagName === 'P') text += sibling.innerText + ' ';
        sibling = sibling.nextElementSibling;
      }
      result += text + '\\n\\n';
    }
  }
  return result;
})()
""")
print(content[:5000])
PY
```

**Extract all paragraphs in range** (when you know the approximate offset):
```python
browser-harness <<'PY'
content = http_get("https://en.wikipedia.org/wiki/John_D._Rockefeller")
import re
content = re.sub(r'<script[^>]*>.*?</script>', '', content, flags=re.DOTALL)
content = re.sub(r'<style[^>]*>.*?</style>', '', content, flags=re.DOTALL)
start = content.find('id="mw-content-text"')
if start > 0:
    content = content[start:start+500000]
paras = re.findall(r'<p[^>]*>(.*?)</p>', content, re.DOTALL | re.IGNORECASE)
text = ''
for i, p in enumerate(paras[30:120]):
    clean = re.sub(r'<[^>]+>', '', p)
    clean = re.sub(r'\[(\d+)\]', '', clean)
    clean = clean.strip()
    if clean:
        text += f"[{i+30}] " + clean + '\\n\\n'
print(text[:20000])
PY
```
Use this when you need to extract a specific range of Wikipedia paragraphs by index. The `paras[30:120]` slice extracts paragraphs 30-119 from a ~500K-char content window starting at `mw-content-text`. Adjust indices based on the article's length — larger articles may need a bigger window.

## Design constraints (don't change)

- Coordinate clicks via CDP Input events (passes through iframes/shadow DOM)
- Connect to user's running Chrome — never launch a separate browser
- `run.py` stays tiny — no subcommands, no config layers
- Helpers are browser primitives; daemon/admin is in `admin.py`
- No retry framework, no session manager, no logging framework

## Pitfall — measure rendered labels, and prove the probe hit the intended element

Two failures come from inspecting a rendered label without checking either its identity or its box.

**Scope the query to the component root and confirm identity.** A page can hold several components
sharing the same class names (two maps, a station label layer beside a marker layer), so a
document-wide `querySelector('.leaflet-tooltip')` returns whichever came first. That is how a probe
reported a 62 px wide, 30 px tall, `nowrap` label from a different map while the real defect sat in
another tooltip entirely. Return the element's text and class beside the measurements, chain queries
from the container (`panel.querySelectorAll(...)`), and discard a result whose text is not the label
under investigation instead of interpreting it.

**Measure the box, not the appearance.** An absolutely positioned label inside a small containing
block takes that block's width, so overriding `white-space: nowrap` to `normal` on a Leaflet tooltip
collapses it to one character per line: the tooltip is a child of the marker icon, and with no
intrinsic width it resolved to 23.6 px wide and 786 px tall. Read behaviour and geometry together:

```python
js("""(() => [...panel.querySelectorAll('.leaflet-tooltip')].map(t => {
  const r = t.getBoundingClientRect(), cs = getComputedStyle(t);
  return {text: t.textContent.trim().slice(0,40), w: Math.round(r.width), h: Math.round(r.height),
          white_space: cs.whiteSpace, width: cs.width, max_width: cs.maxWidth};
}))()""")
```

A label that should read horizontally measures a few hundred pixels wide and one or two lines tall. A
width near a single glyph with a height in the hundreds is the shrink-to-fit collapse, and the fix is
`width: max-content` beside the existing `max-width`, not a reworded label and not a wider container.
Re-measure after the fix and quote the before and after pair: that pair is the evidence, and one
screenshot at one width is not.

Trigger tooltips yourself by dispatching `mouseover` and `mouseenter` on the marker elements before
reading the tooltip nodes, because a hover that never fired looks identical to an empty tooltip.

## Common Pitfalls

1. **Using browser tools on a plain-text endpoint.** URLs ending in `.md`, `.txt`, `.json`, `.yaml`, `.csv`, raw GitHub, or any documented API are faster and cheaper via `curl` / `web_extract`. Fix: route plain-text fetches to `web_extract` or `terminal curl` first; only fall back to browser tools when DOM rendering matters.

2. **macOS `ps` showing no Chrome process (false negative).** macOS doesn't always show Chrome via `ps` even when it's running, which breaks naive port-check scripts. Fix: use the dedicated CDP port-check reference (`references/cdp-port-check-macos-pitfall.md`) which handles the trap.

3. **macOS Chrome refusing CDP attach.** Three separate causes, three separate fixes: an HTTP 403 WS rejection (sandbox), a bound port with a 404 `/json/version` and a handshake timeout (usually a pending "Allow remote debugging?" approval when `devtools.remote_debugging.user-enabled` is true; the Chrome 136+ default-profile restriction is the later hypothesis, not the first), and a stale `BU_CDP_WS` override pointing at a dead port. Match the symptom before restarting anything. Fix: load `references/cdp-403-macos-chrome-fix.md`.

4. **Synthetic `.click()` doesn't work on the target.** Many modern SPAs ignore programmatic click events. Fix: use coordinate clicks from `getBoundingClientRect` (see `references/spa-automation.md`).

5. **`js()` helper doesn't accept runtime arguments.** Fix: build the JS expression with Python f-strings and pass the whole string.

6. **Class names contain hashes** (Tailwind, CSS-in-JS). Don't grep for the literal class — substring-match on the static prefix. Fix: see `references/spa-automation.md` for the pattern.

7. **Long article / paywall extraction returns truncated output from `browser_snapshot`.** Fix: switch to `http_get` + regex (Wikipedia) or DOM paragraph index slicing (`paras[30:120]` over `mw-content-text`).

8. **Reaching for `vision_analyze` when the underlying issue is a CDP failure.** If the browser snapshot returns blank or fails, the right move is often the screenshot-analysis-fallback (`references/screenshot-analysis-fallback.md`), not retrying vision.

9. **Piping a multi-function script to `browser-harness` hides module-level names from its own functions.** `run.py` does `exec(sys.stdin.read())` inside `main()`, so top-level assignments land in that function's locals while a `def` in the same script gets `__globals__` = the harness module's globals, not those locals. The failure is `NameError: name 'X' is not defined` inside a function even though `X` is defined a few lines above. Fix: nest every helper inside one `run()` function (nested defs close over its locals) and call `run()` at the end. Put the imports inside `run()` as well: `from admin import restart_daemon, ensure_daemon` written at module level is equally invisible to the nested function, so the daemon-recovery path fails with `NameError: name 'restart_daemon' is not defined` and reads like a broken harness rather than a scoping mistake. Only names the harness module itself imported at load time (the `helpers` primitives) survive. Generator expressions and list comprehensions written at module level in the piped script fail the same way, because they do not close over module globals; move them inside a function or replace them with explicit loops.

## Pitfall — a click can reveal content without navigating

A trigger button can expand an inline form, reveal hidden controls, or load a view without changing the URL. If a click produces no navigation, re-read `document.body.innerText`, enumerate new `input`, `textarea`, `select`, and `[role=button]` elements, and inspect the container the click targeted. Do not treat the click as submission until you see the form's actual state or a success/error message. A button that looks dead may be waiting for a second action, or it may have opened content that needs a scroll.

## Verification Checklist

- [ ] Description starts with "Use when ..." and is under 1024 chars.
- [ ] Frontmatter YAML parses; `name`, `description` present.
- [ ] `## Overview` section appears directly after the title.
- [ ] `## When to Use` section lists triggers and counter-triggers.
- [ ] Total file size is under 100,000 chars.
- [ ] Confirmed the target URL is not a plain-text endpoint (use `web_extract`/`curl` instead).
- [ ] CDP preflight passed (port reachable, no `ps` false-negative on macOS).
- [ ] If CDP attach failed, the macOS Chrome CDP attach reference was loaded and the failure mode was matched against its symptom table BEFORE any Chrome restart or `killall`.
- [ ] If the task needed an authenticated session and attach failed, the user was given the two options (sign in inside the driven browser, or a dedicated automation profile) instead of a blank browser.
- [ ] Clicks use CDP Input events (coordinates from `getBoundingClientRect`), not synthetic `.click()`.
- [ ] `js()` calls built with f-strings, not runtime args.
- [ ] For long articles, paragraph-index slicing used instead of full-page snapshot.
- [ ] No `vision_analyze` retry on CDP failure — fallback path used instead.
