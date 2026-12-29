# Accessibility Auditing Reference

## Core Concepts

- **Accessibility Tree vs DOM**: `take_snapshot` returns the accessibility tree — what assistive technologies "see". This is the most reliable source for semantic structure.
- **web.dev docs**: Append `.md.txt` to web.dev URLs for clean markdown (e.g., `https://web.dev/articles/accessible-tap-targets.md.txt`).

## Workflow Patterns

### 1. Automated Audit (Lighthouse)

1. Run `lighthouse_audit` with `mode: "navigation"`, `outputDirPath: "/tmp/lh-report"`.
2. Check `scores` (0–1 scale) and `audits.failed` count.
3. Extract failures efficiently with `jq` or Node.js one-liner — do NOT read the full JSON report.

### 2. Browser Issues & Audits

- `list_console_messages` with `types: ["issue"]` and `includePreservedMessages: true`.
- Reveals missing labels, invalid ARIA, and other critical errors.

### 3. Semantics & Structure

1. `take_snapshot` to capture the accessibility tree.
2. Check heading levels are logical (no skipped levels).
3. Compare DOM order (accessibility tree) vs visual layout (`take_screenshot`).

### 4. Labels, Forms & Text Alternatives

- Buttons/inputs should have accessible names (not just `""` for icon-only buttons).
- Find orphaned form inputs with the snippet below.
- Check images for `alt` text.

### 5. Focus & Keyboard Navigation

1. `press_key "Tab"` / `press_key "Shift+Tab"` to move focus.
2. `take_snapshot` to verify focus moved correctly.
3. Modals should trap focus within until closed.

### 6. Tap Targets

- Minimum 48×48px with sufficient spacing (web.dev guideline).
- Use `evaluate_script` with "Measure Tap Target Size" snippet below.

### 7. Color Contrast

- Check `list_console_messages` for "Low Contrast" issues.
- Use `evaluate_script` with "Check Color Contrast" snippet for manual checks.

### 8. Global Page Checks

- Verify `<html lang>`, `<title>`, viewport meta, `prefers-reduced-motion`.

## JavaScript Snippets (use with `evaluate_script`)

### Find Orphaned Form Inputs

```js
() =>
  Array.from(document.querySelectorAll('input, select, textarea'))
    .filter(i => {
      const hasId = i.id && document.querySelector(`label[for="${i.id}"]`);
      const hasAria = i.getAttribute('aria-label') || i.getAttribute('aria-labelledby');
      return !hasId && !hasAria && !i.closest('label');
    })
    .map(i => ({ tag: i.tagName, id: i.id, name: i.name, placeholder: i.placeholder }));
```

### Measure Tap Target Size (pass element uid as arg)

```js
el => {
  const rect = el.getBoundingClientRect();
  return { width: rect.width, height: rect.height };
};
```

### Check Color Contrast (pass element uid as arg)

```js
el => {
  function getRGB(colorStr) {
    const match = colorStr.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)/);
    return match ? [parseInt(match[1]), parseInt(match[2]), parseInt(match[3])] : [255, 255, 255];
  }
  function luminance(r, g, b) {
    const a = [r, g, b].map(function (v) {
      v /= 255;
      return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4);
    });
    return a[0] * 0.2126 + a[1] * 0.7152 + a[2] * 0.0722;
  }
  const style = window.getComputedStyle(el);
  const fg = getRGB(style.color);
  let bg = getRGB(style.backgroundColor);
  const l1 = luminance(fg[0], fg[1], fg[2]);
  const l2 = luminance(bg[0], bg[1], bg[2]);
  const ratio = (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
  return { color: style.color, bg: style.backgroundColor, contrastRatio: ratio.toFixed(2) };
};
```

### Global Page Checks

```js
() => ({
  lang: document.documentElement.lang || 'MISSING - Screen readers need this',
  title: document.title || 'MISSING - Required for context',
  viewport: document.querySelector('meta[name="viewport"]')?.content || 'MISSING',
  reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'Enabled' : 'Disabled',
});
```
