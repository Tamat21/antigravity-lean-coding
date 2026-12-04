[Русский](./README.md) | **English**

# antigravity-lean-coding

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Skill%20%26%20Plugin-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-lean-coding)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-lean-coding/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-lean-coding/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-lean-coding?style=flat-square)](https://github.com/Tamat21/antigravity-lean-coding/releases/latest)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue?style=flat-square)](./plugin.json)
[![Token Savings](https://img.shields.io/badge/A%2FB%20Benchmark--18.6%25%20cost%20%7C%20--20.5%25%20time-1A7F37?style=flat-square)](#real-world-token--time-savings)

**`antigravity-lean-coding` is a token-saving skill and plugin for Google Antigravity.** It enforces a compact five-part engineering workflow for code implementation, bug fixes, and refactors so the agent stops reading full files twice, writing speculative abstractions, reformatting unrelated lines, and re-running already green test suites.

## Real-World Token & Time Savings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="antigravity-lean-coding A/B token and time savings chart for Google Antigravity" src="./assets/savings-dark.svg" width="100%">
</picture>

Controlled A/B benchmark on `gemini-4-neon-xhigh` implementing 4 Python backend features (search, attachment download, tags, transactional CSV import) verified against 48 hidden tests (27 functional + 21 security tests covering SQLi, path traversal, IDOR, and CSV validation). Both runs used identical tools with an Antigravity restart between runs; clean isolation was verified via the `+393`-token starting prefix delta (`29,933` -> `30,326`).

| Metric | Without Discipline | With Discipline | Difference |
| :--- | :--- | :--- | :--- |
| Model turns | `7` | `8` | `+1 turn` |
| Fresh input (`in`) | `103,214` | `90,790` | `−12.0%` |
| Cache reads (`cr`) | `369,923` | `406,744` | `+10.0%` |
| Output & reasoning (`out`) | `54,718` | `42,115` | `−23.0%` |
| Total cost (API-equiv.) | `395,300 units ($1.19)` | `321,702 units ($0.97)` | `−18.6%` |
| Wall-clock duration | `7m 38s (458s)` | `6m 04s (364s)` | `−20.5% (−1m 34s)` |
| Code & test volume written | `+238 / +424 lines (+7,781 tok)` | `+206 / +222 lines (+5,233 tok)` | `−32.7%` |
| Hidden functional tests | `27/27` | `27/27` | parity |
| Hidden security tests | `21/21` | `21/21` | parity |

Output token volume and unnecessary edits drop most dramatically; actual percentages vary by task complexity and codebase size.

## Five Principles

1. **Scope & Precedence**: applies only to code implementation, bug fixes, and refactors; never overrides explicit user instructions, UI/accessibility verification, copy rules, or specialized audit workflows.
2. **Fewer Turns & No Re-Reads**: locate symbols first, read exact line ranges once, batch `>=2` independent operations, consolidate edits per file, and write new files in one pass.
3. **Reuse First & Minimal Complete Diff**: first check whether extra scope needs to exist, then prefer codebase helpers > stdlib or native platform features > installed dependencies > new code; grep all callers before fixing a bug so the root cause is fixed once, mark deliberate ceilings with `shortcut: <limit>, <when to upgrade>`, and cover every required caller and edge case.
4. **Verify Once & Stop**: leave 1 concise test or `assert` check for new non-trivial logic (none for trivial edits), run the narrowest real test/typecheck once with quiet output, end code replies with 1–2 lines noting anything skipped/unchecked and remaining risk, and stop.
5. **Never Cut Security Guards**: preserve trust-boundary validation, auth/ownership checks, parameterized queries/escaping, path-traversal guards, bounds checks, and data-loss error handling.

## Installation

### Option 1: Global Plugin (Recommended)

Loads both the always-on `rules/AGENTS.md` rule and the `lean-coding-discipline` skill across all workspaces.

**Windows (PowerShell):**

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-lean-coding.git (Join-Path $pluginsDir "lean-coding-discipline")
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-lean-coding.git ~/.gemini/config/plugins/lean-coding-discipline
```

### Option 2: Workspace Plugin (Per Project)

```bash
mkdir -p .agents/plugins
git clone https://github.com/Tamat21/antigravity-lean-coding.git .agents/plugins/lean-coding-discipline
```

### Option 3: Skill Only (On-Demand)

Copy `skills/lean-coding-discipline` to `~/.gemini/config/skills/lean-coding-discipline` (global) or `.agents/skills/lean-coding-discipline` (workspace) if you want on-demand skill activation without an always-on rule.

## Google Antigravity Token-Saving Suite

| Repository | Focus | Verified Impact |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL + lazy MCP gateway | `−24.9%` turns, `−12.6%` quota, `~2.7–4.1h` saved / 10 days |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Minimal complete diffs + zero re-reads | `−18.6%` cost, `−20.5%` time, `−32.7%` code/test volume |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Silent `PreToolUse` `read_file` cap + context rules | `−5–8%` quota & `~1–1.5h` auto (`−10–15%` with `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST search & batch codemods (no MCP) | `−35–60` turns, `~8–15M` cache & `~16–30m` / 7 days |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand diff review, repo audit (bugs outside diff) & `shortcut:` ledger | `100%` bugs outside diff (vs `78%`), `~5–15m/wk`, zero always-on rule cost |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Prompt Cache shield (Plan Mode, images `>=150K`, TTL) | `−5.4–7.6%` quota auto (up to `−10.1%` w/ TTL notices) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand session profiler, MCP diet & before/after CLI | Read-only 2s audit, `0` always-on rules, `0` hooks |

For the strongest combined savings, install the full suite: `antigravity-codemode` collapses multi-step loops, `antigravity-lean-coding` cuts redundant reads and rework, `antigravity-read-guard-lite` stops large files from bloating context, `antigravity-ast-grep` replaces full-directory reads and manual cross-file diffs with a local Tree-sitter CLI, and `antigravity-lean-review` runs on-demand quality reviews and repo audits.

## FAQ

**Does smaller diff mean skipping edge cases or tests?**
No. The rule explicitly states that smallest diff never means smallest behavior, and hidden functional and security test parity (`48/48`) held in the A/B benchmark while writing `32.7%` fewer tokens of code and tests.

**Does it require external runtimes or dependencies?**
No. It is pure Markdown rules and a skill (`plugin.json`, `rules/AGENTS.md`, `skills/lean-coding-discipline/`).

**Can it interfere with frontend UI or copywriting rules?**
No. Scope & Precedence explicitly yields to UI/accessibility visual checks, copy guidelines, and specialized investigation workflows.

## Attribution & License

`v1.1.0` refinements (scope-existence gate, non-trivial logic test rule, `shortcut:` markers, and concise risk footer) draw inspiration from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) v5 (MIT).

[MIT](./LICENSE)
