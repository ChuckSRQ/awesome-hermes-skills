# SPA automation patterns

When you point browser-harness at a modern SPA (React, Ember, Vue,
Angular, Svelte), three patterns will burn you if you don't know
them. The short version is in the parent SKILL.md. This is the
worked reference with examples, pitfalls, and a discovery
workflow.

## 1. Synthetic click vs real click

A synthetic `element.click()` from inside a `js()` call only
dispatches a synthetic MouseEvent. SPAs that use event delegation,
React's synthetic event system, or Ember's `{{action}}` helpers
often ignore synthetic clicks because the real handler is attached
at a parent level via mousedown, mouseup, and click chains that
require genuine input device events.

The browser-harness `click(x, y)` helper dispatches a real
`Input.dispatchMouseEvent` over CDP. That is the same event the
browser sees from a real user click. That is what the SPA is
listening for.

### Detection

If you click an element with `js("el.click()")` and the page does
not visibly change, but `getBoundingClientRect()` on the element
returns sensible coords, you have hit the synthetic-click
problem. A diagnostic check:

```python
result = js("""(() => {
  const el = document.querySelector('.target');
  const r = el.getBoundingClientRect();
  return { x: r.x, y: r.y, w: r.width, h: r.height };
})()""")
# If result has sensible coords and click() did not work, use real click.
```

### Fix

```python
coords = js("""(() => {
  const el = document.querySelector('.target');
  const r = el.getBoundingClientRect();
  return { x: Math.round(r.x + r.width/2), y: Math.round(r.y + r.height/2) };
})()""")
click(coords['x'], coords['y'])
wait(<expected render time>)
```

The `wait` matters. SPAs often need 200ms to 2s to re-render after
a state change. For LinkedIn, 3 to 4 seconds was needed for the
messaging thread to swap. If the click registered but the page
did not update, increase the wait. Do not add more clicks.

### When to use a real coordinate click

Use a real coordinate click when ANY of the following is true:

- The site is a React, Ember, Vue, or Angular SPA
- The element has `data-*` attributes suggesting custom handlers
- The element's parent has `onClick={...}` or `{{action "..."}}`
- The element is rendered by a virtual list (infinite scroll,
  react-window, virtual scrolling) where event delegation is used
- Synthetic `el.click()` from `js()` did not trigger the
  expected state change

For static sites or simple forms, `el.click()` from inside `js()`
is usually fine.

## 2. js() has no runtime arguments

`js(expr, target_id=None)` only takes the expression. The second
positional argument is an iframe `targetId` from
`Page.getFrameTree` / `Target.attachToTarget`, not a runtime
value for your query. This is the single most common
browser-harness footgun. The wrong assumption wastes 10 to 30
minutes of debugging because the failure is silent — `js()`
returns `None` or a confusing iframe error, and the agent assumes
the query is broken.

### Wrong

```python
js("((index) => document.querySelectorAll('.item')[index].textContent)", 5)
# Returns: nothing useful. The `5` was interpreted as target_id.
# Runtime: "No target with given id found" or silent no-op.
```

### Right

Build a Python function that returns a JS string with the value
already baked in:

```python
def get_item_text(index):
    i = int(index)
    return f"""(() => {{
      const items = document.querySelectorAll('.item');
      return items[{i}] ? items[{i}].textContent : null;
    }})()"""

result = js(get_item_text(5))
```

Use `json.dumps(value)` from the standard library if the value
contains quotes, newlines, or special characters:

```python
import json

def find_by_text(target):
    needle = json.dumps(target)
    return f"""(() => {{
      const items = document.querySelectorAll('.item');
      for (const el of items) {{
        if (el.innerText === {needle}) return el.textContent;
      }}
      return null;
    }})()"""

result = js(find_by_text("Brenna DeLong"))
```

This is the same pattern in the linkedin-helper skill's
`click_conversation` function and is the cleanest way to
parameterise a query.

## 3. Class name suffixes and substring matching

SPAs often emit classes with build-specific hashes or runtime
state modifiers. Concrete examples seen in production:

- `msg-conversation-listitem msg-conversations-container__convo-item msg-conversations-container__convo-NjE4NzY0Nw__`
  (the trailing `__NjE4NzY0Nw__` is a build hash)
- `msg-s-event-listitem msg-s-event-listitem--m2m-msg-followed-by-date-boundary`
  (the `--m2m-msg-followed-by-date-boundary` is a state suffix)
- `msg-conversations-container__convo-item-link msg-conversations-container__convo-item-link--active`
  (the `--active` suffix marks the selected state)

Exact class selectors like `.msg-s-event-listitem--m2m-msg` will
NOT match any of these. The element has the class name, but the
class name has additional suffixes that an exact match won't
catch. Use attribute substring match:

```css
[class*="msg-s-event-listitem--m2m-msg"]
```

This catches the current form AND any future variant that keeps
the `--m2m-msg` substring.

### State on inner elements

State markers (`--active`, `--selected`, `--current`, `--open`)
are often on a CHILD element, not the visible card. The card
itself looks identical; the inner link or button has the state
class.

Example from LinkedIn: the visible conversation card is an `<li>`
with class `msg-conversation-listitem`. It does NOT have an
`--active` class. The inner link has class
`msg-conversations-container__convo-item-link--active`. You need
to look one level deeper:

```js
// BAD: state is on the listitem
const listitem = document.querySelector('.msg-conversation-listitem');
const isActive = /--active/.test(listitem.className);

// GOOD: state is on the inner link
const link = listitem.querySelector('[class*="item-link"]');
const isActive = link && /--active/.test(link.className);
```

The same pattern applies to "selected" checkboxes, "current"
menu items, "open" accordion sections.

### The hashed-suffix pattern

Build tools like Ember, React with CSS Modules, and styled-
components often emit class names with stable prefixes and
unstable suffixes:

- `msg-s-message-list__event msg-s-message-list__last-msg-ember143`
  (the `__last-msg-ember143` suffix is a per-build hash)
- `msg-s-event-listitem msg-s-event-listitem--l` (the `--l` is a
  positional modifier)

For the first, use `[class*="msg-s-message-list__event"]` to
catch the stable prefix. For the second, use a query like
`[class*="event-listitem"]:not([class*="event-listitem__"])`
to get the wrapper rather than the inner sub-element.

## 4. Discovery workflow for an unknown SPA

When you point browser-harness at a site you have not seen before
and you need to read its data, the workflow is:

1. Open the page in a fresh `new_tab(url)`.
2. `wait_for_load()` + `wait(3)` for hydration.
3. Take a screenshot. Look at it. Note the structural anchors:
   lists, cards, threads, headers, sidebars, tabs.
4. Dump candidate selectors:
   ```python
   js("""(() => {
     const sels = ['.card', '.item', '.row', '[role="listitem"]', 'li', 'article', 'section'];
     const counts = {};
     for (const s of sels) counts[s] = document.querySelectorAll(s).length;
     return counts;
   })()""")
   ```
5. Pick the selector that matches the visual structure AND has
   the right count. If `.card` returns 17 and you see 17 items
   on screen, that is your anchor.
6. Probe inner classes of one item to find name, snippet, time,
   state:
   ```python
   js("""(() => {
     const card = document.querySelector('.card');
     return Array.from(card.querySelectorAll('*'))
       .filter(el => el.children.length === 0 && el.innerText.trim())
       .map(el => ({
         tag: el.tagName,
         cls: (el.className || '').toString().slice(0, 80),
         text: el.innerText.slice(0, 60)
       }));
   })()""")
   ```
7. Pick the leaf elements whose text matches name, snippet, time.
   For state, look at classes containing `active`, `selected`,
   `current`, `open`, or check `aria-current`, `aria-selected`
   attributes.
8. Write the queries. Save selectors and a sample payload to a
   `references/selectors.md` so the next person (or future you)
   does not have to redo discovery.
9. Test the full read flow against real data. If anything comes
   back empty, your selector is wrong. Re-probe.

## 5. Common pitfalls

### Reading `innerText` vs `textContent`

`innerText` respects visibility (hides display:none). `textContent`
returns all text including hidden nodes. For visible UI scraping,
`innerText` is what you want.

### Hover overlays can intercept valid coordinates

When a control's rectangle is in the viewport but clicking leaves the wrong navigation rail open, check for a hover overlay before repeating the click. In GA4, the global left rail can expand over the secondary report navigation.

1. Move the pointer to a neutral content area away from the rail, then wait for the overlay to collapse. Use a current unobstructed point, for example `cdp('Input.dispatchMouseEvent', type='mouseMoved', x=750, y=150)` when that point is clear in the live viewport.
2. Re-query the target's rectangle. Where needed, read `document.elementFromPoint(x, y)` and its nearest control to confirm that the intended element or its descendant receives the click.
3. Click the actual expansion chevron or report control and verify the expected submenu or report appeared.

Do not diagnose a dead handler from a valid bounding rectangle alone; the rectangle describes layout, not which overlay receives input.

### Visible text is not necessarily a leaf element

Discover controls through buttons, anchors, roles, and accessible names first. A button can contain ripple or focus-ring children while its label remains a direct text node, so `children.length === 0` can exclude the exact control you need. Conversely, searching every leaf's `textContent` can capture hidden serialized scripts. Filter for a nonzero visible rectangle and return a bounded label/role/rectangle record, not arbitrary whole-page markup.

### The first child might be a header

Real data lists often have headers, dividers, or skeleton
placeholders as the first children. Check the count returned by
your selector against the visible items. If they do not match,
your selector is too broad.

### Time format varies wildly

Sites emit relative ("2h ago"), short ("May 13"), full
("2025-05-13"), or session ("8:25 AM") timestamps. Do not try to
parse them into a single format. Return them as-is and let the
agent reason about them in plain text.

### Lazy-loaded content

LinkedIn messages, infinite-scroll feeds, and long comment
threads load more content on scroll. Your query only sees what
is in the DOM. To get more:

1. Find the scrollable container:
   ```js
   const candidates = document.querySelectorAll('.list, .feed, .thread');
   for (const el of candidates) {
     if (el.scrollHeight > el.clientHeight + 20) { scrollable = el; break; }
   }
   ```
2. Scroll it to the top (`scrollable.scrollTop = 0`) or trigger
   a scroll event.
3. `wait(2)` for the new content to render.
4. Re-query.

### Invisible challenge systems are normal

Many SPAs run invisible anti-bot systems (reCAPTCHA Enterprise,
hCaptcha) in the background that never present a visible
challenge to logged-in users. Do not flag these as anti-bot
signals. Only flag visible challenges (CAPTCHA iframes with
non-zero dimensions, "are you a robot" text, security check
pages). The reCAPTCHA on LinkedIn's messaging page is one
example; it is always there and is not a problem.

### Empty string vs null

In Python, `js()` returns the result of `Runtime.evaluate` with
`returnByValue: true`. Strings, numbers, booleans, arrays, and
plain objects come back as Python equivalents. `null` comes back
as Python `None`. `undefined` comes back as Python `None`
(silently, in some cases). Check for both.

## 6. When NOT to use browser-harness

If the task is "read public content from a site that does not
require auth", `web_extract` or `web_search` are much faster and
do not need a running browser. Reach for browser-harness
specifically when:

- The site requires login (you have a session in Chrome)
- The content is rendered by JS that fetch/extract cannot see
- The task needs clicks, form fills, multi-step navigation
- The site has paywalls that block API-level extraction but
  render for logged-in users

For pure scraping of public sites, do not use browser-harness.
The 100-300ms per call overhead adds up fast.

## 7. Worked example: LinkedIn messaging

This is the case that produced these patterns. Documented in full
in the `linkedin-helper` skill; the discovery sequence was:

1. `new_tab("https://www.linkedin.com/messaging/")` + `wait(15)` +
   `wait(3)`.
2. Health check via `js()` — looking for visible captcha iframes,
   security check text, auth redirects. Invisible reCAPTCHA is
   normal and ignored.
3. Inbox probe: `document.querySelectorAll('.msg-conversation-listitem')`
   returned 17. That selector was the anchor.
4. Inner probe of one item found the stable leaf elements:
   `.truncate` (name), `.msg-conversation-listitem__time-stamp` (time),
   `.msg-conversation-card__message-snippet` (snippet).
5. Active state probe: the listitem itself did NOT have an
   `--active` class. Looked at children. Found the inner link
   with `msg-conversations-container__convo-item-link--active`.
6. First click via `el.click()` did nothing. Diagnosed as
   synthetic click issue. Switched to coordinate click via
   `click(x, y)`. Worked.
7. First thread probe failed because the exact class
   `.msg-s-event-listitem--m2m-msg` did not match the actual
   class `msg-s-event-listitem--m2m-msg-followed-by-date-boundary`.
   Switched to `[class*="m2m-msg"]` attribute match. Worked.
8. First thread header probe failed because
   `.msg-s-thread-listitem` did not exist. Looked at the actual
   DOM, found the header was `.msg-title-bar`. Worked.

Total debugging time: about 20 minutes. With these patterns
documented, the next SPA can be done in about 5.

## 8. The "I keep clicking the wrong accordion row" failure mode

Recurring on retail sites with accordion-style category pickers
(AAP Brake Project Builder, AutoZone part finder, O'Reilly "Add to
project" panels). The failure loop:

1. Screenshot the page.
2. Read the screenshot, identify the row you want by its label
   ("Front Brake Pads").
3. Read approximate pixel coordinates from the screenshot.
4. Click those coordinates.
5. The row that expands is NOT the one you wanted — you clicked
   on "Front Brake Calipers" instead.
6. The screenshot you took in step 1 is now stale: other rows
   have shifted because of the expansion.
7. Click again using the original screenshot coordinates.
   Wrong again.
8. Take a new screenshot, but the page has expanded AND shifted
   rows. Guess again.

This burns user trust. Root cause is reasoning about pixel
coordinates from a screenshot instead of from the live DOM.
Screenshot coordinates are a snapshot; the DOM is the truth.

### Correct pattern: bound-rect-lookup via `js()`

Always resolve coordinates from a live DOM query, not from a
screenshot:

```python
# Find the row by its text label, return its center coordinates
coords = js("""(() => {
  const rows = document.querySelectorAll('[class*="category"], [role="button"], button');
  for (const r of rows) {
    if (r.innerText && r.innerText.trim() === 'Rear Brake Pads or Shoes') {
      const b = r.getBoundingClientRect();
      return { x: Math.round(b.x + b.width/2), y: Math.round(b.y + b.height/2) };
    }
  }
  return null;
})()""")
if coords:
    click(coords['x'], coords['y'])
```

Use substring matching (see pattern #3) on text content because
SPA text labels often have whitespace prefixes, suffixes, or
icon characters.

### When bound-rect-lookup fails

Some SPAs render category rows in a virtualized list or use
shadow DOM, so `querySelectorAll` returns nothing useful.
Diagnostic options, in order of preference:

1. Look for an `aria-label` attribute that matches the row name.
   SPAs often label buttons for screen readers even when the
   visible text is just an icon.
2. Find the row by the icon next to it (e.g., the `+` icon, the
   brake-pad SVG).
3. Ask the user to hover the row with their mouse, then read
   the coordinate from `page_info()`'s `sx`/`sy` (cursor
   position) or call `js("document.elementFromPoint(lastX,
   lastY).innerText")` to identify what they hovered.
4. Have the user click the row themselves, then read the new URL
   or page state.

### Two failed clicks → STOP and switch tactics

If you click the wrong row twice in a row, do not click a third
time. The accordion has shifted; your mental model of the page is
now wrong. Switch tactics:

- Use the site's plain text search bar. Always works, no click
  precision needed.
- Ask the user to do the click themselves.
- Fall back to phone/email to the vendor for part confirmation.

After two bad clicks the user will surface that explicitly
("why are you doing this?", "what are you doing?", "stop and
just tell me the parts"). That is the signal to stop, not the
signal to try harder.

## 9. Complex authenticated setup forms with repeatable assets

Use this sequence for multi-step ad dashboards and similar SPAs where a form contains repeated headline, description, sitelink, or location cards:

1. Read the current saved draft and identify the exact step, campaign, and field values before editing. A stepper can autosave while the final campaign remains unpublished.
2. Inspect the live DOM for the field label, its value, and its nearest card or dialog. Scope the input and its Add/Edit button to that labelled container; never assume the nth blank input belongs to the asset you intend.
3. Resolve a fresh `getBoundingClientRect()` for the control immediately before each click. After expanding a card, opening a dialog, adding an asset, or scrolling, query the field and button again because the surrounding form can shift substantially.
4. When a control is below the fold, find the scrollable ancestor (`scrollHeight > clientHeight`), scroll that container, then re-query the coordinates. Scrolling the preview or outer page may not move the form's internal stepper panel.
5. Enter one value at a time, then read back both the intended field and its character count before continuing. For a repeated-card editor, verify the saved card's visible title/value after pressing Create; a closed modal or a successful click alone does not prove that the intended card was saved.
6. If the field value appears in a neighboring field, a length counter is invalid, or the card still shows its placeholder, stop and correct that exact draft before proceeding. Do not batch further clicks on stale coordinates or infer success from a tool call returning without error.
7. Verify the saved draft's full asset list, campaign state, and final URL before leaving the page. Keep a draft distinct from a published or enabled campaign; publishing is a separate external action with spend consequences.

For text replacement, use the verified selection procedure below.

## 10. Replace an existing editable field

1. Reuse the populated tab. Resolve the visible labeled control, scroll it into view, get a fresh rectangle, click inside it, and confirm `document.activeElement === e`. If changing a previously entered answer, compare it to the expected original first so you do not overwrite intervening user edits.
2. Try Meta+A with `press_key('a', modifiers=4)`. For an editable textbox, use this read-only check with `e` bound to the exact editor:

   ```js
   const s = getSelection();
   return document.activeElement === e && s &&
     e.contains(s.anchorNode) && e.contains(s.focusNode) &&
     s.toString().trim() === e.innerText.trim();
   ```

   If Meta+A did not select it, try Ctrl+A with `press_key('a', modifiers=2)` and require the same check. This rejects document-wide selection or a selection in the wrong field. For a native single-line input, if select-all fails, use `press_key('Home')` followed by `press_key('End', modifiers=8)` and verify `e.selectionStart === 0 && e.selectionEnd === e.value.length`. Do not use this line-based fallback for wrapped textareas.
3. Call `type_text(new_text)` only after the full selection is verified. Tab out if the UI commits on blur, then read `value` or `innerText` again and check `aria-invalid` if exposed. Rich-text editors may turn inserted newlines into multiple paragraph breaks: verify both the exact words and visible paragraph layout rather than collapsing all whitespace and declaring success. Correct unintended blank paragraphs through normal editor input, or flag them for review. Do not reload or submit a form to verify a draft edit.
