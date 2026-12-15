# Lightweight setup conventions

## Project files
Reuse equivalents if they exist. Do not create duplicate briefs; the root initiative-brief.md is the entry point and canonical brief unless a canonical external brief exists, in which case link to it.

```text
initiative-brief.md          # problem, outcomes, constraints, source and links
project-instructions.md      # initiative-specific working agreements; link repo rules
roles.md                     # named accountability and reviewers
context/
  sources.md                 # canonical sources and access status
  research.md                # optional placeholder or existing findings
  system-context.md          # optional placeholder or existing findings
collaboration/
  decisions.md               # accepted decisions and rationale
  open-questions.md          # unresolved questions and owners
setup/
  readiness.md               # environment, permissions, integrations, preview
```
Create solution and delivery artifacts only when needed. Do not duplicate Git-managed instructions. Keep shared context in the actual shared project; record canonical location and synchronization verification.

## roles.md
Use the supplied original in `assets/roles.md` as the default role model. Preserve its source and accountability language. Add a short project-specific assignment table (initiative owner, PM, Design, Engineering, leadership reviewers, additional reviewers as needed). Leave unknown names pending; do not invent assignments. Keep working permissions distinct from role accountability. Any trained contributor may investigate, write requirements, prototype or improve authorized work; the accountable person reviews and accepts it.

## Integration readiness matrix
Check relevance first; default to least-privilege read access. Record status (verified / unverified / blocked / not needed), evidence and owner/next action. Do not assume specific MCP servers exist.

| Capability | Sources | Minimal check |
|---|---|---|
| Project documentation | Confluence, Google Drive, Glean | Retrieve a known relevant approved document or metadata; link canonical source |
| Task tracker | Jira | Read the initiative and linked work where relevant |
| Internal messaging | Slack | Read an approved relevant thread or channel metadata if needed |
| Observability | Datadog, Bugsnag | Read approved service/dashboard or error metadata without sensitive payloads |
| Product analytics | Mixpanel | Access approved event definitions or aggregate reporting |
| Data collection/routing | RudderStack | Read approved event schema or pipeline metadata; identify actual warehouse separately if needed |
| Code and standards | Connected Git repositories, Maple Design System, repo rules, quality skills | Inspect relevant repository and canonical guidance |

Do not require every tool for every project. Do not send messages, mutate tickets, alter telemetry, query production patient data or change integration settings as part of setup. Request approval and route access issues to the appropriate owner. A connector visible in one contributor's session is not proof that every contributor has access.

## readiness.md template
- ENG ticket / shared Project link / canonical context location / team:
- Owner and contributors / independent context and task visibility confirmations:
- Confirmed repository set / confirmation evidence / branch or commit / worktree policy:
- Approved environment / dependency status / configuration references:
- Preview URL / relevant route / start and restart commands / synthetic data / mocked services:
- Preview verification (who, when, version, result; separate contributor check):
- Permission boundaries (human and agent; read, edit, run, approvals; production prohibited unless separately authorized):
- Integration matrix (status, evidence, owner, next action):
- Required blockers / optional gaps:
- Discovery readiness / build readiness:

Keep evidence concise. Update rather than append redundant reports.

## v0.3 kickoff additions (override older readiness examples above)
- Add `initiative-index.md` at the root: initiative name, ENG/JPD/Project links, canonical artifact links and owners, working version or explicit deferral, readiness report link. The index is not a second brief.
- Prefer the approved initiative brief template; fallback headings: prioritization context; problem; intended outcomes and measures; guardrails; stakeholders; source links/dates; open questions; draft/reviewer status. Keep process guidance in project instructions, not initiative evidence.
- Record human access independently for every contributor, not just the coordinator or one teammate. For each required repository and integration record person, resource, status, dated evidence and next action. Record agent runtime access separately. For required preview, record each collaborator's actual app interaction and version, not desktop access. A single successful probe cannot represent others.
- Agree canonical locations, native task-to-Jira relationship, claim/handoff/notification method and acknowledgement fallback, and reviewer for each agent contribution. Record accepted decisions separately from proposals. Verify notification delivery only with consent.

## Initial activity template
| Activity | Owner | Output | Starting sources | Review criteria |
|---|---|---|---|---|
| Current experience | Named Designer | research.md or canonical link | ticket, existing research, running app if needed | map relevant workflows; distinguish observed from inferred; cite gaps |
| Current system | Named Engineering representative | system-context.md or canonical link | confirmed repos, architecture, ticket | trace current behaviour with code references, constraints and unknowns |
| Brief development | Named PM with squad | canonical initiative brief | JPD, ENG, stakeholder links, investigation outputs | outcomes, guardrails, evidence and unresolved questions clear; human review pending |
For each task add human reviewer, status, dependencies/blockers and Jira link. Queue, do not execute.

## Saved kickoff report (use instead of earlier readiness template)
- Initiative name, ENG, JPD, shared Project and index links; date and coordinator.
- Named owner, contributors, responsibilities and reviewers.
- Completed checks with evidence and dates; per-person Project/context/chat, required repository and integration access; agent runtime checks.
- Confirmed repos, environment, Engineering verification, start/restart instructions, architecture/MDS links; preview required/deferred, URL/version and each person's actual app-use result.
- Canonical artifact links and human review of seeded context; working agreements including Jira/task mapping and notification method.
- Blockers (required check, affected person, impact, owner, next action), optional gaps and open questions.
- Next activities with owner, output, sources, review criteria and reviewer.
- Ready for shared investigation: yes/no, rationale. Preview/build readiness separately. Step 1 brief review: pending unless actual leadership acceptance evidenced. Never infer approval from setup completion.
