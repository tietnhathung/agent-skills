---
name: nim-worker
description: Explicit-only workflow delegating heavy file reading, coding, and test loops to OpenCode CLI running NVIDIA Nemotron 3.5 Super VL 120B. NEVER auto-invoke unless explicitly requested via "nim-worker" or "/nim-worker".
disable-model-invocation: true
---

# Brain (Antigravity) & Hands (OpenCode Nemotron 3.5 Super) Workflow

**Activation Rule:** Execute ONLY when explicitly invoked by the user. Do not read large files directly; delegate heavy I/O, coding, and test loops to `opencode run`.

## 1. Context Discovery (Delegate)
Run headless OpenCode to locate and summarize relevant code:
`opencode run "Find files related to [topic] and summarize architecture/functions in <250 words."`

## 2. Technical Plan (Gemini)
Based on the summary, design a concise step-by-step plan (target files, logic, edge cases). Ask for confirmation only if changes are high-risk or architectural.

## 3. Execution & Test Loop (Delegate to Nemotron 3.5 Super)
Run OpenCode (configured with `nvidia/nemotron-3.5-super-vl-120b-a12b` as default):
`opencode run "Implement: [step details]. Run linter and unit tests, iteratively fixing errors until 100% pass."`

## 4. Code Review & Sign-off (Gemini)
Run `git diff` and `git status`. Verify logic, edge cases, and security against the plan. If defects exist, send targeted fix instructions back via `opencode run` before concluding.