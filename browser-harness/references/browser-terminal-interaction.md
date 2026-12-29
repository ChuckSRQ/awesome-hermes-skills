# Browser-Based Terminal Interaction (xterm.js / Raspberry Pi Connect)

When a page renders an xterm.js terminal (Raspberry Pi Connect remote shell, web-based SSH, CodeSandbox terminal, etc.), the input path is the hidden `.xterm-helper-textarea`, not a normal `<input>` or `<textarea>`.

## Working input pattern

```python
# 1. Focus the helper textarea
js("""(() => { const t = document.querySelector('.xterm-helper-textarea'); t.focus(); return document.activeElement === t; })()""")
time.sleep(0.3)

# 2. Type with type_text (NOT CDP Input.dispatchKeyEvent char events — those double characters)
type_text("your command here")
time.sleep(0.3)

# 3. Press Enter with press_key
press_key('Enter')
time.sleep(5)  # wait for command to execute
```

## Reading output

```python
text = js("document.querySelector('.xterm-rows').innerText")
print(text[-3000:])  # tail of output
```

## Pitfalls

1. **Do not mix `type_text()` with raw CDP `Input.dispatchKeyEvent` char events.** Sending both `keyDown` + `char` + `keyUp` for each character causes doubled output (`eeecchhoo  hheelllloo`). Use `type_text()` alone, then `press_key('Enter')`.

2. **Submit once, then wait for output and a fresh prompt.** An echoed command is not proof it executed. Slow storage can delay even `sudo -n true` for many seconds. Do not press Enter again or type another command while the first is pending; this can queue input into a still-running shell and obscure what actually ran.

3. **Treat lost terminal state as a connection problem first.** If `.xterm-rows` is absent, read `document.body.innerText` for `Connection closed`, `Reconnect`, or `Waiting for response`. Reconnect once or open a fresh remote-shell session, then verify a prompt before sending input. Do not infer a Pi reboot or application failure from a dropped WebRTC shell. Do not keep typing into a dead terminal.

4. **Focus the textarea before every command.** The terminal can lose focus after output scrolls. Always re-focus `.xterm-helper-textarea` before typing.

5. **Read from `.xterm-rows`, not `document.body.innerText`.** The xterm screen renders rows in `.xterm-rows`. `document.body.innerText` may include UI chrome (Disconnect, Enter full screen, etc.) that is not terminal output.

6. **Simple commands first.** When testing a new terminal session, run `pwd` or `echo test` before attempting long commands. This confirms the input path works before you invest in a long command.

## Raspberry Pi Connect specifics

- Device page: `https://connect.raspberrypi.com/devices/<device-id>`
- On the existing device page, confirm the intended device is Online and Remote shell is Allowed. The "Connect via" control can be a `<summary role="button">`, so searching only `<button>` misses it. Locate the live `summary[role=button]`, get its `getBoundingClientRect()`, and click its center with `click(x, y)`. Then locate the visible "Remote shell" button, get its fresh rect, and click its center.
- Pi Connect opens the shell in a new tab without necessarily changing the harness's current target. Call `list_tabs()`, select the new remote-shell target with `switch_tab(targetId)`, then verify `.xterm-rows` contains a prompt before typing. Do not infer shell access from the device's Online indicator alone.
- If an existing shell tab may belong to another person or agent, never type into it. From the device page, start a separate Remote shell, identify the newly created tab by its new `targetId` rather than its repeated URL, and verify its prompt with a harmless command such as `pwd` before continuing. Close only tabs opened for your task; leave pre-existing shells untouched.
- The shell prompt format is `user@hostname:~ $`.
- IP address is visible in the device's key/value pairs (look for `candidate:` lines with `typ host`)
- `hermes doctor` output can be captured by running it and reading `.xterm-rows` innerText
- For capturing full doctor output to a file: `hermes doctor > /tmp/d.txt 2>&1` then `cat /tmp/d.txt`
