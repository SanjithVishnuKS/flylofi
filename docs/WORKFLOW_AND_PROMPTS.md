# Workflow, Prompts & Checklists

## Copy-and-Use AI Prompts

### 01 / Turn an idea into documentation
> Read the existing repository and relevant docs. My idea: [idea]. My users: [users]. Constraints: [constraints]. Draft a PRD with MVP scope, non-goals, user stories, acceptance criteria, and edge cases. Mark assumptions and unresolved decisions explicitly. Do not choose a new stack or implement code yet.

### 02 / Implement one feature
> Implement [feature] using [relevant documents]. Inspect existing code first. Identify affected files and a concise plan. Reuse current patterns. Respect scope and permissions. Verify the acceptance criteria, run the applicable checks, and update docs when behavior changes. Report what changed, what you tested, and any unresolved limitations.

### 03 / Fix a bug
> Observed behavior: [what happens]. Expected behavior: [what should happen]. Reproduction steps: [steps]. Inspect the affected flow and determine the root cause. Make a focused fix. Verify the reproduction no longer fails and check adjacent behavior. Do not rewrite unrelated features.

### 04 / Review before release
> Review the changed files against the PRD, architecture, API contracts, and security rules. Check permissions, validation, failure states, and data migrations. Report concrete findings with impact and file locations. Separate verified issues from questions. Do not claim checks passed unless they were run.

---

## Build, Validate, Maintain Checklists

### Before Implementation
- [ ] Product problem and target user are clear
- [ ] MVP and non-goals are written
- [ ] Critical flows include loading, empty, success, and error states
- [ ] Architecture, storage model, and Worker contracts agree
- [ ] Security and ownership rules are explicit
- [ ] Agent instructions point to the correct documents

### During Implementation
- Build one coherent feature at a time.
- Give the agent file references and acceptance criteria.
- Resolve meaningful conflicts rather than silently choosing a new requirement.
- Review destructive changes before running them.
- Keep secrets out of prompts, repositories, screenshots, and logs.

### Before Delivery
- [ ] Applicable tests, lint, type checks, and APK build completed
- [ ] Critical user journeys manually/CDP verified where needed
- [ ] Permissions, invalid inputs, and failures checked
- [ ] Changed files reviewed for unintended edits
- [ ] Docs reflect the implemented behavior
- [ ] Unrun checks and remaining limitations recorded
