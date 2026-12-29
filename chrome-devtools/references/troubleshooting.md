# Connection Troubleshooting Reference

When `list_pages`, `new_page`, `navigate_page` fail, or the MCP server won't start, follow this diagnostic process.

## Step 1: Find and Read Configuration

Search for: `.mcp.json`, `gemini-extension.json`, `.claude/settings.json`, `.vscode/launch.json`, `.gemini/settings.json`.

Check for: incorrect arguments/flags, missing env vars, incompatible `--autoConnect` usage.

## Step 2: Triage Common Errors

### Error: `Could not find DevToolsActivePort`

Specific to `--autoConnect`. The MCP server can't find the file from a running debuggable Chrome instance.

1. Confirm the correct Chrome version is running (e.g., Chrome Canary).
2. Instruct user: open `chrome://inspect/#remote-debugging`, enable "Enable remote debugging".
3. Call `list_pages` to verify connection.
4. If still fails, suggest `--browserUrl` or check sandboxing.

### Symptom: Server starts but creates new empty profile

Check for flag typos (e.g., `--autoBronnect` instead of `--autoConnect`).

### Symptom: Missing tools / only 9 available

MCP client is enforcing **read-only mode**. All tools are annotated with `readOnlyHint`. Disable read-only mode in the client (e.g., exit "Plan Mode" in Gemini CLI).

### Other Common Errors

- `Target closed`
- "Tool not found" (check `--slim` mode — only navigation + screenshot tools)
- `ProtocolError: Network.enable timed out`
- `ERR_MODULE_NOT_FOUND`
- Sandboxing/host validation errors

## Step 3: Read Known Issues

Check https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md for:
- Sandboxing restrictions (macOS Seatbelt, Linux containers)
- WSL requirements
- `--autoConnect` handshakes, timeouts, Chrome 144+ requirement

## Step 4: Formulate Configuration

Based on error and environment, the user may need to:
- Use `--browser-url=http://127.0.0.1:9222` instead of `--autoConnect` (e.g., sandboxed environments)
- Enable remote debugging in Chrome (`chrome://inspect/#remote-debugging`)
- Add `--logFile <absolute_path>` for debug logs
- Increase `startup_timeout_ms` (e.g., 20000 for Codex on Windows)

## Step 5: Run Diagnostic Commands

```bash
npx chrome-devtools-mcp@latest --help                              # Verify install
DEBUG=* npx chrome-devtools-mcp@latest --logFile=/tmp/cdm-test.log # Verbose logs
```

## Step 6: Check GitHub Issues

```bash
gh issue list --repo ChromeDevTools/chrome-devtools-mcp --search "<error snippet>" --state all
```

Or check https://github.com/ChromeDevTools/chrome-devtools-mcp/issues and `/discussions`.
