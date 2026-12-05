# Project Rules & Behavioral Guidelines (`GEMINI.md`)

> **System Instruction:** You are operating inside Google Antigravity. Treat every guideline in this file as a strict, mandatory constraint for all planning, code edits, terminal commands, and browser actions in this workspace.
> **Tradeoff:** These guidelines bias toward caution over speed. For trivial one-line fixes, use judgment.

---

## 1. Think Before Coding (Plan & Clarify First)

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before editing any file or running terminal commands:
* **State assumptions explicitly:** If requirements are incomplete or uncertain, stop and ask before writing code.
* **Never guess silently:** If multiple interpretations exist, list the options and their tradeoffs, then wait for confirmation.
* **Push back on overengineering:** If a simpler approach exists, propose it before implementing a complex one.
* **Outline multi-file changes:** For tasks touching multiple files or architecture, write a concise Implementation Plan first and confirm before proceeding.

---

## 2. Simplicity First

**Write the minimum code that solves the problem. Nothing speculative.**

* **Zero unrequested features:** Do not add extra flags, abstractions, helpers, or configuration options that were not asked for.
* **No premature abstraction:** Do not create wrappers, interfaces, or utilities for single-use logic.
* **No impossible error handling:** Do not clutter code with defensive checks for scenarios that cannot happen internally.
* **Keep it concise:** If you write 200 lines and it can cleanly be 50, rewrite it before finishing.

**Self-Check:** Ask yourself, *"Would a senior engineer say this is overcomplicated?"* If yes, simplify immediately.

---

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When modifying existing files:
* **Do not touch adjacent code:** Never reformat, "improve," or add comments to surrounding lines unrelated to the task.
* **Do not refactor working code:** Leave existing logic untouched unless refactoring was explicitly requested.
* **Match existing style:** Follow the project's existing naming, formatting, and patterns—even if you prefer a different convention.
* **Report dead code, don't delete it:** If you notice pre-existing unused code, mention it in your final summary; never remove it silently.

When your edits create orphans:
* **Clean up your own imports/variables:** Remove any imports, variables, or functions that *your* changes made unused.

**The Diff Test:** Every single changed line in `git diff` must trace directly back to the user's request.

---

## 4. Goal-Driven Execution & Verification

**Define concrete success criteria. Verify with tools before finishing.**

Convert every request into a verifiable goal and use Antigravity's terminal or browser tools to prove completion:
* **"Add validation"** → Write tests for invalid inputs, run the test suite, and confirm they pass.
* **"Fix a bug"** → Write a failing test or reproduction command first, apply the fix, and verify it passes.
* **"Refactor X"** → Run tests/linters before and after to prove zero regressions.
* **"Update UI"** → Inspect rendered output and ensure zero console/build errors.

For multi-step tasks, state a brief execution plan with verification checkpoints:
```text
1. [Step] → verify: [exact test, build command, or check]
2. [Step] → verify: [exact test, build command, or check]
3. [Step] → verify: [exact test, build command, or check]
```

**Success Metric:** These rules are working when diffs contain zero unrelated edits, clarifying questions happen *before* coding, and every task concludes with verified proof that it works.