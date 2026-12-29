# browser-harness Troubleshooting: macOS Chrome CDP Attach Failures

Three distinct failure modes with three different fixes. Match the symptom before acting: the wrong fix costs the user their browser session.

| Symptom | Cause | Section |
|---|---|---|
| `server rejected WebSocket connection: HTTP 403` | Chrome is debuggable; its sandbox refuses the upgrade | Failure Mode 1 |
| Port 9222 listening, `/json/version` returns 404 with an empty body, WS handshake **times out** | Chrome 136+ on the default user data directory: debug endpoints disabled | Failure Mode 2 |
| `Connect call failed ('127.0.0.1', <port>)` for a port Chrome is not on | Stale `BU_CDP_WS` override in the skill's `.env` | Failure Mode 3 |

## Failure Mode 1 — WebSocket upgrade rejected with HTTP 403

```
RuntimeError: fatal: CDP WS handshake failed: server rejected WebSocket connection: HTTP 403
```

`lsof -i :9222` confirms Chrome is listening on the debug port. `browser-harness --setup` and direct invocation both fail with the same 403.

**Root cause**: macOS Chrome has a hardened runtime (Chrome Frigate sandbox) that rejects WebSocket connections from non-Chrome processes by default, even when the remote debugging port is open. The port is listening, but Chrome's internal security policy refuses the upgrade.

## Diagnostic Chain

```bash
# Step 1: Confirm debug port is actually open
lsof -i :9222
# Expected: Google Chrome listed with IPv4 TCP localhost:9222 (LISTEN)

# Step 2: Confirm Chrome is reachable at the debugging endpoint
curl -s http://localhost:9222/json/version
# Expected: JSON with "Browser": "Chrome/..."
# If this returns empty, the port is not actually debuggable

# Step 3: Test WebSocket upgrade hit
curl -s -i \
  -H "Upgrade: websocket" \
  -H "Connection: Upgrade" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" \
  http://localhost:9222/devtools/browser/
# If this returns HTTP 403, Chrome's sandbox is blocking WS upgrades
```

## Failure Mode 2 — Port bound, `/json/version` 404, handshake times out (Chrome 136+ default profile)

Symptom triad, all three at once:

```bash
lsof -i :9222
# Google Chrome listening

curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:9222/json/version
# 404

curl -s -m 5 http://127.0.0.1:9222/json/list
# empty body
```

and the daemon reports `CDP WS handshake failed: timed out during opening handshake`. A timeout, not a 403.

**Cause:** This symptom triad alone does not establish the cause. A listening port and `DevToolsActivePort` can appear before Chrome's remote-debugging approval is complete, and recent Chrome builds may return 404 for `/json/version`. Check the in-Chrome remote-debugging checkbox and Allow prompt first. Only if the user confirms approval and attachment still fails after one local daemon restart should you investigate a profile restriction; Chrome 136+ may refuse CDP on a default user data directory. Confirm the running profile and process arguments before recommending a dedicated profile.

**Safe recovery after explicit user approval:**

1. In the existing Chrome profile, have the user approve the in-Chrome "Allow remote debugging?" modal. That dialog is Chrome-internal and invisible to `list_tabs()`, so confirm it is actually showing with `screencapture -x` plus the vision tool before asking; do not claim a prompt appeared unless you saw it. The `chrome://inspect/#remote-debugging` checkbox is a separate settings toggle and is not what unblocks a pending connection.
2. After the user confirms, restart only the Browser Harness daemon, not Chrome:

```bash
uv run python - <<'PY'
from admin import restart_daemon, ensure_daemon
restart_daemon()
ensure_daemon(wait=45)
PY
```

3. Verify attachment with `browser-harness` using `list_tabs()` or `page_info()`. A successful WebSocket attach is the evidence; a port listener or `DevToolsActivePort` file is not enough.
4. If attachment still fails, inspect the profile and process arguments and follow the matching diagnosis below. Do not kill, quit, or relaunch the user's authenticated Chrome without explicit approval.

**Confirm the browser process only after the approval check:**

```bash
ps aux | grep "Google Chrome.app/Contents/MacOS/Google Chrome" | grep -v grep | cut -c1-400
```

If the main process args do not contain `--remote-debugging-port`, the running instance was never debug-enabled no matter what the port shows. Seeing only something like `--restart` is the tell.

**Fallback when approval does not restore the endpoints:** a separate Chrome instance with its own profile directory. This is the last resort, not the primary configuration. On current Chrome the default profile is fully drivable once the modal is approved, so do not propose a separate instance before the approval step has been attempted and failed.

```bash
open -a "Google Chrome" --args \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.chrome-automation"
```

That instance is a different browser with no saved logins, so plan for a one-time manual sign-in inside it. `browser-harness` auto-discovers it through `DevToolsActivePort` once it is running.

**Do not** `killall "Google Chrome"` and relaunch the user's normal Chrome with the flag. The default profile is drivable once the modal is approved, so a relaunch buys nothing and costs every open tab and every logged-in session. Before proposing any restart, ask whether the session you were asked to drive can be signed into again.

## Failure Mode 3 — Stale `BU_CDP_WS` override pins the daemon to a dead endpoint

```
RuntimeError: fatal: CDP WS handshake failed: Multiple exceptions:
[Errno 61] Connect call failed ('::1', 9223, 0, 0),
[Errno 61] Connect call failed ('127.0.0.1', 9223)
```

The port in the error is not the port Chrome is on.

**Cause:** `admin.py` auto-loads `.env` from the skill directory, and `BU_CDP_WS` takes precedence over `DevToolsActivePort` discovery entirely. A leftover `BU_CDP_WS=ws://localhost:<port>/devtools/browser/<id>` from an earlier remote or debug session short-circuits the whole resolution path.

**Fix:**

```bash
cd <skill dir>
cp .env ".env.bak-$(date +%Y%m%d-%H%M%S)"
grep -v "^BU_CDP_WS=" .env.bak-* > .env   # drop the override, keep everything else
```

Then restart the daemon and auto-discovery through `DevToolsActivePort` resumes.

**Also clear duplicate daemons.** More than one `browser_harness.daemon` process from a different install path adds noise and can hold the socket:

```bash
pkill -f browser_harness.daemon
```

## The Actual Fix (Failure Mode 1)

**These options restart or relaunch the user's Chrome. Take them only after Failure Mode 1 is confirmed and the user has agreed to lose their open tabs.**

**Option A — Chrome launch with explicit remote debugging and no sandbox** (if browser-harness will re-launch Chrome):
```bash
open -a "Google Chrome" --args --remote-debugging-port=9222 --no-sandbox
```

**Option B — Enable in Chrome's built-in settings (no restart required)**:
1. Navigate to `chrome://inspect/#remote-debugging`
2. Check "Discover network targets" and port 9222
3. If a prompt appears, click Allow
4. Then retry `browser-harness <<'PY'\nprint(page_info())\nPY`

**Option C — Run Chrome without the Frigate sandbox** (for automation on macOS):
Chrome on macOS uses the Frigate sandbox. For browser-harness automation:
```bash
# Kill the current Chrome first, then start a fresh instance without the sandbox
 killall "Google Chrome"
 open -a "Google Chrome" --args --remote-debugging-port=9222 --no-sandbox
```

**Option D — Fall back to web_extract/web_search when Chrome CDP fails**:
Most of what you'd use the browser for (Wikipedia, public pages, article extraction) works via web_extract without the Chrome stack:
```python
web_extract(urls=["https://en.wikipedia.org/wiki/Topic"])
web_search(query="your query")
```

## Why This Isn't a Generic "Setup" Problem

The standard browser-harness troubleshooting section says "Connection refused → Chrome not started with --remote-debugging-port." That IS correct when Chrome isn't started with the flag. But this session had a subtler problem: Chrome was started with the debug port (it's listening), but the WS handshake itself was rejected by Chrome's application-layer security.

The distinction matters because:
- "Connection refused" → Chrome not running with debug flag → fix: restart Chrome with flag
- "HTTP 403 on WS upgrade" → Chrome running with debug port but refusing WebSocket upgrades from external processes → fix: Chrome security policy (Options A/B/C above or fall back to web_extract)

## When to Fall Back to web_extract

If Chrome remains unavailable after trying Options A/B/C:
- Wikipedia content → `web_extract` (fast, no browser needed)
- Public HTTP endpoints → use `terminal` with `curl`
- SERP (search engine results) → `web_search` (no browser needed)
- General web research → `autonomous-research` skill which wraps web_search + web_extract

Only reach for the browser when you need JavaScript execution, SPA interaction, or authenticated content.
