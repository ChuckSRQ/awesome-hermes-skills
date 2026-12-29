# Memory Leak Diagnosis Reference

## Core Principles

- **Prefer `memlab`**: Do NOT read raw `.heapsnapshot` files directly — they are too large. Always use `memlab` to process snapshots.
- **Isolate the leak**: Determine if browser (client-side) or Node.js (server-side).
- **Common culprits**: Detached DOM nodes, unhandled closures, global variables, unremoved event listeners, unbounded caches.

## Workflow

### 1. Capturing Snapshots

1. Use `chrome-devtools-mcp` tools (`click`, `navigate_page`, `fill`) to interact with the page.
2. Repeat suspect actions 10× to amplify the leak.
3. Use `take_memory_snapshot` at three states:
   - **Baseline**: Before suspect action.
   - **Target**: After suspect action.
   - **Final**: After reverting to original state.

### 2. Using Memlab (Recommended)

```bash
npx memlab find-leaks --baseline <baseline.heapsnapshot> --target <target.heapsnapshot> --final <final.heapsnapshot>
```

Parse a single snapshot:
```bash
npx memlab analyze snapshot --snapshot <snapshot.heapsnapshot>
```

### 3. Common Leak Patterns

When analyzing retainer traces from `memlab`, look for:

| Pattern | Cause | Fix |
|---|---|---|
| **Uncleared event listeners** | Listeners on global/long-lived objects | `removeEventListener` on unmount |
| **Detached DOM nodes** | JS references to removed DOM nodes | Null references when node removed *(ask user first — may be intentional cache)* |
| **Unintentional globals** | Undeclared vars or explicit `window.x` | Use strict mode, proper declarations |
| **Closures** | Outer scope references kept alive | Nullify large objects when done |
| **Unbounded caches/arrays** | Growing data structures | LRU caches, `WeakMap`/`WeakSet` |

### 4. Fallback: Comparing Snapshots Manually

If `memlab` is unavailable, use the `compare_snapshots.js` script:

```bash
node compare_snapshots.js <baseline.heapsnapshot> <target.heapsnapshot>
```

This outputs the top 10 growing objects by size and highlights the 3 most common leak types (detached DOM, closures, contexts).

## compare_snapshots.js

```js
import * as fs from 'node:fs';

function parseSnapshot(filePath) {
  const data = JSON.parse(fs.readFileSync(filePath, 'utf8'));
  const strings = data.strings;
  const nodes = data.nodes;
  const nodeFields = data.snapshot.meta.node_fields;
  const nodeFieldCount = nodeFields.length;
  const typeOffset = nodeFields.indexOf('type');
  const nameOffset = nodeFields.indexOf('name');
  const sizeOffset = nodeFields.indexOf('self_size');
  const nodeTypes = data.snapshot.meta.node_types[typeOffset];
  const counts = {};
  const sizes = {};
  for (let i = 0; i < nodes.length; i += nodeFieldCount) {
    const typeName = nodeTypes[nodes[i + typeOffset]];
    const nameIdx = nodes[i + nameOffset];
    const name = typeof nameIdx === 'number' ? strings[nameIdx] : nameIdx;
    const size = nodes[i + sizeOffset];
    if (typeName === 'string' || typeName === 'number' || typeName === 'array') continue;
    const key = `${typeName}::${name}`;
    counts[key] = (counts[key] || 0) + 1;
    sizes[key] = (sizes[key] || 0) + size;
  }
  return { counts, sizes };
}

const [, , file1, file2] = process.argv;
const snap1 = parseSnapshot(file1);
const snap2 = parseSnapshot(file2);
const diffs = [];
for (const key in snap2.counts) {
  const count1 = snap1.counts[key] || 0;
  const count2 = snap2.counts[key];
  const size1 = snap1.sizes[key] || 0;
  const size2 = snap2.sizes[key];
  if (count2 > count1) diffs.push({ key, countDiff: count2 - count1, sizeDiff: size2 - size1 });
}
diffs.sort((a, b) => b.sizeDiff - a.sizeDiff);
console.log('\n--- Top 10 growing objects by size ---');
diffs.slice(0, 10).forEach(d => console.log(`${d.key}: +${d.countDiff} objects, +${d.sizeDiff} bytes`));
const commonLeaks = diffs.filter(d =>
  /detached|html|eventlistener|context|closure/i.test(d.key));
commonLeaks.sort((a, b) => b.countDiff - a.countDiff);
console.log('\n--- Top 3 most common leak types ---');
commonLeaks.slice(0, 3).forEach(d => console.log(`${d.key}: +${d.countDiff} objects, +${d.sizeDiff} bytes`));
```
