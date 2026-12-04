# Changelog

## [1.2.0] - 2026-12-04

### Added
- Pre-generation patch-first rule (`rules/AGENTS.md` and `SKILL.md`): prohibits wholesale `write_file(Overwrite=true)` rewrites on existing `>80`-line files in favor of targeted patches (`edit_file`, `apply_edits`, `ast-grep`), cutting expensive `output_tokens` before generation without `PreToolUse` retry penalties (`~1.0–1.2%` quota saved in 14-day session simulation).

## [1.1.0] - 2026-12-02

### Added
- Step 0 scope gate ("does it need to exist?") and native platform features in the reuse hierarchy (adapted from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) v5, MIT).
- Root-cause bug-fix discipline: grep all callers before editing and fix shared code once.
- Explicit test rule: 1 concise test or `assert` self-check for new non-trivial logic (branches, loops, parsers, money, security, new scripts); none for trivial edits.
- Deliberate shortcut convention (`shortcut: <limit>, <when to upgrade>`) and mandatory 1–2 line reply footer reporting anything skipped/unchecked and remaining risk.

## [1.0.0] - 2026-12-02

### Added
- Antigravity `lean-coding-discipline` plugin (`plugin.json`), compact always-on rule (`rules/AGENTS.md`), skill (`SKILL.md`), and progressive-disclosure checklist (`references/checklist-and-examples.md`).
- Five-part coding discipline: strict scope/precedence, fewer turns with zero redundant re-reads, reuse-first minimal complete diffs, single-pass verification, and intact security guards.
- Dual-theme dark/light SVG savings charts (`assets/savings-dark.svg`, `assets/savings-light.svg`) with controlled A/B benchmark metrics (`−18.6%` cost, `−20.5%` time, `−32.7%` code/test volume at 100% test parity).
- Bilingual documentation (`README.md`, `README.en.md`).
