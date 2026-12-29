# SPA Navigation Inspection

## When to Use

Browser snapshots show a flat or collapsed navigation tree, but the page is an SPA (Single Page Application) with dropdown folders or dynamically loaded menu items. Use this when you need to audit an SPA's actual nav structure — all hrefs, folder labels, and sub-page URLs — and a standard browser_snapshot only shows top-level items or shows items as collapsed/flat.

## The Problem

SPA navigation (React, Next.js, Vue, etc.) often uses:
- CSS `display: none` or `visibility: hidden` for closed dropdowns
- Dynamic DOM injection after page load
- aria-expanded states that require interaction to reveal children
- Accessibility trees that only show expanded state, not hidden children

A browser_snapshot in these cases shows the top-level item (e.g., "CONDITIONS") but not the sub-pages beneath it. Misreading this leads to incorrect audit findings — e.g., reporting a nav item as a 404 when it is actually a live dropdown with multiple sub-pages.

## The Technique

### Step 1: Use Browser Console JavaScript

After navigating to the page, run this in the browser console to get all nav links with their actual hrefs:

```javascript
const nav = document.querySelector('nav') || document.querySelector('[role="navigation"]') || document.querySelector('header');
const links = nav ? nav.querySelectorAll('a') : document.querySelectorAll('a');
Array.from(links).map(a => ({ text: a.textContent.trim(), href: a.href })).filter(l => l.text.length > 0)
```

This returns the full list of nav links as the browser actually renders them — including those inside closed dropdowns.

### Step 2: Check for Dropdown Folder Labels

Some nav items are folder/dropdown labels without their own href (e.g., `href="#"` or `href="javascript:void(0)"`). Filter for these:

```javascript
// Find nav items that are dropdown labels (no real href)
const dropdownLabels = Array.from(links).filter(a =>
  !a.href || a.href.endsWith('#') || a.href === window.location.href
).map(a => a.textContent.trim())
```

### Step 3: Click to Expand Dropdowns (if needed)

If the console approach doesn't work, click the dropdown trigger first:
1. `browser_click(ref)` on the dropdown nav item
2. Wait a moment for the DOM to update
3. Run the console expression again to get the now-visible children

### Step 4: Audit Each Sub-Page

For each discovered sub-page URL, navigate and check:
- Title (to confirm the page exists and is the right content)
- Schema (via browser_console: `document.querySelector('script[type="application/ld+json"]')?.textContent`)
- Word count and basic content quality

## Key Lessons

- Never report a nav item as broken based solely on a browser_snapshot showing it as collapsed
- SPA dropdowns often use `aria-expanded` — if `expanded=false` in the snapshot, the item is a folder, not a broken link
- Folder labels in the nav (e.g., "CONDITIONS", "ABOUT") with no valid href of their own are normal — their sub-pages are what matters
- Always verify the actual sub-page URLs via browser console before auditing those pages individually

## Verification

After using this technique, you should have:
- A complete list of all nav item labels and their hrefs
- Confirmed which items are folder/dropdown parents vs. actual pages
- Verified status of key sub-pages (not just the folder label)
