# The New *Process* and How It Will Work

The team (PM, Design and Engineering) build context together in one shared, collaborative workspace and guides agents to align on the brief, establish the solution direction, then implement and launch.

Agents are better at writing code, building architecture, writing requirements and building designs given the right context, outcomes and guidance.

# Working together

Building with AI agents makes shared context even more important. The quality of what we build depends on the problems, constraints and decisions those agents understand.

By a shared project, we mean more than a Google Drive folder or Confluence space where we store documents. It’s a shared workspace where PM, Design and Eng actively build together, with agents, on the same evolving solution. The team contributes context, tries ideas, gives feedback and makes changes where the work is happening. As agents help us move faster, that ongoing collaboration is key to turning speed into a better product.

As amazing tools emerge for this way of working, we may change the tool. The core capabilities will likely be similar across them. What matters most is building the habit of working together in a shared project, with shared context and agents. The software will evolve; how we collaborate is what we’re establishing.

We’re going to start using ~~Cursor~~ Grok Build for this, specifically a shared Project that the team joins. [Cursor’s multiplayer model](https://cursor.com/blog/projects-multiplayer) gives each person their own chat and coordinator, with common Project context and task visibility. Persist important findings and decisions in shared files so the next person or agent can use them.

# Who does, and owns what?

* In Q1, PM defines, Engineering builds, Design contributes and reviews.  
* Any trained contributor can investigate, propose requirements, create a working version or improve it. The role labels identify who ensures the work is good enough. They don’t reserve the activity for that role.  
* Engineering can establish the environment and review code without being the only people who can create or change a working version.

# Applying the activities proportionately

The depth of each step should reflect the initiative’s scope, uncertainty and risk. A small, well-understood improvement may move through the steps quickly with lightweight artifacts and asynchronous reviews. A complex initiative may need several investigations and working versions. The trifecta agrees on the depth needed and revisits it as the team learns. Existing evidence and artifacts should be reused.

Prioritization provides the starting rationale for an initiative. If investigation reveals that the problem, expected value or feasibility is materially different, the squad should recommend reframing, pausing or stopping the work.

# How do we ***re***think about scope

We should keep scope focused on the widget we’re building and solution it end to end. That includes the detailed behaviours, edge cases, operational handoffs and impacts across our 4 Ps. From the beginning, we should be able to show each stakeholder how it affects them and how they’ll work with it.

Keeping scope focused means avoiding additional widgets or expanding into a different problem. It doesn’t mean leaving necessary parts of the chosen widget for a follow-up. For requiring providers to join video calls, that includes handling genuine technical failures, providers taking unusual actions to avoid joining, and how those cases are identified and managed by Operations. Those are part of making the requirement work end-to-end.

# The Steps

Step 1: Initiative Brief (The Why)

Prioritization has already established that this initiative is worth pursuing. This step builds a shared understanding of the problem: what is happening, why it matters, and what solving it would achieve. It also makes the guardrails explicit so the trifecta and squad understand the constraints, requirements and boundaries they need to work within. We’re ready to move forward when we can clearly articulate the problem, the desired outcomes and those guardrails.

### Activities

1. **PM: Create and share the Cursor Project.** Create a Project from the left-hand navigation and name it after the initiative. With Engineering, select the relevant repository and working environment. Invite the Designer, Engineering representative and other squad contributors. Put the Project link on the JPD initiative. Ask each person to join and confirm they can read the shared context and contribute through their own Project chat.  
2. **Engineering: Make the project usable.** Confirm the team’s Cursor setup supports shared Projects and resolve repository or environment access with the relevant administrator. Configure the repos, dependencies and preview environment needed for the initiative. Verify the agent can inspect the relevant systems. Record how to run the experience and checks, and point to the existing architecture standards, AGENTS.md, repo rules and design-system implementation. Use Maple’s approved environment and data access.  
3. **PM: Seed the shared context.** Ask the coordinator to create an initiative index and an initiative brief from the standard template (we will look to automate as much of the admin work here as possible). Add the prioritization context, desired outcomes, known guardrails, source links and stakeholder list. Start a decisions log and an open-questions list. Ask the agent to read these before starting tasks, distinguish evidence from assumptions, and save useful findings with a source and date. Review the files rather than relying on the chat summary.  
4. **Designer: Investigate the current experience.** Use a chat inside the Project to ask the agent to map today’s workflow and synthesize available research. Add source material the agent can access, such as research notes. Validate the synthesis against the evidence. Save findings, unmet needs and uncertainties in shared context, covering patient, provider and internal workflows where relevant.  
5. **Engineering: Investigate the current system.** Ask the agent to trace the workflow through the relevant repos and document dependencies, technical constraints and unknowns with code references. Review its findings and correct assumptions about how the system works. Save the result in shared context so the PM and Designer can use it when framing the problem.  
6. **PM: Develop the brief with the squad.** Bring stakeholder feedback, business requirements and partner constraints into the Project. Ask the agent to synthesize these alongside Design and Engineering findings into the brief. Work with the squad to make the problem, outcomes for the 4 Ps, measures of success, and hard or negotiable guardrails explicit. Check that the brief reflects the evidence and names unresolved questions.  
7. **PM: Lead the brief review.** Have the Designer review the user problem and Engineering review the system context and constraints. Engage impacted stakeholders to resolve important gaps, then bring the brief to Product and Engineering leadership. Record the decision, conditions and follow-up work in the Project. Update the brief and mark its review status clearly.

### Shared workspace practices

Use the Project’s shared context for the living initiative documents. Keep code and versioned repo instructions in Git. Shared Project context and a Git branch serve different purposes: sharing context does not merge code changes. If an artifact needs to live in Git, keep that as its canonical version and link to it from the Project index. Avoid maintaining two editable copies.

Engineering keeps repo rules short and points to canonical examples, following [Cursor’s agent guidance](https://cursor.com/blog/agent-best-practices). PM records initiative-specific working agreements in shared context. Use the standard Maple skills where available and log missing capabilities for improvement.

Suggested files in shared context: initiative-index.md, brief.md, research.md, system-context.md and decisions.md. The index links to the current artifacts, open questions and working version. These names are a proposed Maple convention. Add the feature-spec and rollout templates when those activities begin.

### Artifacts

Artifacts: initiative brief, supporting research and system context, decisions and open questions, all accessible from the Project index. Each formal artifact uses its standard template.

### Exit Criteria

Ready to move forward: the squad can explain the problem, outcomes and guardrails. Product and Engineering leadership confirm the problem, intended outcomes and guardrails. PM records that alignment in the Project.

Step 2: Solution direction (The What)

The trifecta names an initiative owner at the start of the work. This can be someone from PM, Design or Engineering, based on the initiative’s needs, and ownership can change as the work progresses. The owner keeps the initiative moving, coordinates contributions, ensures decisions get resolved and keeps the brief, spec and working version consistent.

Product decisions remain accountable to PM, experience decisions to Design, and technical decisions to Engineering. Cross-discipline trade-offs are resolved by the trifecta, with unresolved disagreements escalated to the named Product and Engineering leaders. The owner ensures decisions are recorded and acted on.

For each agent-generated contribution, name the person responsible for reviewing and accepting it. That person remains accountable for its quality.

The owner coordinates contributions and keeps the feature spec and working version aligned. PM, Design and Engineering continue contributing directly through their own Project chats. Cursor generates the working code and designs using that shared context.

### Activities 2A: Broad, end-to-end direction

1. **Initiative owner: Plan the exploration.** Ask the coordinator to read the reviewed brief and supporting context, identify plausible approaches and outline the work needed to compare them. Review the plan with the trifecta before building. Give agents bounded tasks with a clear output and review criteria. Start the feature spec from its template and identify the assumptions the working version needs to test.  
2. **PM: Make product choices explicit.** Evaluate the approaches against the intended outcomes, stakeholder needs and guardrails. Record trade-offs and an initial rollout approach in shared context. Assess scope using value and speed across the 4 Ps. Explain why something belongs in the solution or why the team proposes leaving it out.  
3. **Engineering: Build the broad working version.** Guide Cursor to create the whole journey at enough fidelity to judge the direction. Include relevant patient, provider, partner and admin workflows, including where staff intervene. Engineering establishes the build branch and preview. Label mocked data, integrations and behaviours so reviewers understand what they are seeing. Share the preview and exact version in the Project index.  
4. **Designer: Review the whole experience.** Walk through the working version and assess the flow against the research and user needs. Add screenshots, observations and proposed changes to shared context. The agent should use existing Maple design-system components by default. Review the generated experience directly and explain the intended behaviour when the result misses the need.  
5. **Engineering: Assess feasibility.** Check that the proposed experience fits the existing Maple architecture and known system constraints. If the feature is complex enough to require designing a new architecture/system design, work with the agent to create one by providing system constraints.  Investigate uncertain dependencies and capture implications for performance, security, delivery and rollout. Bring specialist input in early when it could change the direction.  
6. **PM: Bring the direction for review.** PM frames the recommendation, alternatives, outcomes and trade-offs. The owner demonstrates the end-to-end working version with Engineering explaining technical implications. Product and Engineering leadership review the direction and continued investment. Record their decision against the reviewed spec and version, then incorporate the feedback.

### Activities 2B: Detailed end-to-end pressure testing

1. **PM: Define the expected behaviour.** Work through business rules, eligibility, permissions, partner needs and operational handoffs. Develop acceptance criteria and the measurement and rollout requirements in the feature spec. Confirm important assumptions with stakeholders and record the rationale behind scope changes.  
2. **PM, Eng and Designer: Test the experience beyond the main flow.** Use the working version to test empty, error and loading states, accessibility, content and unusual journeys. Bring in user research or usability testing where uncertainty warrants it. Capture the scenario, observed problem and expected behaviour so an agent can act on the feedback.  
3. **Engineering: Test system and operational edge cases.** Investigate data behaviour, integration failures, performance, security and recovery paths. Cover admin visibility and manual interventions. Turn the agreed behaviour into technical requirements and appropriate checks. Update the shared system context when the investigation changes what the team knows.  
4. **Initiative owner: Consolidate and close the gaps.** Have Cursor update the working version and spec from the accepted findings. Share each iteration with the trifecta and ask the relevant contributor to check the result. Keep unresolved questions visible. Bring material changes to the brief, guardrails or supported direction back to the relevant stakeholders and leaders.

### How contributions become changes

Before starting, each contributor checks the Project tasks and current files, then states what they will investigate or edit. Use separate tasks and files or sections for independent work. Coordinate changes to the same shared file, and re-read it before updating it. The initiative owner coordinates edits to the current working version so competing agents do not overwrite each other’s changes.

For parallel code changes, Engineering assigns separate branches or [worktrees](https://cursor.com/docs/configuration/worktrees) and reviews how they will integrate. The owner keeps one named version as the current review target. Contributors can propose or make agreed changes directly; they do not need to queue every finding behind the owner. Shared context still needs deliberate ownership and review.

A contribution should identify the source, finding, affected workflow and proposed change. For example, the Designer asks their coordinator: “Save these research findings in shared context, link the affected booking scenario, and propose an update to the spec. Flag the change for the initiative owner to incorporate into the current working version.”

### Artifacts

Artifacts: end-to-end working version, feature spec, decision rationale and rollout approach, linked from the Project index. PM maintains the product requirements; the initiative owner ensures the spec and working version stay consistent. Engineering maintains the code version and preview instructions.

### Exit Criteria

Ready to implement: Product and Engineering leadership confirm the proposed direction, scope and continued investment. Escalation is needed when new evidence materially changes the outcomes, agreed scope, investment or guardrails, or when the trifecta cannot resolve a disagreement. Name the relevant leadership reviewers and agree on review timing at the start of the initiative.

Step 3: Implementation and launch (The Polish)

The squad takes the supported direction to production quality in the same Project. It can build on the working version or use fresh code. The brief, feature spec and decisions remain the context for implementation.

A working version provides evidence about the proposed solution. Its readiness for production must be assessed separately. During Step 2, Engineering identifies which parts are mocked, which could be reused and which are likely to require replacement, and makes the delivery implications visible.

Before implementation, Engineering recommends whether to extend, selectively reuse or replace the working code. The trifecta considers the impact on experience, scope and timing. Step 2B resolves enough uncertainty to support the next implementation decision; further learning and refinement continue during delivery. Production changes follow Maple’s existing engineering and release standards.

### Activities

1. **Engineering: Plan and implement.** Ask the agent to read the current spec, decisions and repo standards before proposing an implementation plan. For complex work, compare technical approaches and arrange the required staff-engineer or specialist reviews. Implement in reviewable changes, resolving integration and migration requirements. Link the technical plan, code changes and checks from the Project.  
2. **Designer: Refine and verify the experience.** Review running builds for UX, UI, copy, accessibility and design-system quality. Record actionable issues against the relevant flow or state. Work with the owner and Engineering to guide Cursor’s changes, then verify that the build meets the intended standard.  
3. **PM: Validate behaviour and outcomes.** Run acceptance scenarios with the Designer and Engineering, involving stakeholders whose workflows change. Confirm the experience meets the brief and agreed requirements. Define the outcome measures with Data where needed; Engineering implements and verifies the tracking before release. Resolve findings in the shared Project.  
4. **Engineering: Prepare the code for release.** Review agent-generated diffs, complete testing and code review and address security, reliability and maintainability concerns. Keep PRs linked to their requirements and test evidence. Have authorized people perform merges, deployments and migrations through the existing delivery process. Agents prepare the work and checks.  
5. **PM: Coordinate rollout and enablement.** Finalize the rollout plan with Engineering and impacted teams. Capture who gets access, release sequencing, configuration, training, communications and readiness actions in the rollout artifact. Engineering owns technical release readiness. PM owns the rollout decision with stakeholder input; Marketing owns communications where required.  
6. **PM and Engineering: Monitor and learn.** PM evaluates the intended outcomes and stakeholder feedback. Engineering monitors technical health and investigates failures. Designer reviews experience issues and recurring usability gaps. Add findings to shared context, assign follow-up work and update the feature spec to reflect what launched. Keep the Project useful for the next iteration.

### Artifacts

Artifacts: production-ready experience, current feature spec, PRs and test evidence, technical design where needed, rollout plan, enablement materials and outcome monitoring. Use the relevant templates and link to existing systems rather than duplicating their contents.

### Exit Criteria

Ready to launch: Engineering confirms functional and technical quality, Designer confirms experience quality, and PM confirms acceptance, rollout preparation and measurement readiness. Complete the applicable specialist and operational reviews. The person performing or reviewing agent work remains accountable for the quality.

# FAQs (What should we answer for you?)

| What improves, and how will we know? | Shorter delivery times, fewer handoffs and less rework, measured alongside product and release quality. |
| :---- | :---- |
| What does this process replace? | “Taking work away”, 50% and 99% reviews, Poster artifacts, Solution design artifact, Solution Design reviews, Figma, Loveable, and probably a lot more. |
| How do we maintain clinical and operational quality? | Named reviewers, explicit readiness conditions and accountable humans accepting the work. |
| Do we have to work together all day? | We expect asynchronous contributions, joint working sessions with timely feedback. |
| Who decides when our agents produce conflicting answers? | A human decision owner and a way to distinguish *proposals* from *accepted decisions*. |
| What training and help will we get? | Protected learning time, usable templates, working environments and named support owners. |

