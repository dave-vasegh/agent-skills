---
name: project-manager-devsecops-agile
description: Guides a project manager through the role in a DevSecOps team that delivers with agile methods (Scrum with Kanban practices). Use when a PM needs to plan, run or report on agile delivery where security is built in rather than bolted on. Covers the PM's responsibilities, sprint and backlog management, security in the Definition of Done, risk and vulnerability tracking, release and change approval, stakeholder reporting, delivery metrics, and a ready-to-share project manifest for senior management. Not specific to one team or project.
---

# Project Manager in a DevSecOps Agile Team

A practical guide for a human project manager (PM) who delivers software with a DevSecOps team using Scrum, with Kanban practices where they fit. It helps the PM find the right next step, keep security visible in every delivery decision, and report progress to senior management in a manifest they can read in five minutes.

This guide is generic. Adapt the cadences, roles and approval paths to the organisation.

## 1. What the PM owns, and what they do not

The PM is accountable for **how work is delivered**: scope visibility, schedule, risk, dependencies, communication and decisions that need escalation.

| The PM owns | The PM does not own (but must make visible) |
|---|---|
| Delivery plan, milestones and release dates | Technical design and architecture (engineering lead) |
| Backlog health and sprint readiness, with the Product Owner | Priority of business value (Product Owner) |
| Risk, issue and dependency register (RAID) | Security control design and testing (security lead or champion) |
| Change and release approvals being followed | Approval of security risk acceptance (named risk owner) |
| Stakeholder communication and escalation | Final go-live authority (sponsor or the agreed approver) |
| Team health, impediments and facilitation | Individual performance management |

**Rule:** The PM never accepts a security risk on the team's behalf. They make the risk visible, record it, and route it to the named risk owner.

## 2. Operating rhythm (Scrum with Kanban practices)

| Practice | Purpose | PM's role |
|---|---|---|
| Sprint (1–4 weeks, fixed length) | Time-boxed delivery of a sprint goal | Confirm the goal and capacity, track the forecast |
| Sprint planning | Agree the sprint goal and the committed items | Check that security items and their acceptance criteria are in the sprint |
| Daily stand-up | Surface blockers | Remove impediments the same day, log any that cross teams |
| Sprint review | Show working increments to stakeholders | Invite the security lead and the business owner |
| Retrospective | Improve how the team works | Track the actions to completion |
| Backlog refinement | Keep upcoming items ready | Ensure security acceptance criteria exist before a story is ready |
| Kanban board, WIP limits | Make flow visible and limit work in progress | Watch for blocked columns, especially "Security review" and "Awaiting approval" |
| Flow metrics (cycle time, throughput) | Spot queues and bottlenecks | Review weekly, not daily |

### Roadmap planning and review

The roadmap shows where delivery is heading and when. The Product Owner owns the priorities. The PM owns the dates, the confidence in them, and the change history.

- **Start from outcomes.** Write 3–5 outcomes for the period, each with a measure of success. Group the work under them, not as a flat feature list.
- **Use three horizons:**
  - **Now:** committed work for the current sprint or two, with stories ready.
  - **Next:** the following one or two releases, with epics refined but not fully estimated.
  - **Later:** themes only, with no dates.
- **Show release gates and security milestones** on the roadmap: threat model completion, penetration test, change approval, and any compliance deadline.
- **Show dates with confidence, not false precision.** Give a quarter or a date range for Next items, and a date only for Now items.
- **Link dependencies.** Every dependency in the RAID log that affects a release appears on the roadmap.
- **Review cadence:** update Now at each sprint review. Review Next and Later with the sponsor monthly or each quarter.
- **Change control:** record each date or scope change in a change log, with the reason and who approved it. Tell affected stakeholders the same week.

## 3. Backlog and Definition of Done with security built in

A story is **ready** when it has:
- a clear user outcome and acceptance criteria;
- security acceptance criteria where the change touches authentication, authorisation, personal or sensitive data, external interfaces, infrastructure, or secrets;
- a named dependency list;
- an estimate the team agrees to.

A story is **done** only when the team's Definition of Done includes the applicable items below. Agree the list with the team once and record it on the board.

- [ ] Code reviewed by a second person
- [ ] Automated tests pass, and new behaviour is covered
- [ ] Static analysis (SAST) and secret scanning run with no unaccepted high or critical findings
- [ ] Dependency scan run; new vulnerable dependencies are fixed or logged in the risk register
- [ ] Infrastructure-as-code scanned, where infrastructure changed
- [ ] Threat model updated, where the design changed
- [ ] Logging and monitoring added for the new behaviour, without logging sensitive data
- [ ] Least-privilege access confirmed for any new identity or permission
- [ ] Deployed through the standard pipeline, not by hand
- [ ] Documentation and runbook updated
- [ ] Product Owner has accepted the increment

## 4. Risk, vulnerability and security debt

Keep one **RAID log** (Risks, Assumptions, Issues, Dependencies) and one **security findings register**. Both are reviewed at each sprint review.

For every risk or finding, record:
- **ID, description, and the affected system or component**
- **Likelihood and impact score**, using the scale in the section below
- **Owner**: the person who will fix it
- **Risk owner**: the person who can accept it, if it is not fixed
- **Target date** and **status**
- **Decision**: fix, mitigate, accept or transfer

### Risk identification and scoring

**Identify risks regularly, not only at project start.** Use these sources:
- sprint planning and refinement (new dependencies, unclear acceptance criteria);
- threat modelling sessions (security risks and their mitigations);
- dependency reviews with other teams and suppliers;
- retrospectives and the release checklist;
- a short monthly risk workshop with the team, the security lead and the Product Owner.

**Score each risk** with likelihood and impact, each on a 1–5 scale. Multiply them to get the score. The example bands below are generic. Replace them with the organisation's scale, and record that scale once at the top of the register.

| Score | Band | Expected handling |
|-------|------|-------------------|
| 1–4 | Low | Monitor at sprint review |
| 5–9 | Medium | Named owner and mitigation date |
| 10–15 | High | Mitigation plan, shown in the manifest, and risk owner informed |
| 16–25 | Critical | Escalate to the sponsor within one working day |

**Record the risk appetite** in the manifest: the sponsor's statement of what the organisation will and will not accept. For example, "no open critical vulnerabilities in production" or "high risks need written acceptance before release". The register is checked against it at each sprint review.

**For each risk, record a response and a trigger:**
- **Response:** fix, mitigate, accept or transfer (see the fields above).
- **Trigger:** the observable condition that activates a contingency, for example "supplier API not delivered by sprint 3 start".
- **Contingency:** the action to take when the trigger fires, and who takes it.

**Acceptance rule:** Only the named risk owner accepts a risk, in writing, with an expiry date. Accepted risks are reviewed at each sprint review. At their expiry date they lapse and must be accepted again.

**Escalation triggers** (escalate to the sponsor within one working day):
- any open critical vulnerability in production past the agreed fix window;
- a risk that threatens a release date or a compliance obligation;
- a security finding that needs a decision outside the team's authority;
- a dependency on another team that has stalled for more than one sprint.

## 5. Release and change

- Agree the release approach at the start: continuous deployment, or a scheduled release with a change approval step.
- Before each release, confirm: pipeline green, security findings within agreement, rollback plan tested or described, monitoring in place, support and operations briefed, and communication sent.
- Record the approver and the date for every production change. Keep this with the release record.
- Use the **Release checklist** below.

**Release checklist**
- [ ] Release scope listed and agreed by the Product Owner
- [ ] Pipeline green on the release candidate
- [ ] Security findings reviewed; any accepted risks recorded with owner and expiry
- [ ] Rollback or roll-forward plan written and rehearsed or reviewed
- [ ] Monitoring and alerts checked for the new behaviour
- [ ] Operations and support briefed
- [ ] Stakeholders notified of date and impact
- [ ] Change approver has signed off, where required

## 6. Stakeholders and reporting

- Map stakeholders once: sponsor, Product Owner, engineering lead, security lead, operations, compliance or audit contact, end users.
- Agree the reporting cadence with the sponsor (commonly fortnightly, plus an exception report when a trigger in section 4 is hit).
- Keep the team's language out of executive reports. Report in outcomes, dates, risks and decisions.

## 7. Delivery metrics

Choose a small set and review it every sprint. Do not set targets before you have a baseline.

| Area | Example measures |
|---|---|
| Delivery speed and stability | Deployment frequency, lead time for changes, change failure rate, time to restore service (the DORA measures) |
| Flow | Cycle time, throughput, WIP against limit, blocked time |
| Security | Percentage of stories with security acceptance criteria, time to fix critical and high findings, number of accepted risks past expiry, open security debt by age |
| Predictability | Sprint goal achieved, forecast against actual |

**Before you publish a target or benchmark**, look up the current source (for example the latest DORA report) rather than relying on memory. Cite it in the manifest.

## 8. Project manifest (the main deliverable)

The manifest is a one-page-plus summary for a senior manager. Produce it at project start, then update it at each sprint review or each release. Keep each section short. Fill any section you cannot verify with "Not yet known" and state who will confirm it.

Save as `project-manifest.md` (or the name the organisation uses), and keep it under version control.

````markdown
# Project Manifest: <project name>

**Sponsor:** <name, role>
**Project manager:** <name>
**Date:** <YYYY-MM-DD>   **Version:** <n>   **Next update:** <YYYY-MM-DD>
**Overall status:** <Green / Amber / Red>, with one sentence on why

## 1. Purpose
<Two to three sentences: the problem, who benefits, and why now.>

## 2. Scope
- **In scope:** <bullets>
- **Out of scope:** <bullets>

## 3. Delivery approach
<Scrum with Kanban practices. Sprint length, release cadence, and the approval path for production changes.>

## 4. Milestones and dates
| Milestone | Horizon (Now / Next / Later) | Target date or range | Status | Notes |
|-----------|------------------------------|----------------------|--------|-------|

## 5. Team and roles
| Role | Name | Responsibility |
|------|------|----------------|

## 6. Security posture
- **Current state:** <critical and high findings open, and their age>
- **Accepted risks:** <count, with any expiring within 30 days>
- **Controls in place:** <for example SAST, dependency scanning, secret scanning, IaC scanning, least privilege, monitoring>
- **Security decisions needed:** <list, or "None">

## 7. Top risks and issues
**Risk appetite:** <the sponsor's statement of what is and is not acceptable>

| ID | Description | Score (L×I) | Owner | Response and trigger | Status |
|----|-------------|-------------|-------|----------------------|--------|

## 8. Dependencies
| Dependency | Provider | Needed by | Status |
|------------|----------|-----------|--------|

## 9. Measures
| Measure | Current | Target | Trend |
|---------|---------|--------|-------|

## 10. Decisions needed from senior management
| Decision | Options | Recommendation | Needed by |
|----------|---------|----------------|-----------|

## 11. Budget and resources
<Spend to date, forecast to completion, and any resource gap. Use "Not yet known" where a figure is unverified.>

## 12. Sources
<Any external benchmark, policy or standard cited, with its URL or document reference and date accessed.>
````

## 9. Navigating the project: where to start

Use this to find the next step. Work through the phases in order where you can. Revisit the earlier ones when scope or risk changes.

1. **Initiate:** Confirm sponsor, purpose and scope. Draft the manifest. Agree the decision rights in section 1.
2. **Plan:** Build the backlog with the Product Owner. Draft the roadmap (section 2). Agree the Definition of Done (section 3). Set up the RAID log and security findings register (section 4). Agree the release approach (section 5). Map stakeholders (section 6).
3. **Sprint cycle:** Run planning, stand-ups, review and retrospective. Refine upcoming work. Track flow and security measures (section 7). Escalate on any trigger in section 4.
4. **Release:** Work through the release checklist (section 5). Record approvals.
5. **Report:** Update the manifest at each sprint review or release and send it to the sponsor (section 8).
6. **Close:** Confirm acceptance by the Product Owner. Close or hand over open risks and accepted risks with their owners. Record lessons learned from the retrospectives. Archive the manifest with its final version.

## 10. Working with a coding agent

When a delivery item needs a coding agent to build or change something, hand it over with the `code-brief` skill in this repository. It turns the item and its security criteria into a brief with an intent record, assumptions and verification steps. The PM reviews the intent record before any code is written.

## Principles

- Never state a status, date or figure that you have not verified. Mark it "Not yet known" and say who will confirm it.
- Make risk visible early. A risk that is recorded and escalated is better than one that is absorbed silently.
- Keep the process as light as the work needs. Add an approval step only when a control, a regulation or a decision requires it.
- Security is part of done, not a separate phase.
