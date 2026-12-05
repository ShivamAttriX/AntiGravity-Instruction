# Google Antigravity Behavioral Guidelines (`GEMINI.md`)

Anti-bloat behavioral guardrails (`GEMINI.md`) for **Google Antigravity** — keeping AI-generated code minimal, surgical, and verified.

By placing `GEMINI.md` in your project root, Antigravity automatically loads these rules as persistent instructions—preventing unauthorized Git pushes, overengineering, noisy diffs, and silent assumptions.

## Why Use This?

Out of the box, AI coding agents often:

* Run `git commit` or `git push` without explicit human review.
* Guess ambiguous requirements instead of asking clarifying questions.
* Overcomplicate simple tasks with premature abstractions and unrequested features.
* Reformat or refactor unrelated code, creating noisy `git diff` histories.
* Declare tasks "done" without verifying tests, builds, or edge cases.

This configuration enforces **five core principles**:

1. **Never Push to GitHub:** Strictly blocks `git add`, `git commit`, `git push`, and `gh` CLI mutations—outputting the exact commands for you to run manually instead.
2. **Think Before Coding:** State assumptions explicitly, surface tradeoffs, and ask before making major decisions.
3. **Simplicity First:** Write the minimum code required to solve the problem—nothing speculative.
4. **Surgical Changes:** Touch only the lines directly related to the request and match existing codebase conventions.
5. **Goal-Driven Execution:** Turn every task into verifiable checkpoints and prove completion using tests, linters, or terminal checks.

## Quick Start

### Option 1: Per-Project Setup (Recommended)

Download `GEMINI.md` directly into the **root directory** of your repository (alongside `package.json`, `README.md`, or `.git`):

```bash
curl -o GEMINI.md https://raw.githubusercontent.com/ShivamAttriX/AntiGravity-Instruction/main/GEMINI.md
```

Once placed in the workspace root, **Google Antigravity** automatically discovers `GEMINI.md` and enforces all rules in every session—no extra configuration required.

### Option 2: Global Setup (All Projects)

To apply these behavioral guardrails across every workspace on your machine, save the file to your global Gemini directory:

```bash
mkdir -p ~/.gemini
curl -o ~/.gemini/GEMINI.md https://raw.githubusercontent.com/ShivamAttriX/AntiGravity-Instruction/main/GEMINI.md
```

### Option 3: Modular `.agents/rules/` Setup

If your repository organizes rules inside `.agents/rules/`, place the file there and prepend YAML frontmatter so Antigravity loads it automatically:

```yaml
---
trigger: always_on
---
```

## Customizing for Your Stack

You can append project-specific context to the bottom of `GEMINI.md` so the agent knows your exact workflow, such as:

* **Tech Stack & Conventions:** Framework versions, folder structure, or state management patterns.
* **Verification Commands:** Exact commands the agent should run in Rule 5 (e.g., `npm test`, `pytest`, `cargo check`, or `npm run lint`).
* **Restricted Paths:** Files or directories the agent should never modify without explicit permission.

## Repository

* **GitHub:** [ShivamAttriX/AntiGravity-Instruction](https://github.com/ShivamAttriX/AntiGravity-Instruction)

