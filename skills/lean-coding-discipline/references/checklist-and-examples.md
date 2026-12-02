# Lean Coding Discipline: Checklist & Examples

## Avoid vs. Prefer

| Principle | Avoid | Prefer |
| :--- | :--- | :--- |
| **Locate & Read** | Opening 5 full files sequentially to guess where a function lives, then re-reading the same lines before editing | One search for the symbol + callers, followed by parallel ranged reads of the exact blocks needed |
| **Batching & Edits** | Making 4 separate single-file edits across 4 turns, or touching a file twice for two hunks | Combining hunks per file into one pass and dispatching independent file edits in a single turn |
| **Reuse & Scope** | Rewriting a helper that already exists in `utils/`, adding unrequested config flags, patching a bug in one caller, or reformatting untouched functions | Checking if extra scope is needed, reusing codebase/stdlib/native features, grepping all callers to fix the root cause once, and marking deliberate shortcuts with `shortcut: <limit>, <when to upgrade>` |
| **Security Guards** | Dropping `isAdmin` / path-normalization checks or switching parameterized SQL to string interpolation during a refactor | Keeping every trust-boundary check intact and delegating to existing repository validation helpers |
| **Verification** | Streaming 1,000 lines of passing test output, writing tests for trivial edits, or skipping tests on new non-trivial logic | Leaving 1 concise test/`assert` for non-trivial logic, running the targeted test with quiet flags once, and ending with 1–2 lines on what was skipped/unchecked and any remaining risk |

## Quiet Test Command Patterns

Use quiet flags or tailing so failures stay visible without flooding context:

- **Python (`pytest`)**: `pytest -q tests/test_target.py` or `pytest -q --tb=short`
- **Node / Vitest / Jest**: `npx vitest run path/to/file.test.ts --reporter=dot` or `npm test -- --silent <pattern>`
- **Go**: `go test ./internal/pkg/...`
- **Rust (`cargo`)**: `cargo test target_name -q`
- **Fallback tailing**: `<command> 2>&1 | tail -n 30` (ensure failure lines remain in the tail, or filter with `rg` / `Select-String`)

## Pre-Reply Checklist

Before writing the final answer:

1. Did every modified caller, variant, and edge case get updated (completeness over arbitrary tiny diffs)?
2. Are exact interface, type, and config names preserved?
3. Did untouched lines and unrelated comments remain unmodified?
4. Are all trust-boundary, auth, escaping, path-traversal, and bounds checks intact?
5. Did new non-trivial logic get 1 concise test or `assert` check, and did the narrowest real test/typecheck pass **after** the last edit?
6. Did you mark any deliberate ceiling with `shortcut: <limit>, <when to upgrade>` and end the reply with 1–2 lines stating anything skipped/unchecked plus remaining risk?
7. Are you reporting only directly observed file paths, symbols, and command results?
