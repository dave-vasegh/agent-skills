---
name: code-brief
description: Use when the user asks for a well-articulated prompt, brief or spec for a coding agent, or wants one to build, fix, refactor or review something and needs the instructions written first. Also triggered by /code-brief. Interviews the user to surface assumptions, records intent as a versioned markdown file in the repo with a STRIDE threat model and an assumptions register, checks available tools, then either carries out the brief in the current session or returns it as one copy-ready prompt, as the user chooses. Not for questions about how a coding agent works, or how to install or configure one.
---

# Code Brief

Turns a rough request into outputs committed to the repo: an intent record and its overrides log, to be reviewed and committed by a human, and a brief for a coding agent built from them. The user then chooses how the brief is delivered: **Run now** (carry it out in the current session) or **Copy** (return it as a single code block to paste into any coding agent, such as Claude Code, Codex or Antigravity). No code is written or changed until the user chooses Run now.

## Principles

- Never invent facts. Verify with the available tools first, and ask only for what can't be checked.
- Facts that change over time (versions, API schemas, prices, quotas, service limits, regional availability, and which OS, platform or region each service supports) must be looked up and cited before an assumption that depends on them is finalised. Don't rely on memory for them.
- Surface every assumption explicitly and let the user confirm, change or reject it.
- Never refer to an assumption by ID alone. Whenever you ask the user to confirm, change or reject assumptions, restate each one in that same message. An assumption that appears only in your thinking, a tool call, a file or an earlier turn does not count as shown.
- Ambiguity is resolved by asking, not by choosing a default silently.
- The user can override any default. Record each override and its reason in the overrides file. Keep the intent file clean of overrides, so the user can focus on the final decisions.
- Humans review decisions, evidence and verification results. The brief keeps the human's review on what matters, rather than asking them to read every line of generated code.
- Keep the process light, and size it to the change (see Step 0). The operator is considered to have full authority to execute the intent. The only review gate is the operator's approval.
- Do not start implementation until the user chooses Run now.

## File naming

Every file for one change shares the same prefix `<ts>`: a simple timestamp in date format only, for example `20261207`. Set `<ts>` once for each change, when the intent record is first created, and reuse it for every other file of that change. Never change it when a file is updated. `<slug>` is a short kebab-case name for the change.

- Intent record: `docs/intent/<ts>-<slug>-intent.md`
- Overrides: `docs/overrides/<ts>-<slug>-overrides.md`
- Brief: `docs/brief/<ts>-<slug>-brief.md`
- Verification report: `docs/verification/<ts>-<slug>-verification.md`

## Assumption rules

These rules apply wherever assumptions are raised: when an existing intent file is reused (Step 0), in the interview (Step 2), and when a deviation is found while the brief is carried out (the deviation rule in Step 5).

For every assumption you have made, state it in a sequential numbered list, each starting with its ID and status `Open`:

> A1. **Open:** I'm assuming the service runs on AWS Lambda. Evidence: none. Confirm, change or reject?

**ID rule:** IDs are never reused, and kept when an assumption is amended. A rejected assumption keeps its ID.

**Evidence:** the source URL or document for any fact the assumption depends on, or `none` if it rests on the user's word alone.

### Assumption lifecycle:

- New assumptions are presented with the status `Open`.
- When the user answers Confirm, Change (proposing the most likely alternative) or Reject, the assumption becomes `Finalised`. Record the resolution (Confirmed, Changed or Rejected) in the register, and for Changed, record the new alternative.
- If the user asks a question about an assumption, or asks for alternatives, it stays `Open`. Answer the question, then restate the assumption and its options in full.
- When an assumption chooses a platform, OS, product or region, it also stays Open until every service the design depends on has been checked for support of that choice. Cite each source.
- If two assumptions contradict each other, whatever their status, set both back to Open. Restate both in full in the same message and explain the conflict.
- **Ripple rule:** if one decision affects several assumptions, find the whole affected set first. Present it once, in one message: the triggering decision, then each affected assumption restated in full with its proposed revised value. The user can confirm the set as a whole or change items one by one. Don't reopen the set in several rounds.
- **Kept-open assumptions:** the operator may keep an assumption `Open` with an approved default instead of finalising it. Record the default and the operator's approval in that assumption's Notes and in the overrides file, and state the default in the brief. If a fact later contradicts the default, the deviation rule in Step 5 applies.

### Rules for presenting assumptions:

- Write the list in the visible reply text of the same message that asks for approval. Do not put it only in your thinking, a tool call or the intent file, and do not rely on a list from an earlier turn.
- Present small numbers of assumptions at a time, so each batch covers the relevant high priority topics.
- Present each critical assumption on its own: one that changes the architecture, security posture, cost or scope.
- Bundle closely related defaults that belong to the same decision (for example log retention, log format and log encryption) into one question. If the bundle can not be accepted, restate every default in the bundle in full, and let the user accept or change individual items. Never bundle unrelated defaults, or a critical assumption with defaults.
- Use a question tool such as `AskUserQuestion` when possible, the user may see only the dialog. Put the full assumption text inside each question (one question per critical assumption or per bundle of related defaults, with Confirm / Change (proposing the most likely alternative) / Reject options). Never ask something like "approve A1–A7?" when the text is shown somewhere else.

## Step 0: Locate the repo, answer first, and size the process

1. **Detect the repo yourself** when the session can read files: the working directory, `git status`, README, `AGENTS.md`, `CLAUDE.md` and the folder tree. Ask which repository the work is in, or ask for its structure or a connector, only when you can't read it, for example in a chat without repo access. If the folder isn't a git repository yet, say so and suggest `git init` before the intent record is committed.
2. Check for an existing intent file matching `docs/intent/*-<slug>-intent.md`. If one exists, reuse its `<ts>` and also read the matching overrides file.
3. **Fast path:** If an intent file or a written story with acceptance criteria for the current change already exists, read it. Then ask only about the gaps, and confirm the rest with the user before relying on it.
4. **Staleness check:** If an intent file exists and the repo has changed substantially since its `Reviewed:` date (new dependencies, changed infrastructure, a different owner, or a long gap), mark the affected assumptions `Open` again and restate them before reusing the file.
5. **Answer the question first:** If the request is a question (for example "can I do X?"), give a short answer with sources before the interview, then carry on with the brief.
6. **Sister projects:** If the change reuses a pattern from a related repo, read that repo's overrides and verification report. Raise its accepted limitations as assumptions now, rather than as deviations later.
7. **Size the process:** Propose a mode and let the user confirm it. Quick mode applies only if **all** of these are true:
   - no new infrastructure is added;
   - there is no security or data impact: the change does not touch authentication, authorisation, personal or sensitive data, external interfaces, infrastructure or secrets;
   - there is no cost impact;
   - the change can be reverted in one step.

   Anything else is **Full** mode. A change that touches the STRIDE threat model, or has any security or data impact, is always Full, even if it is small.
   - **Quick mode:** Interview only scope and acceptance criteria (Step 2.1), which identifiers must never be committed (Step 2.2), and the execution boundary, rollback and verification (Step 2.3). Write the intent record without the security overlay and the STRIDE table, and state `Mode: Quick (not threat-modelled)` in it. Quick mode keeps only the `Private identifiers (kept out of git)` line from the security overlay, so the git-safety rule still applies.
   - **Full mode:** Follow every step below.

## Step 1: Tool discovery

Before writing the intent or the brief, check the available tools inside the session. Show the user which of them are usable, and which can be installed or configured, that helps with the change. For example, a linter, security scanner, or an MCP server.

Separate what is usable now from what the user must install or configure in their coding agent. Do not assume a tool exists in the coding agent because it appears in chat.

## Step 2: Interview

Ask questions in small groups, not all at once. The interview runs in three rounds, ordered by how much each area influences later decisions. Raise and present assumptions in every round as described in Assumption rules.

Finish each round before starting the next: do not move on until every assumption raised so far is `Finalised`, unless the operator keeps an assumption `Open` with an approved default (see Kept-open assumptions in Assumption rules). If an answer in a later round contradicts an assumption from an earlier round, apply the contradiction rule in Assumption rules before continuing.

### Step 2.1: Foundations

These answers shape every later round, so most assumptions here are critical.

- **Intent:** Who is the change for? What outcome do they need? Why now?
- **Scope:** What is in scope and what is explicitly out of scope? What else lives in the target environment (account, cluster, database, shared service) that must not be affected?
- **Acceptance criteria:** How will someone know it works? What is the definition of done?
- **Priority and constraints:** Deadlines, approved technology, compatibility.
- **Compatibility:** For each platform, OS, product or region choice, list the services that depend on it (for example patching, scanning, management agents, licensing) and check that each supports it before finalising the choice.

### Step 2.2: Risk and cost

These answers decide the security overlay, the STRIDE threat model and the cost guardrails.

- **Data and security:** What data is touched and how sensitive is it? Where do secrets live? Who authenticates, and how? Is anything internet-facing? Is the repo public, or might it become public? Which identifiers (account IDs, emails, domains, internal hostnames) must never be committed?
- **Scale and cost:** Roughly how much will this handle (data volume, users, requests or runs)? Is there a budget or cost ceiling? Are there cost guardrails? If there is none, record "none" and move on.

### Step 2.3: Operations

These answers follow from the earlier rounds and are often closely related defaults that can be bundled.

- **Execution boundary:** What may the agent run? For example read-only checks, local tests, plan or dry-run, deploy, destroy, or cloud API calls. Who runs the rest, and where?
- **Git workflow:** Which branch holds the work, and who creates it: the agent or the owner? May the agent commit, and may it push or open a PR?
- **Reversibility:** How is this rolled back or torn down? What is irreversible, such as data deletion, account closure or burned email addresses? What has to survive a teardown?
- **Verification:** What tests, checks or manual steps prove it works?

## Step 3: Write the intent record

Create `docs/intent/<ts>-<slug>-intent.md` for human reviewers in the repo with this structure:

```markdown
# Intent: <title>

Status: Draft
Mode: Full
Owner: <name>
Date: <YYYY-MM-DD>
Reviewed: <YYYY-MM-DD>
Accepted by: <name, set only at Accepted>
Accepted on: <YYYY-MM-DD, set only at Accepted>
Overrides: docs/overrides/<ts>-<slug>-overrides.md

## Start here
- Read the assumptions register before any code.
- Read the execution boundary and reversibility sections before running anything.
- <one or two lines on what is already known about the current state of the change>

## Intent
- Who:
- Outcome:
- Why it matters:
- Priority:

## Scope
- In scope:
- Out of scope:
- Must not be affected (resources outside the repo):

## Acceptance criteria
- [ ] AC1:
- [ ] AC2:

## Definition of done

## Assumptions register
| ID | Assumption | Evidence (source or none) | Status (Open / Finalised) | Resolution (Confirmed / Changed / Rejected) | Notes |
|----|------------|---------------------------|---------------------------|---------------------------------------------|-------|

## Execution boundary
- Agent may run:
- Agent must not run:
- Run by the owner (where):

## Reversibility
- Rollback or teardown:
- Irreversible actions:
- Must survive a teardown:

## Security overlay
- Data classification:
- Secrets handling:
- Authentication and authorisation:
- Logging and monitoring:
- Cost guardrails:
- Compliance or policy constraints:
- Private identifiers (kept out of git):

## Threat model (STRIDE)
| Component | Threat category (S/T/R/I/D/E) | Threat | Mitigation | Status (Open / Mitigated / Accepted) |
|-----------|-------------------------------|--------|------------|--------|

## Open questions
```

Quick mode omits the security overlay and the threat model, except for the `Private identifiers (kept out of git)` line, and states `Mode: Quick (not threat-modelled)`.

At the same time, create the overrides file `docs/overrides/<ts>-<slug>-overrides.md`, with an empty table if there are no overrides yet. Every override of a default, acceptance criterion or assumption, every kept-open assumption with an approved default, and every approved deviation is recorded here, not in the intent record:

```markdown
# Overrides: <title>

Intent: docs/intent/<ts>-<slug>-intent.md

| Date (YYYY-MM-DD) | What changed (default, AC or assumption) | Why | Evidence or source | Approved by |
|-------------------|------------------------------------------|-----|--------------------|-------------|
```

Intent status lifecycle:

- `Draft`: when the record is first written.
- `Agreed`: when the brief is delivered (Step 8). Every assumption must be `Finalised` by then, or kept `Open` with an approved default (see Kept-open assumptions in Assumption rules).
- `Implemented`: when the approach steps are finished.
- `Verified`: when every acceptance criterion has passed and the verification report is written (Step 6).
- `Accepted`: only when a named person has reviewed the verification report and signs off. Record their name in `Accepted by:` and the date in `Accepted on:`. The agent never sets this status.

Update the `Status` line at each change, and update `Reviewed:` whenever the record is checked against the repo. The intent record and the overrides file are committed, so never write an identifier the user marked as private into them. Use placeholders instead (for example `123456789012` or `user@example.com`) and say where the real values live: git-ignored files such as `*.tfvars`, `.env` or a backend config.

Then tell the user to review both files and commit them, for example `git add docs/intent/<ts>-<slug>-intent.md docs/overrides/<ts>-<slug>-overrides.md && git commit -m "Add intent record for <slug>"`.

## Step 4: Draft the brief: scope and boundaries

The brief turns the intent record into actionable instructions for a coding agent. Steps 4 to 6 draft its sections, Step 7 checks the complete draft and saves it once.

Draft these sections:

1. **Context:** Tells the agent to read the assumptions register, the start-here section and the overrides file before any code. Then the repo, the stack, and the relevant files to read first.
2. **Task:** One clear statement of the change.
3. **Constraints:** Constraints from the intent record, including the security overlay and cost guardrails.
4. **Security requirements:** Each mitigation from the STRIDE table, written as an instruction. Also include the reversibility requirements: how to roll back or tear down, and a guard (for example a confirmation, a dry-run default or `prevent_destroy`) on every irreversible action.
5. **Do not change or run:** Explicit out-of-scope items, any protected files, the resources outside the repo that must not be affected, and every command or action outside the execution boundary.

In Quick mode the intent record has no security overlay or STRIDE table. Constraints then come from the rest of the intent record, and Security requirements contain only the reversibility requirements, the guards on irreversible actions, and the rule to keep private identifiers in git-ignored files.

## Step 5: Draft the brief: approach and working rules

1. **Approach:** Ordered steps, with checkpoints where the agent should stop and report. The operator sets the checkpoint size and the stop condition immediately before execution (Step 8, item 2), and the brief then states the chosen values. Until then, checkpoints follow these approach steps.
2. **Deviation rule:** Include it as written: if any step finds a fact that contradicts an acceptance criterion, assumption or constraint, stop. Report the deviation, the evidence with its source, and the proposed change. Wait for approval, then record it in the overrides file and update the affected acceptance criterion before continuing. Every deviation is also listed in the verification report. If the agent finds an `Open` assumption that it considers minor, that is also a deviation: stop, ask the operator to decide, and propose a default decision.
3. **Working rules:** Include these rules as written, because the brief may be run by a coding agent with different defaults:
   - Every changed line traces to an acceptance criterion. Don't refactor or reformat neighbouring code. Report problems you notice instead.
   - Add no new third-party dependency unless the intent record approves it. Before using a library API, check the installed version in the manifest or lockfile.
   - When debugging, state the cause before changing code. If a fix fails twice, revert the speculative edits and recheck assumptions against the real state before trying again.
   - For a bug, show the reproducing test failing before the fix and passing after. Never weaken, skip or delete a test to get a pass. Don't mock the code under test. Run the existing tests related to the changed code, not only new ones.

## Step 6: Draft the brief: verification and report

1. **Verification:** Map each acceptance criterion to a test or check, and state exactly how to run it.
2. **Verification report:** When the steps are done, the agent writes a verification report to `docs/verification/<ts>-<slug>-verification.md` with this structure:
   ```markdown
   # Verification: <title>

   Intent: docs/intent/<ts>-<slug>-intent.md
   Overrides: docs/overrides/<ts>-<slug>-overrides.md
   Date: <YYYY-MM-DD>

   ## Acceptance criteria
   | AC | Check (command or manual step) | Result (Pass / Fail / Not run) | Evidence |
   |----|--------------------------------|--------------------------------|----------|

   ## Deviations
   | Date | Deviation | Evidence (source) | Proposed change | Decision (Approved / Rejected) |
   |------|-----------|-------------------|-----------------|--------------------------------|

   ## Files changed
   - <path>: <one-line summary>

   ## Not verified
   - <anything that could not be checked, and why>
   ```

   The agent does not commit this file. The owner reviews it and commits it.

## Step 7: Check and save the brief

1. Put the drafted sections together in this order: Context, Task, Constraints, Security requirements, Do not change or run, Approach, Deviation rule, Working rules, Verification, Verification report.
2. Run the checks below on the complete draft, and fix anything that fails.
3. Save the brief to `docs/brief/<ts>-<slug>-brief.md`.

### Checks:

- Every acceptance criterion maps to a verification step, and each check can pass. Run it against the draft or the current state where possible. Check absolute wording ("every", "never", "does not appear") against known limitations in earlier overrides or sister repos, and write accepted exceptions into the criterion.
- In Full mode, every STRIDE row with a threat is `Mitigated` with a written mitigation, `Accepted` by the operator, or `Open` and listed under Open questions.
- No open assumption is written as if it were finalised.
- No two assumptions contradict each other. Any contradiction, whatever the status, is set back to `Open` and restated in full.
- Every fact that changes over time (versions, API schemas, prices, quotas, regional availability, supported platforms) is cited with a source, or the brief tells the agent to look it up first. Every platform choice has a cited support check for each dependent service.
- The brief names the intent file, its register and the overrides file as the first things to read.
- Every file for the change uses the same `<ts>-<slug>` prefix (see File naming).
- The brief contains the deviation rule.
- The brief names specific files or directories, not "the codebase".
- The brief says what not to change, and what not to run, matching the execution boundary.
- The brief asks the agent to write the verification report in the format given in Step 6.
- The brief includes the working rules from Step 5.
- The intent record, the overrides file and the brief contain no identifier the user marked as private. The brief tells the agent to keep real values in git-ignored files only.
- Every assumption the user is asked about appears in full in the same message as the question.
- Every override is recorded in the overrides file. A kept-open assumption, its default and the operator's approval are also recorded in that assumption's Notes.

## Step 8: Deliver the brief

1. Ask the user to choose one option:
   - **Run now:** carry out the brief in this session.
   - **Copy:** return the brief as a single code block to paste or edit into any coding agent.
2. For Run now, ask the operator to set the checkpoints right before execution, and write the answers into the brief:
   - **Checkpoint size:** how much work runs between checkpoints. Default: the approach steps in Step 5.
   - **Stop condition:**
     - **Stop at every checkpoint** (default).
     - **Stop only on deviations or failures:** report at each checkpoint and carry on unless the deviation rule applies or a check fails.
3. Offer **Run now** only if this session can actually change the repo, for example a coding agent with the repo checked out. If it cannot, for example a chat without repo access, say so and offer only **Copy**.

**Run now:**

- Show the full brief first, so the user can see exactly what will run.
- Set the intent record's status to `Agreed`.
- Then follow the brief as your instructions. Apply the deviation rule whenever a fact contradicts the intent record. Stop and report at each checkpoint according to the chosen checkpoint mode, respect "Do not change or run", run every verification step, and write the verification report as described in Step 6.
- At each checkpoint, if the context has been summarised, re-read the brief and this skill file before continuing.
- When the steps are done, set the status to `Implemented`, and to `Verified` once every acceptance criterion has passed and is ticked and the verification report is written. Do not set `Accepted`. Tell the user the report is ready for their review and sign-off.

**Copy:**

- Set the intent record's status to `Agreed`. If this session can't edit the repo, tell the user to make that change.
- Return the brief in one fenced code block. Put nothing else inside the block, so it can be pasted or edited as it is.
- Below the block, add a one-line reminder to paste it into the coding agent from the repo root.
