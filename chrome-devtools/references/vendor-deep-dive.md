# Vendor Deep-Dive Reference

Companion to the SKILL.md "Vendor Deep-Dive Workflow" section. The full procedural playbook for browser-walkthrough-based vendor intelligence gathering. Trigger phrases: "research vendor X," "deep dive on Y," "competitor analysis on Z," "supplier evaluation for K," "do a deep dive with chrome dev tools on this website."

## When to use this vs the broader skill

Use this playbook when:
- The deliverable is a **structured vault note** (markdown file with TL;DR + spec tables + cross-links) saved to a specific project folder.
- The work involves walking through 3+ pages on a vendor site.
- The result will be referenced in future sales calls, procurement decisions, or competitive analyses.

Don't use this for:
- A quick lookup of one product price (use `web_search` or `web_extract`).
- A casual question about what a company does (use `web_search` + chat reply).
- A vendor you already have a deep-dive for that's less than 30 days old.

## Phase 1: Vault grep before browser

Before opening any browser, search the project's notes folder for the vendor name. Patterns that worked in production:

```bash
# Set NOTES_DIR to the project's notes directory
rg -i "vendor_name" "$NOTES_DIR/"
```

What you're looking for:
- Existing pricing tables (per-vendor pricing data often sits in a dedicated file like `market/<vendor>-pricing.md`)
- Earlier deep-dive notes (refresh rather than re-create)
- Competitive-landscape rows (one-line vendor summaries)
- Cross-references in strategy docs (where the vendor appears in positioning conversation)

**If existing data is <30 days old**, link to it rather than re-extracting. Note its source and the date it was last verified at the top of the new file.

**If no existing data exists**, plan a full walkthrough.

## Phase 2: Sitemap harvest

Vendor sites restructure often. Old URL citations die within weeks. The first thing you do after the home page is verify the canonical URL list via sitemap.

```bash
# Single-sitemap sites
curl -s -L -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36" \
  "https://www.example.com/sitemap.xml" | grep -oE 'https://www\.example\.com/[^<]+' | sort -u

# WordPress / Yoast sites with sitemap index
curl -s -L -A "..." "https://www.example.com/sitemap.xml"
# Look for <sitemap><loc>https://www.example.com/page-sitemap.xml</loc></sitemap>
curl -s -L -A "..." "https://www.example.com/page-sitemap.xml" | grep -oE 'https://www\.example\.com/[^<]+' | sort -u

# Blog posts (WordPress splits page and post sitemaps)
curl -s -L -A "..." "https://www.example.com/post-sitemap.xml" | grep -oE 'https://www\.example\.com/[^<]+' | sort -u
```

Then filter the sitemap output for product/category/landing URLs. The canonical URL list is your navigation map. Don't trust any URL cited in an older internal document without re-verifying on the day you write.

## Phase 3: Browser walkthrough

For each key page in the canonical URL list:

1. Announce the navigation target to the user ("I'll navigate to <URL> to check the product line").
2. `browser_navigate` to the URL.
3. `browser_snapshot` to get the accessibility tree.
4. Extract structured data: product names, prices, spec tables, customer logos, compliance badges.
5. Take note of: site footer disclaimers (often only place US-restriction language appears), home page news/press release block (acquisitions, contract wins, product launches), and the "Latest" / "New" sections (most-recent activity).

**Run multiple navigations in parallel** when the pages are independent (e.g., home page + product list + sitemap all in one tool-call batch). Independent reads can be batched.

**The IIFE wrapper for `browser_console`** (from SKILL.md) is required whenever you evaluate JS that uses `const`/`let`. The browser context persists across navigations and will collide on second call.

## Phase 4: When the snapshot is empty (canvas / iframe widget extraction)

Some sites render their content through canvas elements, video widgets, or iframe-loaded widgets that don't appear in the accessibility tree. Symptoms:

- `browser_snapshot` returns lots of navigation and footer elements but the article body / product spec section is empty.
- The page clearly has content (URL is right, page loads in browser) but no text comes through.

**Workaround:** pipe curl through Python's HTMLParser.

```python
# Pattern (use inside an execute_code block)
import urllib.request

req = urllib.request.Request(
    "https://www.example.com/press-release-url/",
    headers={"User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36"}
)
html = urllib.request.urlopen(req).read().decode('utf-8', errors='replace')

# Use the same TextExtractor pattern from the SKILL.md
```

Or via shell pipe (works for shorter extractions):
```bash
curl -s -L -A "Mozilla/5.0 ..." "https://www.example.com/press-release-url/" | \
  python3 -c "
import sys
from html.parser import HTMLParser

class TextExtractor(HTMLParser):
    def __init__(self):
        super().__init__()
        self.text = []
        self.skip = False
    def handle_starttag(self, tag, attrs):
        if tag in ('script','style','noscript'): self.skip = True
    def handle_endtag(self, tag):
        if tag in ('script','style','noscript'): self.skip = False
    def handle_data(self, data):
        if not self.skip:
            t = data.strip()
            if t: self.text.append(t)

p = TextExtractor()
p.feed(sys.stdin.read())
print('\n'.join(p.text))
"
```

When you use this, mark the extraction in the deep-dive's provenance section so future readers know where the text came from.

## Phase 5: Cross-reference, don't re-extract

If `market/cuas-pricing-research-<date>.md` or any equivalent pricing/scope file already has per-vendor data:

- **For pricing**: link to the existing file, don't re-extract. Quote the existing figure, date-stamp it, and note any deltas.
- **For product line**: cross-reference the existing rows, only fill gaps with new walkthrough data.
- **For competitive positioning**: link to `competitive-landscape.md` and `strategy/positioning.md` rather than duplicating.

This keeps the vault from rotting. The pricing file stays authoritative. The deep-dive file stays current.

## Phase 6: The deep-dive template

Use this structure for every vendor deep-dive. It ages well because every section answers a future reader's question:

```
# <Vendor Name> — Vendor Deep-Dive

Last updated: YYYY-MM-DD
Source: Direct browser walkthrough of <vendor-domain> via Chrome DevTools (Hermes),
cross-referenced against <existing project files>.
Status: REFERENCE DATA. Verified vendor profile.

---

## TL;DR — What matters for <the project>
<2-3 paragraphs. The single most important thing first. Second-most-important second.
Third-most-important third. A future reader can use this section to quickly reacquire context.>

## 1. <Acquisition / corporate context, if relevant>
## 2. Product line (verified YYYY-MM-DD from <URLs>)
## 3. <Key product spec table>
## 4. <Compliance / regulatory posture>
## 5. Why this matters for <the project>
### <Tier A lane> — direct competitor / supplier
### <Tier B lane> — adjacent / not relevant
### <Tier C lane> — adjacent
## 6. Risks and unknowns
## 7. Strategic cross-links
## 8. Provenance
## 9. Honest caveats / what I did NOT verify
## 10. Action items for the next session
```

Key sections that distinguish a deep-dive from a one-liner:
- **Section 5** (why it matters for the project) — explain the implications for the project's goals and competitive position.
- **Section 9** (what I did NOT verify) — explicit. Vendor numbers that are self-reported, URLs that 404'd, fields that the public site doesn't publish.
- **Section 10** (action items) — concrete next moves. If nothing actionable came out of the deep-dive, it's a sign the vendor isn't actually relevant.

## Phase 7: Update the cross-references

A deep-dive without cross-reference updates is a broken artifact. After every vendor deep-dive:

1. **Vendor-matrix.csv** — add a row with: company, hq, product, price_range, tier, project_relevance, note. One row per vendor.
2. **Market-folder INDEX.md** — add the deep-dive file to the table. If the folder doesn't have an INDEX.md, create one.
3. **Project root INDEX.md** — update the folder map to include the new file and any new subfolders.
4. **`competitive-landscape.md`** — if the vendor had a row there, link to the new deep-dive.
5. **Strategy documents** — link to the new deep-dive when the vendor appears in a related section.

## Phase 8: Honest provenance and caveats

The provenance section of every deep-dive should answer:
- Which URLs were verified live on which date?
- Which existing vault files were cross-referenced?
- Which extraction method (browser_snapshot vs canvas-extraction vs API) was used per page?
- Which fields are vendor-published vs estimated vs unverified?

The caveats section should answer:
- Which URLs returned 404 despite being cited in older internal documents?
- Which spec fields were not published on the vendor site?
- Which vendor numbers are self-reported and should get the Feynman discount?
- Which pages rendered through canvas/video widgets and didn't yield text via browser_snapshot?

Without these sections, future readers can't tell what's verified and what's inferred.

## Common pitfalls (cross-reference with SKILL.md "Vendor Deep-Dive Workflow" pitfall list)

1. **Site restructure is the norm, not the exception.** Always re-verify URLs via sitemap on the day of writing.
2. **Site footer disclaimers hide in plain sight.** Read at least one product page footer before writing the deep-dive.
3. **Canvas / video widget sites** (Anduril in particular) render minimal text in the accessibility tree. State explicitly in the note which pages used which extraction method.
4. **Acquisitions change the vendor's posture overnight.** Check the home page banner and recent press release block first — a "now part of" headline changes the entire story (Dedrone's Axon acquisition, Gateworks's Ezurio acquisition).
5. **ASX-listed vendors (DroneShield) have public earnings calls.** The investor relations page is often the source of the cleanest product/sales numbers.
6. **"Request Pricing" is the default for many industrial vendors.** Don't try to extract a price that isn't published. Quote a relevant existing price band or clearly labeled industry estimate, and state the source.

## Example output

Use the project’s own notes directory and naming convention for the resulting files. Cross-reference the new note from the relevant folder index, project index, and vendor matrix when those files exist.