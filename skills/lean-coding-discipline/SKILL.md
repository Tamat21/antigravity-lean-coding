---
name: lean-coding-discipline
description: Enforces token-efficient coding discipline for code implementation, bug-fix, and refactor tasks. Use when modifying code to minimize turns, avoid redundant file reads, reuse existing helpers, write minimal complete diffs, preserve security guards, and run single-pass verification.
---

# Lean Coding Discipline

Apply this workflow to code implementation, bug-fix, and refactor tasks so edits stay small, complete, and verified in minimal turns.

## Scope & Precedence

- Applies only to code implementation, bug fixes, and refactors.
- Never overrides explicit user instructions, mandatory UI/accessibility/visual verification steps, copy or localization guidelines, or specialized investigation/security workflows.
- Always keep readable code, typed signatures where the language uses them, and appropriate tests.

## Five-Step Workflow

### 1. Locate & Read Once

- Search before reading (`rg`, glob, or search tools) to identify exact symbol definitions and call sites.
- Read only the needed line ranges once; never re-read a file or line range already in context unless the file changed.
- Batch `>=2` independent searches, file reads, or edits into a single turn (using parallel tool calls, batch tools, or code-mode tools when available).

### 2. Reuse First

Follow strict dependency precedence:

0. Does it need to exist? Skip unrequested features, options, and speculative flexibility (keep vague requests to the smallest working core).
1. Existing codebase helper, base class, or utility
2. Language standard library or native platform feature (unless the codebase already has a house wrapper)
3. Already-installed project dependency
4. New custom code

Do not introduce speculative wrappers, configuration flags, unused abstractions, or new dependencies unless required. Mark any deliberate shortcut that has a known ceiling with `shortcut: <limit>, <when to upgrade>`.

### 3. Write a Minimal Complete Diff

- Consolidate edits to the same file into one pass, and write each new file once.
- Never overwrite an existing `>80`-line file wholesale via `write_file(Overwrite=true)` — patch with targeted edit or codemod tools instead (except generated/binary assets).
- Never reformat or clean up untouched code outside your task scope.
- For bug fixes, grep every caller of the function you touch first, then fix the root cause once in shared code rather than patching a single call site.
- Preserve exact specification, interface, and codebase symbol names.
- Cover every required caller, variant, and edge case: smallest diff never means smallest behavior.

### 4. Preserve Security Guards

Never remove or weaken existing safety boundaries while simplifying or refactoring code:

- Trust-boundary input validation
- Authentication, authorization, and ownership checks
- Parameterized queries and output escaping
- Path-traversal and symlink guards
- Bounds, integer-overflow, and rate/size checks
- Data-loss error handling

Reuse existing guard helpers in the repository; when uncertain whether a guard is still needed, keep it.

### 5. Verify Once & Stop

- New non-trivial logic (a branch, loop, parser, money, security, or a new script/app) leaves 1 concise test or `assert`-based self-check; trivial edits need none.
- Run the narrowest relevant check or test against real codebase fixtures and types (avoid simplified stand-ins that hide integration bugs).
- Run the wider test suite once after the targeted check if cross-module impact is possible.
- Keep noisy single-command output quiet (`-q`, `| tail -n 30`, or filtering to failures) without hiding the failing assertion or line.
- Mentally verify every user requirement against your final diff, end code replies with 1–2 lines noting anything skipped/unchecked and any remaining risk, then stop. Do not re-run already green tests, add unsolicited refactors, or perform extra exploration.

For concrete anti-patterns, quiet test commands, and a pre-reply checklist, see [references/checklist-and-examples.md](./references/checklist-and-examples.md).
