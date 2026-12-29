# Reading Rich Product/Listing Pages via `document.body.innerText`

## When to use

E-commerce PLPs (product listing pages), search results, dashboards, and any page where `browser_snapshot` returns empty but the page is rendering correctly. The pattern was developed on a parts retailer (Advance Auto Parts) where `browser_snapshot` returned "(empty page)" on every product listing, and screenshot-based coordinate clicking was failing because React-controlled rows shifted when neighbors expanded.

## The technique

### Step 1: Read the page text in one call

```python
browser-harness <<'PY'
text = js("document.body.innerText")
print(f"length: {len(text)}")
print(text)
PY
```

This returns the rendered text exactly as a user sees it. Works on React, Vue, Ember, Next.js. Misses canvas/WebGL. Includes dynamic content (stock at store, fitment badges, current promo banner).

### Step 2: Slice for very long pages

```python
text = js("document.body.innerText.slice(20000, 40000)")
```

`document.body.innerText` on a long PLP is typically 10k-50k chars. Slicing works because `innerText` returns a single string. `slice(20000, 40000)` past the end returns empty string silently — always print `length` first to confirm you have data before slicing.

### Step 3: If you need structured data, parse from text

Most PLPs have a regular structure in the rendered text (brand label, then product name with the brand in bold, then price, then part number, then fitment line). A simple regex pass turns it into a list of dicts:

```python
import re
text = js("document.body.innerText")
# Example pattern: "$NN.NN\n\nBrand Name Product description\n\nPart # ABC123\n..."
matches = re.findall(r'\$\s*(\d+\.\d{2})\s*\n+([^\n]+)\n+Part\s*#\s*([A-Z0-9]+)', text)
for price, name, part in matches:
    print(f"{part:15s} {price:>8s}  {name.strip()[:60]}")
```

### Step 4: Identify "Show More" / pagination controls

If the brand filter sidebar says "Show More" or pagination shows page 2/3, find the control element with `getBoundingClientRect`:

```python
# Find the visible element containing "Show More" as its only text
pos = js("""
(() => {
  const all = Array.from(document.querySelectorAll('button, a, span'));
  const t = all.find(el => el.innerText && el.innerText.trim() === 'Show More');
  if (!t) return 'not found';
  const r = t.getBoundingClientRect();
  return JSON.stringify({x: Math.round(r.x + r.width/2), y: Math.round(r.y + r.height/2)});
})()
""")
```

If not found: the "Show More" might be rendered as a CSS pseudo-element (`::after`), be inside a parent with click handlers but no text of its own, or be loaded lazily. In that case:

1. Try `Array.from(document.querySelectorAll('*')).find(el => el.textContent && el.textContent.trim() === 'Show More')` (textContent includes hidden elements).
2. Try clicking the parent container — the "Show More" label is usually a child of a clickable wrapper.
3. Skip the "Show More" entirely — the full brand list is often already in the innerText dump.

## Concrete worked example: automotive parts listing extraction

Goal: extract exact-fit products, part numbers, prices, and stock status from an automotive parts listing page.

```python
# Navigate to the rear brake pads category for the saved vehicle
goto("https://shop.advanceautoparts.com/web/SearchResults?searchTerm=rear+brake+pads&filterValue=isFitted_uFilter%3AExact+Fit&autoSuggest=false&storeId=9560")
wait(4)

# Single-call text dump
text = js("document.body.innerText")
# length was ~16k chars — printed in full revealed:
# - 15 exact-fit results
# - Sidebar brand filter (Brembo 3, Carquest Premium Gold 3, etc.)
# - Each product card: brand + name + price + part number + fitment + stock at store
# - Free Carquest Standard pads with 2 Carquest rotors promo banner

import re
# Pattern: $NN.NN\n\n<Brand> <description>\n\nPart # <SKU>\n<reviews>\n<warranty>\n<fitment line>
products = re.findall(
    r'\$\s*(\d+\.\d{2})\s*\n+'
    r'([A-Za-z][^\n]+?)\s*\n+'
    r'Part\s*#\s*([A-Z0-9]+)',
    text
)
for price, name, part in products:
    print(f"{part:15s} ${price:>7s}  {name.strip()[:60]}")
```

Output included every fitment-eligible pad, distinguished from non-fitting pads by the "Exact fit for your 2022 Volkswagen Taos SEL" line below each one. This let the user pick parts without any UI clicks at all.

### Facebook Marketplace search extraction

Marketplace results are a React grid. Two extractions cover it:

1. Listing cards with URLs, for price/title/location:

```python
import json
data = js("""(() => {
  const out = [];
  const as = Array.from(document.querySelectorAll('a[href*="/marketplace/item/"]'));
  for (const a of as) {
    const txt = (a.innerText || '').replace(/\n+/g, ' | ').trim();
    if (txt) out.push({href: a.href, text: txt.slice(0,120)});
  }
  return JSON.stringify(out);
})()""")
items = json.loads(data) if data else []
```

Dedupe by `href`; the grid renders each card more than once. After the newline-to-pipe replace, each card reads as price | title | location.

2. `document.body.innerText` for the whole page gives the location filter, the "Sort by" controls and every card in reading order.

Open a listing with `goto(item_url)` in the same agent tab, read `document.body.innerText`, and cut it at "Related searches" or "Seller information" to drop the recommended-items tail. Close that tab when done; never navigate the user's existing Marketplace tab.

Search the specific model names, not the generic category term: a generic "drone" search mixes toy quadcopters with real aircraft and buries the models that matter.

## Pitfalls

- **innerText returns "empty page" sometimes**: this happens when the page is mid-render (React hasn't mounted) or when the page is in an SPA route that hasn't fully initialized. Re-run with `wait(2)` first.
- **innerText on a page with a modal open** returns the modal content, not the underlying page. Close modals first if you need the underlying data.
- **Prices rendered with currency symbol + line break** (the AAP pattern: `$` on one line, `NN.NN` on the next) require regex that handles the newline, not just `\$\d+\.\d{2}`.
- **Brand name sometimes appears twice** (once in the filter sidebar count, once in the product card). When parsing, be aware that the sidebar section comes before the product cards in the rendered text, so simple line-by-line parsing will conflate them.
- **"Excluded from discounts" badges** (like PowerStop pads on AAP) mean the JULYFIX coupon doesn't apply to that product. Always capture this in your parse if price totals matter.
