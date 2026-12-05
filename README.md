# Google Antigravity Behavioral Guidelines (`GEMINI.md`)

A drop-in `GEMINI.md` rule file designed to make the **Google Antigravity** AI agent more disciplined, predictable, and surgical when writing and editing code.

By placing this file in your project root, Antigravity automatically loads these rules as persistent instructions—reducing overengineering, unnecessary diffs, and silent assumptions.

---

## Why Use This?

Out of the box, AI coding agents often:
- Guess ambiguous requirements instead of asking clarifying questions.
- Overcomplicate simple tasks with premature abstractions and unrequested features.
- Reformat or refactor unrelated code, creating noisy `git diff` histories.
- Declare tasks "done" without verifying tests, builds, or edge cases.

This configuration enforces four core engineering principles:
1. **Think Before Coding:** State assumptions explicitly, surface tradeoffs, and ask before making major decisions.
2. **Simplicity First:** Write the minimum code required to solve the problem—nothing speculative.
3. **Surgical Changes:** Touch only the lines directly related to the request and match existing codebase conventions.
4. **Goal-Driven Execution:** Turn every task into verifiable checkpoints and prove completion using tests, linters, or terminal checks.

---

## Quick Start

### Option 1: Per-Project Setup (Recommended)
1. Copy `GEMINI.md` into the **root directory** of your repository (alongside `package.json`, `README.md`, or `.git`).
2. Open your project in **Google Antigravity**.
3. Start prompting—Antigravity automatically discovers `GEMINI.md` at the workspace root and applies its rules to every session.

```bash
curl -o GEMINI.md <your-raw-github-url>/GEMINI.md
```

### Option 2: Global Setup (All Projects)
To apply these behavioral rules across every workspace on your machine, place the file in your global Gemini configuration directory:

```bash
mkdir -p ~/.gemini
cp GEMINI.md ~/.gemini/GEMINI.md
```

### Option 3: Modular `.agents/rules/` Setup
If your repository organizes rules inside `.agents/rules/`, move the file there and prepend YAML frontmatter so Antigravity loads it automatically:

```markdown
---
trigger: always_on
---
```

---

## Customizing for Your Stack

You can append project-specific context to the bottom of `GEMINI.md` so the agent knows your exact workflow, such as:
- **Tech Stack & Conventions:** Framework versions, folder structure, or state management patterns.
- **Verification Commands:** Exact commands the agent should run in Step 4 (e.g., `npm test`, `pytest`, `cargo check`, or `npm run lint`).
- **Restricted Paths:** Files or directories the agent should never modify without explicit permission.

---

## Credits & License

Adapted from community LLM coding best practices (`CLAUDE.md`) and tailored specifically for **Google Antigravity**'s agentic workflow. Free to use, modify, and share under the MIT License.