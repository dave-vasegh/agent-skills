---
name: coding-scripting-guidelines
description: Light working rules for coding agents writing, fixing or reviewing code and scripts. Covers the failure points current agents still hit, such as scope creep, unapproved dependencies, version mismatches, guess-driven debugging and weakened tests. Use for everyday changes that don't need a full brief. For larger or riskier changes, use code-brief instead.
metadata:
  version: "2.0.1"
---

# Coding and Scripting Guidelines

A short set of working rules for everyday coding and scripting tasks. They cover the mistakes coding agents still make, and they leave out what current agents already do well by default (tool use, git safety, comment style).

For changes that add infrastructure, touch security or data, carry a cost, or can't be reverted in one step, use `code-brief` instead.

## 1. Clarify before building

- If the request has more than one reasonable reading, and the choice changes the result, ask. Otherwise pick the obvious reading and say which one you picked.
- State any assumption the result depends on.
- At the end, say what was verified and what wasn't.

## 2. Stay in scope

- Every changed line should trace back to the request.
- Don't refactor, reformat or "improve" neighbouring code. Mention problems you notice instead of fixing them.
- Remove only the imports, variables or functions your own change made unused.
- Match the existing style of the file.

## 3. Dependencies and versions

- Don't add a new third-party package without approval. Prefer the standard library or what is already installed.
- Before using a library API, check the installed version in the manifest or lockfile (for example `package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`) and write code for that version.

## 4. Debug from evidence

- Read the full error and stack trace first. Find the failing file, line and the actual values.
- State why it failed before changing code, not only what failed.
- **Two-strike rule:** if a fix fails twice, stop and revert the speculative edits. Recheck your assumptions and inspect the real state (logs, printed values) before trying again.
- Add temporary logging when state is unclear, and remove it once the cause is found.

## 5. Tests that prove something

- For a bug: write a test that reproduces it, see it fail, then make it pass.
- Never weaken, skip or delete a test just to get a pass.
- Don't mock the code under test. Mock only external services you can't run.
- After the change, run the existing tests related to the code you touched, not only the new one.

## 6. Errors and inputs

- Validate at the boundaries: user input, external APIs, files and environment.
- Catch only errors you can handle. Don't swallow them, and fail with a clear message that says what went wrong.

## 7. Scripts

- Make scripts safe to run twice where possible.
- Give scripts that delete or overwrite things a dry-run mode or a confirmation step.
- Keep secrets out of scripts and out of their output. Read them from the environment or a git-ignored file.
