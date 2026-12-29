---
license: MIT
metadata:
  hermes:
    tags: [browser, gmail, compose, drafting]
    related_skills: [job-application-materials]
---

# Gmail compose workflow

Use when asked to draft an email in Gmail or send a message after explicit approval. Covers the small pop-up compose window, not the full-page compose.

## Before you type

- Confirm Gmail is already signed in. Never type credentials. If it bounces to a login wall, stop and ask the user to sign in.
- One compose window at a time. A failed close often leaves a second window open. If you see two, discard the extra first: click its `Discard draft` control (bottom right of that window) and wait for `Draft discarded.` Typing into either one afterward lands in the wrong window.
- Gmail's body is a contenteditable div, not the `iframe.msc-html-editor__iframe` some other clients use. Do not assume the iframe selector.
- Do not press Send. Treat the deliverable as a draft unless the user names the recipient and explicitly says to send.

## Procedure

1. Open compose with the Compose pill (top left). If it does not open, focus the page and press `c`. If that fails, click the Compose button's live rect.
2. Learn the field order by tabbing: To, Subject, Message Body, Send. The order is stable. Use Tab to move between fields, but commit a recipient by clicking the Subject line rather than trusting Tab; a Tab can insert a literal tab when autocomplete is still open. After a To chip is added the window layout shifts and coordinates from before the shift land in the wrong field.
3. To. Focus the To field, type the address, wait about two seconds for autocomplete, then click the Subject line to commit the chip. Read the field's aria-description: it must say `1 selected`. `None selected` means the address is not committed and nothing further should be typed.
   Cc and Bcc are hidden until you use them. The `Cc` and `Bcc` links sit at the right end of the recipient row. Click `Cc`, type the address, then click Subject to commit. Verify the Cc input's aria-description the same way: `1 selected` means committed, an empty value with `1 selected` is normal. Repeat for Bcc only if the message needs it. Do not assume the Cc field exists before clicking the link.
4. Subject. Focus the Subject input and type. Read back the input's value; it must equal what you typed. A value that looks right but sits in the To field means focus moved; re-check `document.activeElement` before continuing.
5. Body. The editor is a contenteditable div. `[aria-label="Message Body"]` matches a hidden 0x0 textarea first and the visible div second. Filter to the element whose bounding rect has width and height greater than zero before using it.
6. Insert at the top of the body, above the signature: focus the visible div, create a range over its contents, collapse it to the start, set the selection to that range, then `document.execCommand('insertText', false, text)`. The signature block is already in the body and stays at the end.
7. Do not type the signature. Gmail's own `gmail_signature` block is already there. Adding a second one produces a duplicate.
8. Read the body back. Check paragraph breaks and that exactly one signature is present. If the body is wrong, discard the draft and retype it cleanly. Do not remove or rewrite lines in the editor with js(); it desyncs the app model and the next save can restore what you deleted.
9. Confirm the draft persisted through the mailbox: the Drafts folder row and reopening the draft. A compose that looks correct on screen can be a detached node. Report only what the mailbox shows.
10. Leave the draft open for review and say plainly that nothing was sent.

## Pitfalls

- Two compose windows after a failed close. Discard the extra before typing. Otherwise the second draft accumulates in Drafts and the first looks orphaned.
- Tab in To can insert a literal tab and move focus to Send if autocomplete is still open. Wait for the suggestions to settle, press Tab once, then verify the chip before trusting the move.
- Coordinates go stale the moment a To chip is added: To shrinks and Subject and Body move down. Re-read rects after every change. Never reuse a coordinate from before a chip was added.
- Typing into an unfocused field silently lands the text in the body. After every keystroke batch, read `document.activeElement` and confirm it is the intended field.
- The compose window is a small pop-up docked bottom right. `page_info()` can still show the inbox URL while the compose overlay is open. Do not conclude the window is gone from the URL alone.
