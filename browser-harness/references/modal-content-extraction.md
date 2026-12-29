# Hidden Modal / Accordion Content Extraction

## When to use

A page has click-to-expand modals, accordions, or "MEET [NAME]" toggle grids. The snapshot shows the trigger labels (e.g. names) but NOT the content inside (e.g. titles, bios). The data IS in the DOM — just split across leaf nodes inside a hidden container. You need that content without playing whack-a-mole clicking each toggle.

Real cases: corporate "Meet the Team" pages, leadership modals, FAQ accordions, feature comparison accordions, bios on conference speaker grids.

## Why not just click each toggle

Three reasons:
1. **Synthetic click often doesn't open SPA modals.** React/Ember/Vue event delegation ignores `el.click()` from `js()`. You'd need real coordinate clicks.
2. **Even with real clicks, you re-snapshot after every click** — 9 leaders = 9 round trips. Slow.
3. **The data is already in the DOM.** You don't need to trigger any state change. The modal markup is rendered server-side or in the initial bundle; only the visibility/aria state changes on click.

## The technique — DOM keyword scan

Read every element, keep only leaf nodes (no children) whose text matches title/role keywords. Pair the matches with the nearest preceding name.

```javascript
(function() {
  const all = Array.from(document.querySelectorAll('*'));
  const out = [];
  all.forEach(el => {
    const t = (el.textContent || '').trim();
    if (t.length < 200 && /(Chief|VP|President|Director|Manager|Account|Operations|Officer|Supervisor|Coordinator|Controller)/.test(t)) {
      // Keep leaf nodes only — avoids duplicating text from parent containers
      if (el.children.length === 0 || el.tagName === 'P') {
        out.push(t);
      }
    }
  });
  return [...new Set(out)];
})()
```

Filter `el.children.length === 0` (or `P` which is often a leaf) — otherwise the same text appears 5+ times because every parent node contains the same children.

The `length < 200` cap drops "we accidentally matched an entire page paragraph that contains the word 'Operations'."

## Pairing names with titles

The trigger label (e.g. "DANA SHAW") and the hidden title (e.g. "Chief Information Officer") are usually adjacent siblings or near each other in the DOM tree. Two ways to pair them:

**Approach A: positional pairing** — sort matches by their order in `document.querySelectorAll('*')` and pair them up.

**Approach B: textContent proximity** — for each title, look at the parent's textContent. Split on newlines or whitespace. The first chunk is usually the name, the second is the title.

```javascript
(function() {
  const all = Array.from(document.querySelectorAll('*'));
  const leaders = [];
  all.forEach(el => {
    const t = (el.textContent || '').trim();
    if (t.length < 200 && t.length > 5) {
      // Look for "Name\nTitle" or "Name Title" patterns
      const m = t.match(/^([A-Z][A-Z .'\-]+)\n([A-Z].{3,80})$/);
      if (m && /(Chief|VP|President|Director|Manager|Account|Operations|Officer|Supervisor|Coordinator)/.test(m[2])) {
        leaders.push({ name: m[1].trim(), title: m[2].trim() });
      }
    }
  });
  return leaders;
})()
```

## Bonus: typo detection

If a name is misspelled in the trigger label (e.g. "Marisol Mortola") and correct in the modal body (e.g. "Marisol Mosquera, Bookkeeper"), the keyword scan returns the corrected version. Run a cross-check:

```javascript
(function() {
  const all = Array.from(document.querySelectorAll('*'));
  return all.filter(el => el.textContent && el.textContent.includes('Marisol'))
    .map(el => el.textContent.trim().slice(0, 200));
})()
```

This dumps every node mentioning "Marisol" — you can scan by eye for the canonical form.

## When this technique fails

- **Content is loaded on click** (e.g. fetches bio JSON from an API). The DOM has nothing until the click. In this case you have no choice — click each one and re-snapshot.
- **Content is in an iframe** or shadow DOM. The scan only sees the top document. Use `el.shadowRoot.querySelectorAll(...)` for shadow DOM; iframes need a separate `cdp` call with the frame's targetId.
- **Data is in an `<svg>` or canvas**. Text content scan won't help — fall back to vision or a different selector.
- **The page is hydration-locked** (Next.js SSR with no client render). Sometimes the modal markup isn't in the initial HTML at all. `wait_for_load()` + 2-3s extra wait, then retry.

## Quick dispatch table

| Symptom | Use this technique? |
|---|---|
| Snapshot shows names, you need titles | YES — that's the whole point |
| Snapshot shows nothing, you need data inside accordions | YES |
| Snapshot shows the modal already open | NO — just read the visible text |
| Click triggers a fetch that loads new content | NO — click and re-snapshot |
| Data is in a separate origin iframe | NO — different targetId needed |

## Verification

After running the technique, you should have:
- A complete name → title map for every modal/accordion entry
- Confirmation the keyword set covers the titles on the page (peek at the page first to add site-specific terms)
- Cross-check: the number of names in the trigger labels should match the number of titles returned

## Example: corporate "Meet the Team" page (production-tested)

The Batallan Group, Property Works, Painters on Demand all have leadership grids with hidden modals. Workflow that worked for all three:

1. `browser_navigate` to `/about/` (or wherever the leadership grid lives)
2. `browser_snapshot` to confirm the trigger labels are visible (names appear)
3. `browser_console(expression="...IIFE keyword scan...")` to extract titles
4. If a name is suspect, run the typo-cross-check IIFE
5. Build the org chart from the name→title pairs

Total: 3 browser calls, no clicks, all 9 leaders extracted in one shot.
