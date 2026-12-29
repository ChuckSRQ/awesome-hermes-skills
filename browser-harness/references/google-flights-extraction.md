# Google Flights price extraction via browser-harness

Use when researching current round-trip airfare between specified airports and dates.

## Why browser-harness and not web_search

`web_search` returns "starting from $X" headlines that are generic to a route,
not the specific date requested. For "what's the cheapest flight from
ABC to Denver the second weekend of October" you need the actual calendar
results, not a search snippet. Google Flights renders the calendar/results
client-side — only `js()` against the rendered DOM gets the real numbers.

## URL format that locks both destination AND dates

Google Flights' `q=` query parameter is keyword-only — passing
`q=Flights+from+ABC+to+DEN+<depart-date>+to+<return-date>` triggers the FROM/TO/DATE fields
correctly **most** of the time, but the URL hash `#flt=...` form is the
canonical binding:

```
https://www.google.com/travel/flights?q=Flights+from+ABC+to+DEN+<depart-date>+to+<return-date>&curr=USD
```

**Diagnostic to confirm dates bound correctly:** after `goto_url`, check
`document.body.innerText` for a string like
`Track prices from Example City to Denver departing <depart-date> and returning <return-date>`.
If you see that line, dates are locked. If you see "Popular trips from Example City"
with Google's preferred dates instead, the `q=` keyword was not parsed into the
date fields — try a slightly different URL phrasing (e.g. add `+returning`
or `+through`) or fall back to clicking the date picker UI.

**Diagnostic to confirm destination bound:** the page title should read
`"Example City to Denver | Google Flights"`. If it reads `"Find Cheap Flights from
Example City"` instead, the destination field did not parse and you are on the
explore-anywhere page. Bail and retry — extracting from explore mode returns
Google's suggested-destinations list, not the route you asked about.

## Extracting the cheapest price and nonstop count

The result block follows a stable shape:

```python
import re, time

text = js('document.body.innerText')

# Pattern 1: "Cheapest\nfrom $XXX" (most common, two-line layout)
m = re.search(r'Cheapest\s*\n?from\s*\$?(\d[\d,]*)', text)

# Pattern 2: "$XXX round trip" inline in result blocks (fallback when pattern 1 misses)
if not m:
    m = re.search(r'\$(\d{2,4})\s*round trip', text)

price = m.group(1) if m else None

# Nonstop availability signal: count "Nonstop" mentions in the result list
nonstop_count = text.count('Nonstop')
```

**Why both patterns:** the first miss is usually a parsing artifact (newlines,
HTML entities rendered as soft breaks). When pattern 1 returns nothing, pattern
2 finds the first actual flight card. If both return None, the page failed to
load results — usually a rate-limit page or a CAPTCHA wall, not a real "no
flights" answer.

## Distinguishing rate-limit from "no flights"

If both regexes return None AND the page title still reads
`"Example City to Denver | Google Flights"` AND `nonstop_count` is 0:

- Most likely **rate-limited**. Google throttles scripted queries at ~20-30
  per minute. Add `time.sleep(5)` between `goto_url` calls and retry.
- Less likely: that route genuinely has no inventory. Check the URL hash
  binding, then try a different date.

If `nonstop_count > 0` but both regexes miss, parsing is the issue, not
availability — drop into a more permissive regex or read the
`'Top departing flights'` block with `idx = text.find('Top departing flights')`
and slice the next ~800 chars.

## Batch comparison pattern (10+ destinations)

For "cheapest flights from ABC to anywhere with mountains, weekends in
October" type requests:

```python
candidates = [
    ('Denver', 'DEN'),
    ('Salt Lake City', 'SLC'),
    ('Asheville', 'AVL'),
    # ...
]

results = {}
for name, code in candidates:
    url = f'https://www.google.com/travel/flights?q=Flights+from+ABC+to+{code}+<depart-date>+to+<return-date>&curr=USD'
    goto_url(url)
    time.sleep(4.5)  # 4-5s avoids the throttle; <3s trips the rate limit

    text = js('document.body.innerText')
    m = re.search(r'Cheapest\s*\n?from\s*\$?(\d[\d,]*)', text)
    if not m:
        m = re.search(r'\$(\d{2,4})\s*round trip', text)
    price = m.group(1) if m else 'N/A'
    results[name] = {'price': price, 'nonstop': text.count('Nonstop')}

# Sort cheap-first; "N/A" sorts last
ranked = sorted(results.items(),
                key=lambda x: int(x[1]['price'].replace(',', ''))
                if x[1]['price'].replace(',', '').isdigit() else 999999)
```

**Sleep is the throttle.** 4.5s per query gave 100% success on a 20-destination
batch in a single session. 2s per query trips the throttle after ~12
destinations and returns blanks for the rest. If you need faster, parallel
across two Chrome profiles — don't parallelize within one.

## Comparing multiple origin airports

When the request permits nearby airports, compare each origin separately:

```python
origins = ['ABC', 'DEF']
for origin in origins:
    url = f'https://www.google.com/travel/flights?q=Flights+from+{origin}+to+AVL+<depart-date>+to+<return-date>&curr=USD'
    goto_url(url)
    time.sleep(4.5)
    # ... extract as above
```

Compare the returned itineraries directly. A lower fare may be offset by
transportation to a farther airport, baggage fees, or schedule constraints.

## Filter results the user actually asked for

A 20-city batch will return destinations that look cheap but fail the
request's constraints (no nonstop, no required terrain, poor walkability, or
other stated needs). Filter at analysis time, not query time — Google Flights does not
expose a programmatic way to combine "nonstop only" + "mountains" + "kid
friendly," and pre-filtering by hand-culling the candidate list to places
that match all constraints is faster.

Common filter rules:
- **Direct flight required** → `nonstop_count > 0`
- **Mountains visible** → drop flat-terrain cities (Raleigh, Indianapolis,
  Memphis, Kansas City, Charlotte) even if the price is low
- **Walkable town** → favor places with a compact downtown (Asheville,
  Savannah, Boulder, Burlington VT, Santa Fe) over drive-everywhere
  destinations (Denver, SLC)
- **Specific accessibility needs** → favor places that match stated mobility,
  age, or activity requirements

## Tab hygiene — applies more here than anywhere

Multi-destination flight comparison leaves the worst tab litter of any
research pattern. A 20-destination batch = 20+ Google Flights tabs in the
user's browser.

- **Reuse one tab with `goto_url`** instead of `new_tab` for the batch. Each
  search is independent; you never need two open simultaneously.
- After the batch, `js('window.close()')` on the current tab. The
  browser-harness workspace is shared with the operator — leaving 20 tabs open is
  a tab-bar takeover.
- If you started with `new_tab` (you shouldn't have), call `list_tabs()`,
  identify the tabs you opened, and close them individually.

See the **Tab hygiene when opening multiple tabs** section in the parent
SKILL.md for the full rule.