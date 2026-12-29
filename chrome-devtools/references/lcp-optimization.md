# LCP Optimization Reference

## What is LCP?

Largest Contentful Paint measures how quickly a page's main content becomes visible.

- **Good**: ≤ 2.5s | **Needs improvement**: 2.5–4.0s | **Poor**: > 4.0s

## LCP Subparts

Every LCP breaks into four sequential subparts with no gaps/overlaps:

| Subpart | Ideal % | What it measures |
|---|---|---|
| **TTFB** | ~40% | Navigation start → first byte of HTML |
| **Resource load delay** | <10% | TTFB → browser starts loading LCP resource |
| **Resource load duration** | ~40% | Time to download LCP resource |
| **Element render delay** | <10% | Resource downloaded → element rendered |

**Key insight**: The "delay" subparts should be near zero. If either delay is large, that's the bottleneck.

## Elements Considered for LCP

- `<img>`, `<image>` inside `<svg>`, `<video>` poster/first frame
- Background images via CSS `url()`
- Block-level elements containing text nodes
- **Excluded**: opacity 0, full-viewport covers, placeholder/low-entropy images

## Debugging Workflow

### Step 1: Record a Performance Trace

1. `navigate_page` to target URL.
2. `performance_start_trace` with `reload: true` and `autoStop: true`.
3. Note insight set IDs from output.

### Step 2: Analyze LCP Insights

Use `performance_analyze_insight` with these insight names:
- **LCPBreakdown** — Four subparts with timing
- **DocumentLatency** — Server response time (TTFB)
- **RenderBlocking** — Resources blocking render
- **LCPDiscovery** — Whether LCP resource was discoverable early

### Step 3: Identify the LCP Element

Use `evaluate_script` with "Identify LCP Element" snippet below. The `url` field shows the resource (empty = text-based LCP).

### Step 4: Check Network Waterfall

- `list_network_requests` filtered by `resourceTypes: ["Image", "Font"]`.
- `get_network_request` for full details.
- Compare start time and duration against HTML document.

### Step 5: Inspect HTML for Common Issues

Use `evaluate_script` with "Audit Common Issues" snippet below.

## Optimization Strategies (prioritized)

### 1. Eliminate Resource Load Delay (<10%)

- Use standard `<img src>` — **never** lazy-load the LCP image.
- Add `<link rel="preload" fetchpriority="high">`.
- Add `fetchpriority="high"` to the LCP `<img>`.

### 2. Eliminate Element Render Delay (<10%)

- Inline critical CSS, defer non-critical CSS/JS.
- Break up long tasks blocking the main thread.
- Use SSR so element exists in initial HTML.

### 3. Reduce Resource Load Duration (~40%)

- Modern formats (WebP, AVIF), responsive images (`srcset`).
- Serve from CDN. Set `Cache-Control` headers.
- `font-display: swap` for web font LCP.

### 4. Reduce TTFB (~40%)

- Minimize redirects, optimize server response.
- Cache HTML at edge (CDN).
- Ensure bfcache eligibility.

## Verification

Re-run trace with `performance_start_trace(reload: true)` and compare subpart breakdown. Use `emulate` with `networkConditions: "Fast 3G"` and `cpuThrottlingRate: 4` to test under constraints.

## JavaScript Snippets (use with `evaluate_script`)

### Identify LCP Element

```js
async () => {
  return await new Promise(resolve => {
    new PerformanceObserver(list => {
      const entries = list.getEntries();
      const last = entries[entries.length - 1];
      resolve({
        element: last.element?.tagName, id: last.element?.id,
        className: last.element?.className, url: last.url,
        startTime: last.startTime, renderTime: last.renderTime,
        loadTime: last.loadTime, size: last.size,
      });
    }).observe({ type: 'largest-contentful-paint', buffered: true });
  });
};
```

### Audit Common Issues

```js
() => {
  const issues = [];
  document.querySelectorAll('img[loading="lazy"]').forEach(img => {
    const rect = img.getBoundingClientRect();
    if (rect.top < window.innerHeight) {
      issues.push({ issue: 'lazy-loaded image in viewport', element: img.outerHTML.substring(0, 200),
        fix: 'Remove loading="lazy" — it is in the initial viewport and may be the LCP element' });
    }
  });
  document.querySelectorAll('img:not([fetchpriority])').forEach(img => {
    const rect = img.getBoundingClientRect();
    if (rect.top < window.innerHeight && rect.width * rect.height > 50000) {
      issues.push({ issue: 'large viewport image without fetchpriority', element: img.outerHTML.substring(0, 200),
        fix: 'Add fetchpriority="high" — large and visible in initial viewport' });
    }
  });
  document.querySelectorAll('head script:not([async]):not([defer]):not([type="module"])').forEach(script => {
    if (script.src) {
      issues.push({ issue: 'render-blocking script in head', element: script.outerHTML.substring(0, 200),
        fix: 'Add async or defer, or move to end of body' });
    }
  });
  return { issueCount: issues.length, issues };
};
```
