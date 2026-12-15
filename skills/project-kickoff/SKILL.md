---
name: project-kickoff
description: Initialize or repair a shared Maple initiative in Grok Build Projects. Use for collaborative kickoff, ENG and JPD intake, repository confirmation, per-person access checks, environment and optional preview readiness, reviewable context, working agreements and initial investigation tasks. Stop before executing discovery or accepting the Step 1 brief.
---
# Project kickoff

Optimize for a 30-minute collaborative working session. Establish readiness for shared investigation, not a finished brief or solution. Reuse existing artifacts and environments; rerun without destructive changes. Read [setup conventions](references/setup.md) and [Grok Build guidance](references/grok-build.md). Use [Maple's process](references/solution-design-process.md) as process guidance, never as initiative evidence. Reuse shared jira-ticket-start and maple-guardrails capabilities if available and compatible; do not run feature implementation steps.

## 1. Collect inputs
- Ask for the ENG ticket key or URL if missing; also collect initiative name and JPD link. Retrieve existing details from approved sources before asking. If unavailable, ask for source content and record the gap.
- Collect named PM, Designer, Engineering representative, initiative owner, other contributors and responsibilities; relevant brief/research, stakeholder links, prioritization and known guardrails.
- Inspect ticket and repo metadata read-only, propose relevant repositories with reasons, and explicitly confirm the repository set with the user or Engineering before connecting, cloning or configuring. Confirm approved base branches/environment. Do not infer approval from existing connections.
- Ask whether a working preview is needed now; agree depth based on initiative uncertainty, scope and risk. Record explicit deferral if not required. Ask missing inputs together, not a long interview; leave nonessential gaps pending.

## 2. Create and connect the Project
- Use or create the native shared Grok Build Project, invite named contributors and link it on the JPD initiative with authorization. If tools cannot perform these actions, guide the responsible person and record pending checks. Never claim completion from a proposed action.
- Each collaborator must independently open the Project, read a current shared file and contribute through their own coordinator chat. Verify shared task visibility separately.
- For each person, check required integrations and private repository permissions via a minimal approved read in their actual session. Connected GitHub or MCP is not evidence of access to a specific repo or source. Check coordinator and worker access separately when required. Record person, source/repo, result, date and evidence; route gaps to owners.

## 3. Verify working environment
- Select approved shared/cloud environment; verify agents can inspect confirmed systems. Engineering confirms dependencies, branch/commit, configuration, how to start/restart the experience, repository rules, architecture and design-system references. Use approved synthetic/test data and existing setup instructions.
- If preview required, start existing app or approved sandbox when authorized; record URL, route, fixture, version, environment and owner. Every collaborator must independently open and use the running app (e.g. navigate target route with approved test fixture). Desktop/Try Live access, a screenshot or successful build is not proof. If any collaborator cannot use it, mark required preview blocked; if not needed, record agreed deferral. Never expose ports publicly or bypass authentication.

## 4. Seed reviewable shared context
- Create or reuse initiative-index.md linking canonical artifacts, source locations, readiness report and working version (or deferred status). Create or reuse a single initiative brief from Maple's existing template; if unavailable, use minimal fallback in setup.md and flag it. Include prioritization, problem, desired outcomes, guardrails, sources, stakeholders and open questions. Do not finalize requirements.
- Create research, system-context, decisions and open-questions files as needed. Preserve authored files; copy [roles template](assets/roles.md) if no equivalent and supplement with named assignments. Separate process instructions from initiative facts. Label verified findings, source-reported claims, assumptions and proposals; cite sources and dates, flag gaps.
- Assign a human to review actual generated files for accuracy, scope and source separation. Record reviewer and status; draft is not accepted brief. Do not treat chat summaries as review evidence.

## 5. Establish working agreements
- Agree canonical home for each artifact; link Git, Jira, JPD or external docs instead of competing editable copies. Use native Project context and tasks where available. Agree how Grok Build tasks (called Cursor tasks in the process guide) map to Jira, and where significant changes and accepted decisions are logged.
- Agree how contributors claim work, coordinate concurrent edits, hand off, notify each other and acknowledge receipt. Test notification delivery with consent or use an agreed fallback; do not assume assignments or @mentions notify anyone. Name human reviewer for each agent contribution. Engineering confirms branch/worktree and review boundaries.
- Keep native preferences concise and link project instructions. Humans decide sources of truth, permissions and approvals. Do not grant scopes, store credentials/PHI or bypass safeguards.

## 6. Queue next activities
Create or propose three bounded native tasks, not discovery results: Design current-experience investigation; Engineering current-system investigation; PM brief development with squad. Use the task template in setup.md. Confirm named owner, output location, sources, review criteria and human reviewer. Link Jira rather than duplicate its backlog; record access/evidence blockers and next action. Do not execute discovery or implement feature behaviour during kickoff.

## 7. Save kickoff report
Save/update setup/readiness.md using the template in setup.md; link from index. Summarize completed checks, links, owners, blockers, open questions and next activities. Status per check: verified / unverified / blocked / not needed. Mark required unmet access or evidence as blockers, with owner and next action. Explicitly state ready for shared investigation: yes/no, with rationale; optional or later-stage gaps need not block. A required preview failure blocks preview/build readiness and blocks shared investigation if required for that investigation. Never mark ready if essential shared access, relevant source/repo access, human review of seed context or working agreements are missing. State Step 1 brief review separately as pending unless actual leadership acceptance is evidenced. Do not equate kickoff readiness with brief approval, solution approval or production readiness.

Automation boundary: create structure, gather links, prompt checks, queue authorized tasks and record results. People confirm permissions, validate findings, decide canonical sources and accept the brief. Use short manual instructions when native actions are unavailable. Keep independent setup moving despite blockers; stop at the kickoff report.
