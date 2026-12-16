# Agent Skills

A personal toolkit of Agent SKILLs for DevSecOps fundamentals and project management. Built to help AI Agents plan clearly, code cleanly and ship securely.

## Skills Included

**code-brief:** Generate project intent and well articulated initial prompt

**coding-scripting-guidelines:** Code quality guidelines

**simple-website:** Static website engineering standard

**project-manager-devsecops-agile:** Project manager guide for DevSecOps agile delivery (Scrum with Kanban practices)

### Code Brief

**Directory:** `code-brief/`

Turns a rough request into a versioned intent record and a Code brief. The operator then chooses to run the brief straight away in the current session, or to get it as a single copy-ready code block to paste or edit. No code is changed unless the operator chooses to run it. It covers:

- **Repo and intent discovery:** Detects the repo and git state, finds any existing intent file or story with acceptance criteria, and asks only about the gaps
- **Answer first, then size the process:** Answers a feasibility question with sources before the interview, and proposes Quick mode (small, low-risk changes) or Full mode
- **Tool discovery:** Lists the skills, MCP servers and connectors available now, and suggests ones to install or configure in coding agent environment.
- **Structured interview:** Intent, scope (including what else shares the target environment), acceptance criteria, constraints, scale and cost, data and security (including identifiers that must stay out of git), the execution boundary, reversibility, and verification, asked in small groups
- **Assumptions register:** Lists every assumption for the user to confirm, change or reject, and records any still open
- **Intent record:** Writes `docs/intent/<ts>-<slug>-intent.md` with the execution boundary, reversibility, a security overlay, a STRIDE threat model and open questions. Dated overrides go in a separate `docs/overrides/<ts>-<slug>-overrides.md`. All files for a change share one simple timestamp prefix, such as `20261207`. Private identifiers are replaced with placeholders. Status moves Draft → Agreed → Implemented → Verified
- **Code brief:** One prompt with context, task, constraints, security and reversibility requirements, ordered steps with checkpoints and a deviation rule, verification mapped to each acceptance criterion, what not to change or run, and what to report back
- **Delivery choice:** Run the brief now in the current session (when it has repo access), stopping at every checkpoint or only on deviations, or copy it as one code block

Use this for: writing a prompt, brief or spec before asking the coding agent to build, fix, refactor or review something. Trigger it with `/code-brief`. It is not for questions about how Claude Code works or how to set it up.

More details in this [LinkedIn article](https://www.linkedin.com/pulse/unspoken-assumptions-ai-driven-development-dave-vasegh-sv0sc 'Unspoken Assumptions in AI-Driven Development').

### Coding and Scripting Guidelines

**Directory:** `coding-scripting-guidelines/`

Light working rules for everyday coding and scripting changes that don't need a full brief: staying in scope, dependencies and versions, evidence-based debugging, meaningful tests and safe scripts. For larger or riskier changes, use `code-brief`.

More details in this [LinkedIn article](https://www.linkedin.com/pulse/simple-guideline-maybe-all-agent-needs-dave-vasegh-0l72c 'Simple guideline, maybe it is all the agent needs').

### Simple Website

**Directory:** `simple-website/`

Build and maintain production-quality static websites using semantic HTML5, modern vanilla CSS, and progressive-enhancement JavaScript. This skill covers:

- **Tier-based scaffolding:** Choose between inline prototypes, minimal sites, standard multi-page sites, or custom configurations
- **Semantic HTML:** Standards-compliant markup with accessibility built-in
- **Modular CSS:** Organized stylesheets with design tokens, responsive layout, and dark mode support
- **Progressive JavaScript:** Enhancements that work without client-side dependencies
- **Responsive design:** Mobile-first approach with content-driven breakpoints
- **Dark mode:** System preference detection with user override and persistence
- **Print-friendly:** Optimized output for printing and reading modes
- **Accessibility:** WCAG-aligned practices, keyboard navigation, and semantic structure

Use this for: landing pages, portfolios, documentation sites, blogs, multi-page static sites, and any framework-free web projects where consistency and maintainability matter.

### Project Manager in DevSecOps Agile

**Directory:** `project-manager-devsecops-agile/`

A practical guide for a project manager delivering software with a DevSecOps team using Scrum, with Kanban practices. It covers:

- **Role boundaries:** What the PM owns, and what stays with the Product Owner, security lead and risk owner
- **Operating rhythm:** Scrum events and Kanban practices, including WIP limits and flow metrics
- **Roadmap:** Outcome-based roadmap in Now, Next and Later horizons, with release gates, security milestones and a change log
- **Definition of Done:** Security items built into every story, with security acceptance criteria for ready stories
- **Risk and security debt:** RAID log and findings register, with risk identification, likelihood × impact scoring, risk appetite, triggers and contingencies, risk acceptance only by a named owner, and escalation triggers
- **Release and change:** A release checklist with approvals recorded
- **Project manifest:** A Markdown template for a one-page summary to share with a senior manager

Use this for: planning, running or reporting on agile delivery in a DevSecOps team. It is generic and not tied to one team or project.

## How to Use

Each skill is self-contained in its own directory with a `SKILL.md` file that describes:

1. **Purpose** — what the skill is for and when to use it
2. **Quick start** — how to begin with different complexity levels
3. **Core principles** — guiding philosophy and best practices
4. **Reference patterns** — templates and examples
5. **Quality gates** — checklists to ensure work meets standards

## Contributors & Acknowledgements

Special thanks to [Ross Murray](https://github.com/rossmurr4y-shine) for helping test the agent skills and sharing ideas and suggestions along the way.