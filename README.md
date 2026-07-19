# 🧩 Awesome Hermes Skills - Core Five

<p align="center">
  <img src="https://img.shields.io/badge/Hermes-Agent-v2.0-6366f1?style=for-the-badge" alt="Hermes Agent v2.0" />
  <img src="https://img.shields.io/badge/Skills-5-8B5CF6?style=for-the-badge" alt="5 Skills" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

Five production-ready skills for Hermes Agent - no fluff, no extras. Each one earns its place.

---

## 🪽 Artifact Preview · `artifact-preview/`

> *Write code. See it live. Instantly. Never lose a version. 🔥*

**The "Claude Artifacts" experience - for any AI agent.**

Write a prompt → get a polished, interactive HTML artifact → Chrome opens automatically with live reload. Portrait, horizontal, or full-screen modes. Auto-detects the right layout from your HTML. Inline editor. Retina screenshots. Zero config.

| Feature | What it does |
|---------|-------------|
| ⚡ **Live Reload** | SSE pushes updates the instant you save - no refresh buttons |
| 🧠 **Auto-Detect** | Reads meta tags or content heuristics, picks portrait/horizontal/full automatically |
| 📐 **Content-Shaped** | Portrait (~430×844) for phone apps, horizontal (~1240×720) for dashboards, full for websites |
| ✏️ **Inline Editor** | Code / Split / Preview tabs with `Cmd+Shift+E` toggle |
| 📸 **Screenshots** | One-click Retina capture to macOS Preview |
| 💾 **Persistent History** | Every save archived - retrieve any previous version instantly |
| 🆕 **Save as New** | Fork current artifact without overwriting - new entry in history |

**One-line install:**
```bash
curl -fsSL https://raw.githubusercontent.com/ChuckSRQ/awesome-hermes-skills/main/artifact-preview/install.sh | bash
```

**Uninstall (also one-line):**
```bash
curl -fsSL https://raw.githubusercontent.com/ChuckSRQ/awesome-hermes-skills/main/artifact-preview/uninstall.sh | bash
```

---

## 🔬 Deep Research · `deep-research/`

> *9 lenses. One question. Analysis that single Google searches can't touch.*

**A structured multi-angle research engine.** Forces you to think about any question from 9 fundamentally different angles - each lens surfaces things the others miss.

| Lens | What it asks |
|------|-------------|
| 🔧 Technical | Mechanics, data, hard numbers - strip the narrative |
| 💰 Economic | Money flows, incentives, cost structures, who pays/profits |
| 📜 Historical | Patterns, precedent, what failed before |
| 🏢 Business | Competitive landscape, unit economics, who's winning/losing |
| ♟️ Strategic | Key moves, leverage points, game theory - 3–10 year view |
| 👤 Customer | Real buyer vs. user, JTBD, trust signals, purchase blockers |
| 📦 Product | Capabilities, limits, failure modes, MVPs |
| 🤨 Contrarian | Stress-test consensus - who benefits from the current narrative? |
| 🧱 First-Principles | Rebuild from ground truth - forget all assumptions |

**Output:** executive summary · deep-dive · key players · open questions

**Perfect for:** investment research, competitive analysis, architecture decisions, market sizing, due diligence, understanding emerging tech

**Invocation:** `do deep research on [your question]`

**Knowledge base:** `~/research-skill-graph/`

---

## 🧪 Agentic Benchmark Testing · `agentic-self-improvement/`

> *Closed-loop behavioral benchmarking + evolutionary self-improvement*

**Run behavioral benchmarks against the agent. Detect failures. Generate patches. Apply with auto-revert safety net.**

Implements the full GEPA (Genetic-Evolutionary Prompt Adjustment) optimization loop with DSPy integration. Turns real conversation failures into automated tests, then evolves skills end-to-end.

| Benchmark | What it tests |
|-----------|---------------|
| `mandatory_tool` | Must use tools for math/hashes/time/files |
| `act_dont_ask` | Act on obvious interpretation, don't ask unnecessary questions |
| `no_hallucination` | Check system state, don't answer from memory/profile |
| `verification` | Verify outputs before finalizing |
| `prerequisite` | Discover before acting |
| `path_accuracy` | Verify paths before using them |
| `context_grounding` | Check actual context, don't assume |
| `auth_state` | Verify credentials before using them |
| `remember_to_obsidian` | Write durable facts to Obsidian, not just memory |

**Usage:**
```bash
/self-improve                              # run all benchmarks, show patches
/self-improve --mode=apply                 # apply + auto-revert if regression
/self-improve --benchmarks=mandatory_tool  # specific benchmark
/self-improve --revert                     # revert last patch
```

---

## ⚡ GH Copilot · `gh-copilot/`

> *GitHub Copilot CLI plugin - 23 Hermes development skills.*

**A plugin for `gh copilot` CLI that wires 23 production skills directly into GitHub Copilot.**

Invoke any skill via `/skill` or the `gh copilot` interactive command.

| Category | Skills |
|----------|--------|
| **Code Workflow** | code-review · test-driven-development · systematic-debugging · plan · subagent-driven-development |
| **AI Agents** | claude-code · codex · opencode · subagent-delegation |
| **GitHub** | github-pr-workflow · github-code-review · github-repo-management · github-issues · codebase-inspection |
| **Debugging** | triage-issue · invisible-elements-debugging |
| **Diagrams** | architecture-diagram · excalidraw |
| **MLOps** | vllm · llama-cpp · gguf |
| **MCP** | mcporter · native-mcp |

### GH PR Workflow (key rules)

| Rule | Detail |
|------|--------|
| **Branch → PR → Squash/Merge** | Feature branches use `feat/`, `fix/`, `refactor/`, `docs/`, `ci/` naming |
| **Carlos merges** | Agent never merges - PR submitted for Carlos's review and merge |
| **Conventional Commits** | `type(scope): short description` - feat, fix, refactor, docs, test, ci, chore, perf |
| **CI auto-fix loop** | Detect failure → read logs → patch → push → re-check → repeat (max 3 attempts, then ask) |

```bash
gh copilot \
-- -i "use github-pr-workflow to open a PR for this fix" --allow-all
gh copilot \
-- -i "use code-review to review the current branch" --allow-all
```

---

## 🐦 Hermes Tweet · `hermes-tweet/`

> *Native X/Twitter automation for Hermes Agent.*

**A Hermes Agent plugin for X search, account reads, posting, replies, likes, retweets, follows, DMs, monitors, webhooks, draws, extraction jobs, media, and trends.**

Hermes Tweet keeps exploration, read, and action surfaces separate so agents can discover routes safely before using authenticated reads or explicit operator-approved actions.

| Tool | What it does |
|------|-------------|
| `tweet_explore` | Searches the bundled endpoint catalog without credentials or network calls |
| `tweet_read` | Calls catalog-listed read-only endpoints with `XQUIK_API_KEY` |
| `tweet_action` | Calls write-like or private endpoints only when `HERMES_TWEET_ENABLE_ACTIONS=true` |

**Install:**
```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

**Package:** [`hermes-tweet` on PyPI](https://pypi.org/project/hermes-tweet/) · **Source:** [`Xquik-dev/hermes-tweet`](https://github.com/Xquik-dev/hermes-tweet)

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

---

## 📁 Repo Structure

```
awesome-hermes-skills/
├── artifact-preview/           # Live HTML preview server + Chrome launcher
├── deep-research/              # 9-lens research engine
├── agentic-self-improvement/   # Behavioral benchmarking + GEPA optimization
├── gh-copilot/                 # GitHub Copilot CLI plugin (23 skills)
├── hermes-tweet/               # Native X/Twitter plugin for Hermes Agent
├── README.md                   # This file
└── LICENSE                     # MIT
```

---

## ⚙️ Setup

```bash
# Clone the catalogue
git clone https://github.com/ChuckSRQ/awesome-hermes-skills.git

# Install ordinary skills
mkdir -p ~/.hermes/skills
cp -R awesome-hermes-skills/artifact-preview ~/.hermes/skills/
cp -R awesome-hermes-skills/deep-research ~/.hermes/skills/
cp -R awesome-hermes-skills/agentic-self-improvement ~/.hermes/skills/
cp -R awesome-hermes-skills/gh-copilot ~/.hermes/skills/

# Install the Hermes Tweet plugin and its packaged skill
hermes plugins install Xquik-dev/hermes-tweet --enable
```

---

## 📜 License

MIT - use freely, modify freely, credit this repo if you're feeling generous.

<p align="center">
  <sub>Maintained with ❤️ for the Hermes Agent community</sub><br/>
  <a href="https://github.com/ChuckSRQ/awesome-hermes-skills">GitHub</a> ·
  <a href="https://github.com/NousResearch/hermes-agent">Hermes Agent</a>
</p>
