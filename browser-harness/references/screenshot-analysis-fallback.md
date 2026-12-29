# Screenshot Analysis Fallback

## When to Use

The vision/analyze tools (browser_vision, vision_analyze) fail or return "I can't see the image." This happens in some environments.

## Fallback Method

### Step 1 — Get the page's accessibility snapshot

```typescript
browser_snapshot({ full: true })
```

Returns a text tree with all elements, their content, and structural relationships. Can reveal:
- Image file names (e.g. `img "1.png"`)
- Heading hierarchy
- Section ordering
- Link targets
- Form field names

### Step 2 — Compare with local source

Read the local page source (`page.tsx`, components) to understand:
- What images are used locally vs. what's on the live site
- Color values defined in tailwind/config/css
- Structural differences in layout

### Step 3 — Infer visual design from structure

From the snapshot alone you can reverse-engineer:
- Color schemes from inline styles or CSS class names
- Section order changes
- Presence/absence of image grids
- Broken links (different hrefs between snapshot and local)
- Form field differences

## Key Insight

An accessibility snapshot of a real site is often enough to reconstruct the visual design for a redesign — image names, color patterns in CSS, heading order, and layout flow all appear in the text tree. You don't always need pixel-perfect vision analysis.

## Pitfall

The snapshot won't tell you: exact hex colors not in CSS classes, font families, shadow intensity, border radii, or gradient stops. For those you'd still need vision analysis working. The fallback gets you ~80% of the information needed for a redesign when the vision tool is unavailable.

---

## Fallback: Local Image File Analysis with PIL

### The Problem

`vision_analyze` cannot access local files via path — it needs a URL. When given a file path like `/path/to/image.png`, it returns "I don't see an image attached to your message." This also happens with `browser_navigate("file:///path")` — it opens the file URL but returns an empty page.

### The Solution: PIL + NumPy

Use `execute_code` for pixel-level analysis. This works reliably and gives you more precise information than vision analysis in many cases.

**Basic image inspection:**
```python
from PIL import Image
import numpy as np

path = "/full/path/to/image.png"
img = Image.open(path)
arr = np.array(img)
h, w = arr.shape[:2]

print(f"Format: {img.format}")
print(f"Mode: {img.mode}")        # RGB, RGBA, L (grayscale), etc.
print(f"Size: {img.size}")       # (width, height)
print(f"Shape: {arr.shape}")     # (height, width, channels)
```

**Color distribution:**
```python
r, g, b = arr[:,:,0], arr[:,:,1], arr[:,:,2]

# Count pixels in color ranges
black = ((r < 20) & (g < 20) & (b < 20)).sum()
print(f"Near-black: {black:,} ({100*black/(h*w):.1f}%)")

# Brand color matching — e.g. AgentZeroth #FF5800 = R:255, G:88, B:0
brand = ((r >= 250) & (r <= 255) & (g >= 80) & (g <= 100) & (b <= 5)).sum()
print(f"Brand orange: {brand:,}")

# Orange-ish pixels (warm orange with high red, medium green, low blue)
orange = ((r > 200) & (g > 50) & (g < 200) & (b < 50)).sum()
```

**Layout / content bounds (auto-crop detection):**
```python
# Find where the actual content is (non-near-black pixels)
mask = (arr.max(axis=2) > 10)
rows = np.any(mask, axis=1)
cols = np.any(mask, axis=0)
row_min, row_max = np.where(rows)[0][[0, -1]]
col_min, col_max = np.where(cols)[0][[0, -1]]
print(f"Content bounds: rows {row_min}–{row_max}, cols {col_min}–{col_max}")
print(f"Content size: {col_max - col_min + 1} x {row_max - row_min + 1}")

# Crop to content
cropped = img.crop((col_min, row_min, col_max + 1, row_max + 1))
cropped.save("/tmp/logo_crop.png")
```

**Section detection (finding gaps — logo with multiple parts):**
```python
# Scan every N columns to find bright pixel density
for col in range(0, w, 50):
    col_data = arr[:, col, :]
    bright = col_data.max(axis=1) > 50
    count = bright.sum()
    bar = '█' * (count // 20)
    print(f"col {col:4d}: {count:3d} {bar}")
```

**Unique color sampling:**
```python
# Sample every Nth pixel to find distinct colors
step = 10
sampled = arr.reshape(-1, 3)[::step]
unique = np.unique(sampled, axis=0)
print(f"Unique colors (sampled): {len(unique)}")

# Find the most common bright colors
from collections import Counter
color_counts = Counter(map(tuple, sampled.tolist()))
print("Top 20 most common colors:")
for color, count in color_counts.most_common(20):
    print(f"  RGB{color}: {count*step:,} pixels")
```

**Row/column scan to understand structure:**
```python
# Find which rows have bright pixels — reveals text baseline alignment
for row in range(0, h, 50):
    row_data = arr[row, :, :]
    bright = row_data.max(axis=1) > 50
    count = bright.sum()
    if count > 0:
        bright_cols = np.where(bright)[0]
        print(f"row {row:4d}: {count:3d} bright pixels, cols {bright_cols[0]}-{bright_cols[-1]}")
```

### When to Use This vs Vision Analysis

| Scenario | Best approach |
|---|---|
| Describe what an image looks like (layout, feel) | `vision_analyze` with public URL |
| Technical details (dimensions, colors, structure) | PIL/numpy via `execute_code` |
| Logo analysis (color accuracy, content bounds) | PIL/numpy — more precise than vision |
| Image comparison (before/after) | PIL/numpy (exact pixel diff) |
| Real webpage screenshot | `vision_analyze` via browser screenshot |

### Pitfall: `file://` URLs Don't Work for Vision

Do NOT try `browser_navigate("file:///path")` as a way to get vision analysis working on local images. The browser opens the file but the vision tool still can't access it. Use PIL directly.

### Save crop for later reference

When you find content bounds, always save the cropped version:
```python
cropped.save("/tmp/logo_crop.png")
```
This gives you a clean asset to use directly if the analysis shows the source needs cropping rather than using the full image.
