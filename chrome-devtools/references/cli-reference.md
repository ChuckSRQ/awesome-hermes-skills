# Chrome DevTools CLI Reference

The `chrome-devtools-mcp` CLI lets you interact with the browser from your terminal.

## Setup (one-time)

```sh
npm i chrome-devtools-mcp@latest -g
chrome-devtools status  # verify install
```

## AI Workflow

1. **Execute**: Run tools directly (e.g., `chrome-devtools list_pages`). The background server starts implicitly; **do not** run `start`/`status`/`stop` before each use.
2. **Inspect**: Use `take_snapshot` to get an element `<uid>`.
3. **Act**: Use `click`, `fill`, etc. State persists across commands.

## Input Automation (<uid> from snapshot)

```bash
chrome-devtools take_snapshot                           # Take text snapshot to get UIDs
chrome-devtools click "id"                              # Click element
chrome-devtools click "id" --dblClick true              # Double-click
chrome-devtools drag "src" "dst"                        # Drag element
chrome-devtools fill "id" "text"                        # Type into input / select option
chrome-devtools handle_dialog accept                    # Handle browser dialog
chrome-devtools handle_dialog dismiss --promptText "hi" # Dismiss with text
chrome-devtools hover "id"                              # Hover element
chrome-devtools press_key "Enter"                       # Press key / key combo
chrome-devtools type_text "hello"                       # Type into focused input
chrome-devtools type_text "hello" --submitKey "Enter"   # Type and press submit key
chrome-devtools upload_file "id" "file.txt"             # Upload file
```

## Navigation

```bash
chrome-devtools close_page 1                            # Close page by index
chrome-devtools list_pages                              # List open pages
chrome-devtools navigate_page --url "https://example.com"                    # Navigate
chrome-devtools navigate_page --type "reload" --ignoreCache true             # Reload ignoring cache
chrome-devtools navigate_page --url "https://example.com" --timeout 5000     # With timeout
chrome-devtools new_page "https://example.com"                               # New tab
chrome-devtools new_page "https://example.com" --background true             # Background tab
chrome-devtools select_page 1                                                # Switch to page
```

## Emulation

```bash
chrome-devtools emulate --networkConditions "Offline"                         # Offline mode
chrome-devtools emulate --cpuThrottlingRate 4 --geolocation "0x0"            # CPU throttle + geo
chrome-devtools emulate --colorScheme "dark" --viewport "1920x1080"          # Dark mode + viewport
chrome-devtools emulate --userAgent "Mozilla/5.0..."                          # Custom user agent
chrome-devtools resize_page 1920 1080                                        # Resize window
```

## Performance

```bash
chrome-devtools performance_analyze_insight "1" "LCPBreakdown"                # Analyze insight
chrome-devtools performance_start_trace true false                            # Start trace
chrome-devtools performance_start_trace true true --filePath t.gz            # Trace + save
chrome-devtools performance_stop_trace                                        # Stop trace
chrome-devtools performance_stop_trace --filePath "t.json"                    # Stop + save
chrome-devtools take_memory_snapshot "./snap.heapsnapshot"                    # Heap snapshot
```

## Network

```bash
chrome-devtools get_network_request                                          # Current request
chrome-devtools get_network_request --reqid 1 --requestFilePath req.md       # By ID + save
chrome-devtools list_network_requests                                        # All requests
chrome-devtools list_network_requests --pageSize 50 --pageIdx 0              # Paginated
chrome-devtools list_network_requests --resourceTypes Fetch                   # Filter by type
```

## Debugging & Inspection

```bash
chrome-devtools evaluate_script "() => document.title"                       # Run JS
chrome-devtools evaluate_script "(a) => a.innerText" --args 1_4             # JS with UID args
chrome-devtools lighthouse_audit --mode "navigation"                          # Lighthouse nav audit
chrome-devtools lighthouse_audit --mode "snapshot" --device "mobile"          # Lighthouse mobile
chrome-devtools lighthouse_audit --outputDirPath ./out                        # Save reports
chrome-devtools list_console_messages                                        # Console messages
chrome-devtools list_console_messages --types error --types info              # Filter by type
chrome-devtools take_screenshot                                              # Screenshot viewport
chrome-devtools take_screenshot --fullPage true --format "jpeg" --quality 80 # Full page JPEG
chrome-devtools take_snapshot                                                # Text snapshot (a11y tree)
chrome-devtools take_snapshot --verbose true --filePath "s.txt"              # Verbose + save
```

## Service Management

```bash
chrome-devtools start    # Start or restart
chrome-devtools status   # Check if running
chrome-devtools stop     # Stop
```

## Troubleshooting

- **Command not found**: Ensure global npm bin is in PATH. Restart terminal.
- **Permission errors**: Use `nvm` or configure npm global directory (avoid `sudo`).
- **Old version**: `chrome-devtools stop && npm uninstall -g chrome-devtools-mcp` then reinstall.
