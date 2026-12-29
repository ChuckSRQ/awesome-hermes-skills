# CDP debug-port verification on macOS — the false-negative pitfall

This is for skill authors, not end users. If you're writing a script
that checks "is Chrome's remote debugging port available so browser-harness
can work," read this before reaching for `pgrep -f` or `ps -o command=`.

## The pitfall

The obvious check is:

```bash
if pgrep -f "Google Chrome.*--remote-debugging-port=9222" >/dev/null; then
  echo "OK Chrome is running with the debug port"
fi
```

On macOS, this **false-negatives** even when Chrome is correctly launched
with the flag. macOS process accounting (`ps`, the kernel's `KERN_PROCARGS`
sysctl, and friends) silently strips long arg lists for many GUI apps —
including Chrome. The Chrome process *was* launched with
`--remote-debugging-port=9222`, but the flag does not appear in `ps` output.

Symptoms:

- `lsof -nP -iTCP:9222 -sTCP:LISTEN` shows Chrome holding port 9222.
- `curl http://127.0.0.1:9222/json/version` connects (HTTP response,
  even if the body is 404 or weird).
- browser-harness works — daemon connects, attaches a tab, runs scripts.
- But your flag-grep script reports "NOT OK."

This bites every CDP-based check the first time someone writes one. It
bit the original `linkedin-helper/scripts/check_setup.sh` (false-negatived
on a Chrome that browser-harness was happily driving).

## The reliable check

Don't look at the process args. Look at the port. Then sanity-check
that the listener is actually Chrome.

```bash
#!/usr/bin/env bash
LISTENER_PID=""
if command -v lsof >/dev/null 2>&1; then
  LISTENER_LINE=$(lsof -nP -iTCP:9222 -sTCP:LISTEN -F pc 2>/dev/null | head -2)
  LISTENER_PID=$(echo "$LISTENER_LINE" | awk -F'p' '/^p/{print $2; exit}')
fi

if [ -z "$LISTENER_PID" ]; then
  echo "NOT OK  Port 9222 is not listening"
  exit 1
fi

LISTENER_CMD=$(ps -p "$LISTENER_PID" -o command= 2>/dev/null | head -c 80)
case "$LISTENER_CMD" in
  *Google*Chrome*|*google-chrome*|*chromium*) ;;
  *) echo "WARN  port 9222 held by non-Chrome PID $LISTENER_PID: $LISTENER_CMD"; exit 1 ;;
esac

echo "OK  Chrome is listening on 9222 (PID $LISTENER_PID)"
```

Why this works:

- `lsof` reads the kernel's actual socket table, not the process arg list.
- The Chrome command line will still show "Google Chrome" in `ps` even
  when the long arg list is truncated — the binary path is preserved.
- The case-pattern matches the binary path, not the args.

## A second pitfall: HTTP /json endpoints may return 404

Don't `curl http://127.0.0.1:9222/json/version` and treat a 404 as
"Chrome is not actually debuggable." browser-harness talks to Chrome
over a WebSocket at `/devtools/browser/<UUID>` — that endpoint can be
fully functional while the HTTP `GET /json/*` endpoints return 404.

The DevToolsActivePort file in the Chrome user data dir
(`~/Library/Application Support/Google/Chrome/DevToolsActivePort`)
tells you the port and the browser WebSocket UUID, but it is not
authoritative for "is the WS endpoint live right now."

The cleanest single source of truth is: **does browser-harness itself
succeed?** If you can run a no-op `browser-harness` heredoc and get a
response, the port is working. The flag/port/HTTP checks are all
proxies for that one truth.

## A working example to copy

`~/.hermes/skills/<category>/<skill>/scripts/check_setup.sh`
uses this pattern. It is small (under 90 lines) and can be adapted to
any skill that needs a "is browser-harness going to work" preflight.

## What NOT to do

- `pgrep -f "remote-debugging-port"` — false-negatives on macOS.
- `ps aux | grep` — same.
- Grepping the `DevToolsActivePort` file's contents — the file is
  created on startup but does not reflect runtime liveness.
- Trusting `curl /json/version` returning 200 as proof of life — the
  WS endpoint can be live while HTTP endpoints 404 (and vice versa).
- `killall "Google Chrome"` to "fix" this — that just loses the
  user's tabs. The issue is your check, not Chrome.

## When to escalate

If `lsof` says nothing is on 9222 AND no Chrome process exists, the
user genuinely needs to relaunch Chrome:

```bash
osascript -e 'quit app "Google Chrome"'   # graceful quit (Cmd+Q)
sleep 2
open -a "Google Chrome" --args --remote-debugging-port=9222
```

If a macOS keychain prompt for "Google Password Manager" appears on
relaunch, the user must click **Always Allow** (not just Allow) so
the prompt does not reappear and disrupt future invocations.
