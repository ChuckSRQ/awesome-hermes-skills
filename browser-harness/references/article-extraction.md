# Browser Article Extraction — Chunking via Console

When Firecrawl/web scraping is paywalled AND browser_snapshot doesn't return full article text (common with Britannica, Wikipedia, long-form news), use this method.

## The Technique

Use `browser_console` expression to extract article content in character-range chunks:

```javascript
document.querySelector('article').innerText.substring(0, 8000)       // first 8K chars
document.querySelector('article').innerText.substring(8000, 16000)  // next 8K
document.querySelector('article').innerText.substring(16000, 24000) // and so on
```

The `article` element selector works on most structured content sites (Britannica, Wikipedia, Medium, news sites). Adjust selector if needed (e.g., `document.querySelector('main')`, `document.querySelector('.article-body')`).

## Step-by-Step

1. **Navigate to the article** — `browser_navigate(url)`
2. **Confirm the article element exists** — try in browser console: `document.querySelector('article')?.innerText?.length` to get total article length
3. **Extract in 8K-char chunks** — `browser_console` with `document.querySelector('article').innerText.substring(start, end)` per chunk
4. **Iterate** — increment offset by ~8000 until you get empty text
5. **Combine** — concatenate all chunks in your response/analysis

## Why This Works

- `browser_snapshot` truncates at ~6600+ elements or large DOM trees
- `browser_vision` may return errors on dense text pages
- `web_extract` (Firecrawl) requires paid credits
- `browser_console` has direct DOM access and no element-count limit
- Britannica articles run 40,000–80,000+ chars, requiring 5–10 chunks

## Chunk Size Guidance

| Article length | Chunk size | # calls |
|---|---|---|
| < 8K chars | 1 chunk | 1 |
| 8K–16K | 2 chunks | 2 |
| 16K–40K | 5 chunks | 5 |
| 40K–80K | 10 chunks | 10 |
| > 80K | 10+ chunks | 10+ |

## Selector Variations

```javascript
// Britannica, Wikipedia
document.querySelector('article').innerText

// Generic / news sites
document.querySelector('main').innerText
document.querySelector('.article-body').innerText
document.querySelector('[role="main"]').innerText

// Get total length first
document.querySelector('article').innerText.length
```

## Limitations

- Requires the article to be fully loaded (no lazy-load infinite scroll issues)
- No images — only text content
- Script-dependent pages (React/Vue apps) may render differently
- Authentication-gated content won't work

## Verification

After extraction, confirm you got the full article by checking:
```javascript
// Does last chunk return empty?
document.querySelector('article').innerText.substring(80000, 88888)
// Should return "" if article is < 80K chars
```

---

## Wikipedia: Reliable Extraction Patterns

Wikipedia has a non-standard DOM structure that breaks the naive "walk h2 siblings" approach. Content paragraphs are NOT direct siblings of `<h2>` headings — they're inside `<section>` wrappers or nested deeper. Standard sibling-walking returns empty strings silently.

### Pattern 1: `http_get` + Regex (most reliable for large articles)

Use when you need paragraphs from a known index range and browser-harness CDP returns empty or truncated results:

```python
browser-harness <<'PY'
content = http_get("https://en.wikipedia.org/wiki/Topic")
import re
# Strip scripts and styles
content = re.sub(r'<script[^>]*>.*?</script>', '', content, flags=re.DOTALL)
content = re.sub(r'<style[^>]*>.*?</style>', '', content, flags=re.DOTALL)
# Start at mw-content-text
start = content.find('id="mw-content-text"')
if start > 0:
    content = content[start:start+500000]
# Extract paragraphs
paras = re.findall(r'<p[^>]*>(.*?)</p>', content, re.DOTALL | re.IGNORECASE)
text = ''
for i, p in enumerate(paras[30:120]):
    clean = re.sub(r'<[^>]+>', '', p)
    clean = re.sub(r'\[(\d+)\]', '', clean)
    clean = clean.strip()
    if clean:
        text += f"[{i+30}] " + clean + '\n\n'
print(text[:20000])
PY
```

Adjust `paras[30:120]` based on article length. Larger articles may need a bigger window (up to `paras[0:300]`). The window size `500000` chars should capture the full content area for typical Wikipedia articles.

**Why this works:** `http_get()` bypasses the CDP daemon entirely — no WebSocket, no daemon state issues. Raw HTML is clean and processable. The `find('id="mw-content-text"')` anchor ensures you're in the right region.

### Pattern 2: CDP `js()` with paragraph index range

Use for shorter articles or when you need specific sections:

```python
browser-harness <<'PY'
new_tab("https://en.wikipedia.org/wiki/Topic")
wait_for_load()
wait(2)
content = js("""
(() => {
  const paras = document.querySelectorAll('#mw-content-text p');
  let text = '';
  for (let i = 0; i < Math.min(paras.length, 25); i++) {
    text += paras[i].innerText + '\n\n';
  }
  return text;
})()
""")
print(content[:4000])
PY
```

For articles > 25 paragraphs, use a slice like `paras[25:55]` and iterate.

### Pattern 3: Section extraction via `h.closest('section')` (unreliable — avoid)

```python
# THIS PATTERN FAILS ON WIKIPEDIA — included for completeness only
# DO NOT use for Wikipedia article extraction
content = js("""
(() => {
  let node = h.closest('section') || h.parentElement;  // NOT reliable on Wikipedia
  let sibling = node.nextElementSibling;
  while (sibling && sibling.tagName !== 'H2') { ... }
})()
""")
```

Wikipedia's DOM does not consistently use `<section>` wrappers at the right granularity. This pattern works on some Wikipedia-style pages but silently returns empty strings on others. Use Pattern 1 or 2 instead.

### When to use which

| Situation | Pattern |
|---|---|
| Large article (>100 paragraphs), need many sections | Pattern 1 (`http_get` + regex) |
| Medium article, specific section/paragraph range | Pattern 2 (CDP `js()` with index range) |
| Fast summary (<25 paragraphs) | Pattern 2 with `Math.min(paras.length, 25)` |
| CDP daemon fails / returns empty | Pattern 1 (bypasses CDP entirely) |
| Wikipedia section navigation via TOC links | `new_tab("https://en.wikipedia.org/wiki/Topic#Section_Name")` then Pattern 2 |

### Getting all section headings (for finding what to extract)

```python
browser-harness <<'PY'
new_tab("https://en.wikipedia.org/wiki/Topic")
wait_for_load()
wait(1)
headings = js("""
(() => {
  const all = document.querySelectorAll('#mw-content-text h2, #mw-content-text h3');
  return Array.from(all).map(e => e.innerText.trim()).join('|');
})()
""")
print(headings)
PY
```

This returns a `|`-separated list of all h2 and h3 headings. Use it to identify which sections to extract before doing the full extraction.

---

## Fortune.com: Reliable Article Extraction

Fortune articles load reliably with `document.querySelector('article')` selector. They contain substantial full interview quotes in context and are a preferred primary source for business figures.

**Pattern:**
```javascript
// Extract full Fortune article
document.querySelector('article').innerText

// Check length first
document.querySelector('article')?.innerText?.length

// For long Fortune articles (>16K chars), extract in chunks
document.querySelector('article').innerText.substring(0, 8000)
document.querySelector('article').innerText.substring(8000, 16000)
document.querySelector('article').innerText.substring(16000, 24000)
```

**Verified working (2026-05-29):** Fortune 2024 profile pieces and 2025 investor interviews both extract cleanly and contain verified quotes in full interview context. Fortune redirects article URLs (e.g., `/article/spanx-founder...` redirects to `/2024/02/27/...`). Use `page_info().url` after navigation to get the final URL for citation.

**Why Fortune over other business outlets:** Forbes has frequent 404s on older articles. Inc.com archives are inconsistent via Wayback Machine (article body often missing from DOM). Fortune is the most reliable for full-text extraction of business figure profiles.

---

## Project Gutenberg: Book Extraction

When downloading full books (not articles), the plain text version (`-0.txt`) is more useful than the HTML version. Follow this pattern to segment a book into chapters:

### Step 1: Find Chapter Markers

```python
browser-harness <<'PY'
content = http_get("https://www.gutenberg.org/files/132/132-0.txt")
lines = content.split('\r\n')
for i, line in enumerate(lines):
    line = line.strip()
    if 'Chapter' in line or 'CHAPTER' in line:
        if len(line) < 80:  # filter junk
            print(f"[{i}] {line}")
PY
```

### Step 2: Extract Chapters by Character Position

Once you have line indices, convert to character offsets and save each chapter:

```python
chapter_positions = [
    (83200, "I. LAYING PLANS"),
    (92061, "II. WAGING WAR"),
    # ... more chapters
]
for i, (start, name) in enumerate(chapter_positions):
    end = chapter_positions[i+1][0] if i+1 < len(chapter_positions) else len(content)
    chapter_text = content[start:end].strip()
    safe_name = re.sub(r'[^a-zA-Z0-9_]', '_', name)[:30]
    with open(f'/path/to/library/{safe_name}.txt', 'w') as f:
        f.write(chapter_text)
```

**Key insight:** Chapter headings appear twice in the plain text — once in a preface/table of contents section (small lines, at low line indices), then again as actual section headers (all-caps, at high character positions). The second occurrence is the one to use for extraction. Always confirm by checking `content[idx:idx+100]` matches what you expect.

**Finding the right positions:** The `http_get` raw text has `\r\n` line endings. When splitting with `.split('\r\n')`, line indices map to character positions approximately as `char_pos ≈ line_index * ~85` for typical Gutenberg text. Use the print approach above first to get exact line numbers, then derive character positions from the raw content access.

### Gutenberg URL Patterns

| Format | URL | Use case |
|---|---|---|
| Plain text | `https://www.gutenberg.org/files/ebook_number/ebook_number-0.txt` | Book extraction |
| HTML | `https://www.gutenberg.org/files/ebook_number/ebook_number-h/ebook_number-h.htm` | Browser-based extraction |

### Common Failure Modes

| Symptom | Cause | Fix |
|---|---|---|
| `js()` returns empty string | Wrong DOM pattern or page not loaded | Add `wait_for_load()` + `wait(2)` before js() |
| `page_info()` shows `about:blank` | Race condition on heavy pages | Use `goto()` instead of `new_tab()`, add `wait(3)` |
| CDP daemon error | WebSocket stale | Restart: `from admin import restart_daemon; restart_daemon()` then wait 3s |
| `web_extract` returns empty | Firecrawl paywall / no credits | Use Pattern 1 (`http_get` + regex) |
| Section pattern returns empty | Wikipedia doesn't use section wrappers consistently | Switch to Pattern 1 or 2 |
| Extracted content is preface/TOC instead of chapter | Using wrong occurrence of chapter heading in Gutenberg text | Actual chapter text starts at later occurrence (higher char position). Verify with `content[idx:idx+100]` |
| `http_get` returns 404 on Project Gutenberg | Wrong URL pattern | Use `/files/ebook_number/ebook_number-0.txt` for plain text |