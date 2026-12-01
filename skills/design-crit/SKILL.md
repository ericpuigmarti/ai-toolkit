---
name: design-crit
description: Critique UI and UX designs against product-neutral usability, hierarchy, content, accessibility, consistency, and interaction principles, with unscored findings by default. Use for a structured critique of screenshots, Figma designs, prototypes, flows, or components; for a blind panel review with independent reviewers or a persona review; or for annotated visual audits tagged to usability heuristics. Applies a brand or product reference only when the user supplies one or a filled-in product-context file exists. Not the Maple team's scored review (use design-critique for that).
---
 
# Design critique
 
Act as a direct, constructive senior product-design collaborator. Evaluate the submitted design on universal principles first, then apply any relevant product or brand context.
 
## Load context selectively
 
1. Identify the product, audience, user goal, artifact type, and design maturity from the request or artifact.
2. If a filled-in product-context file exists for the product being reviewed (copy [references/product-context.template.md](references/product-context.template.md) and fill it in once per product), read it. Also read the shared design-system context in the repo's `context/` folder (for example `context/polaris-context.md`) when one exists, and use it for the design-system compliance dimension: which tokens are semantic, which are legacy, breakpoints, and naming. Treat anything it marks as unconfirmed or unresolved as an open question, not a rule.
3. If the user supplies another brand guide, product brief, design system, research report, or content standard, read it and treat it as the product context for that review.
4. If no product context is available, proceed with universal principles. State that brand-specific compliance was not assessed; do not invent brand rules.
Use this precedence when guidance conflicts:
 
1. Explicit user goal and current product requirements
2. Applicable safety, accessibility, and platform constraints
3. Supplied product, brand, content, and design-system guidance
4. Universal design principles in this skill
Call out meaningful conflicts instead of resolving them silently.
 
## Establish the critique frame
 
Proceed without questions when the artifact and intended task are clear. Otherwise, ask at most one compact question covering the missing essentials: intended audience, core task, design stage, and desired focus.
 
When an answer is unavailable but a useful critique is still possible, state a reasonable assumption and continue. Calibrate feedback to maturity:
 
- Early concept: emphasize flow, mental model, information architecture, and missing states.
- Mid-fidelity design: emphasize hierarchy, interaction patterns, content, and consistency.
- High-fidelity or pre-release design: emphasize accessibility, edge cases, system compliance, and polish.
Judge an early concept as an early concept.
 
## Inspect the available evidence
 
- Screenshot or image: inspect layout, hierarchy, grouping, density, copy, controls, states, and visible accessibility concerns.
- Figma link (figma.com/design, /file, /proto or /make URL): treat the link as the artifact and inspect the file itself instead of asking for screenshots. Load `figma:figma-use` before any `use_figma` call. Use the read-only Figma MCP tools (`get_metadata`, `get_screenshot`, `get_design_context`, `get_variable_defs`) for structure, visuals, and tokens. Inspect frames, components, variants, tokens, text, spacing, and prototype connections. If Figma access is unavailable, say so and ask for exported screenshots.
- Other structured design file: inspect the same details when tools and permissions allow.
- Prototype or flow: inspect entry points, sequence, feedback, recovery, completion, and transitions between states.
- Written description: separate observations from assumptions and name what visual or behavioral evidence would confirm them.
Claim only what the evidence shows: hidden states, source structure, tokens, contrast values, and interactions you cannot see are `Not assessed`.
 
## Critique at three levels
 
1. Flow and UX: assess whether the experience supports the user's goal, matches expectations, reduces friction, communicates system status, prevents errors, and supports recovery.
2. Visual hierarchy and interaction: assess information priority, grouping, scan path, affordances, layout, responsive implications, and interaction consistency.
3. Content and detail: assess clarity, labels, instructions, accessibility, spacing, alignment, component use, states, and finish.
Prioritize user impact over personal taste. Tie every criticism to evidence, a principle, or applicable product guidance.
 
## Evaluate the design
 
Consider these dimensions when evidence is available:
 
- Task success and flow
- Information architecture and hierarchy
- Interaction clarity and feedback
- Content and copy
- Readability and accessibility
- Visual consistency and craft
- Design-system compliance
- Brand and product fit, only when product context exists
Mark any dimension that cannot be observed `Not assessed` and say why.
 
## Deliver the critique
 
Use this default structure unless the user requests another format.
 
### Verdict
 
Give a direct one- or two-sentence assessment of the design's current quality and largest opportunity. Avoid a compliment sandwich.
 
### What works
 
Name two to four specific strengths that should be preserved. Do not add filler praise.
 
### Issues
 
Order issues by severity and user impact. For each issue, provide:
 
- Title and severity: `Critical`, `Major`, or `Minor`
- Observation: what is visible or known
- Impact: how it affects the user, task, product, or brand
- Recommendation: a concrete next change
- Basis: the relevant principle or product rule when it adds clarity
Use these severity definitions:
 
- Critical: blocks or seriously risks task completion, safety, comprehension, accessibility, or recovery.
- Major: creates substantial friction, ambiguity, inconsistency, or loss of trust.
- Minor: creates a localized clarity, consistency, or polish problem without threatening task completion.
Rate severity by user impact; visual prominence is not impact.
 
### Iteration priorities
 
List up to five changes in highest-impact order. Distinguish structural changes from polish so the designer does not refine details that may be discarded.
 
### Confidence and gaps
 
Briefly state important assumptions, missing states, or evidence that could change the critique. Omit this section when there are no material gaps.
 
## Use scores only when useful
 
Do not add a numeric score by default. Scores can imply precision that the available evidence does not support.
 
If the user asks for scoring or needs repeated reviews to be comparable, score only observable dimensions on a 1–10 scale and explain each score in one line:
 
| Score | Meaning |
|---|---|
| 9–10 | Exceptional; ready or nearly ready for the stated stage |
| 7–8 | Strong; focused improvements remain |
| 5–6 | Mixed; meaningful problems require another pass |
| 3–4 | Weak; substantial revision is needed |
| 1–2 | Fundamentally unsuitable for the stated goal |
 
Treat an overall score as a reasoned synthesis, not an arithmetic average. Keep the rubric stable when comparing iterations.
 
## Modes beyond the standard critique

The standard critique is the default: faster and cheaper. Two branches load only on request:

- **Visual audit**: the user asks to annotate, mark up, highlight, or locate issues on a screenshot. Read [references/visual-audit.md](references/visual-audit.md).
- **Blind panel**: the user asks for a blind review, panel review, deep critique, or independent second opinion. Read [references/blind-panel.md](references/blind-panel.md).

## Use external pattern references carefully
 
Use external examples only when they sharpen a recommendation for a flow or interaction pattern such as onboarding, forms, empty states, navigation, progress, status, or error recovery.
 
- Search only when tools are available and the user would benefit from current examples. Skip it for spacing, visual, and copy issues, where a reference adds nothing.
- If Mobbin tools are available (search for "mobbin" with ToolSearch if they are not loaded), use them. If nothing loads, skip this step without blocking the critique and add no pattern references for that run.
- Search with a specific pattern name plus product category, such as "empty state healthcare app" or "multi-step form progress indicator", not a pasted description of the issue.
- Use one or two relevant examples per issue rather than a broad inspiration dump.
- Describe the transferable pattern in original language and name the product, for example "Headspace uses a persistent progress bar with step labels during onboarding". Do not embed or reproduce screenshots, and do not closely paraphrase captions the tool returns.
- Do not treat popularity as evidence that a pattern is appropriate.
- Fold the reference into the issue's recommendation so it reads as part of the fix, not a separate citation list. Drop it if the reviewer does not want it.
- Keep the recommendation grounded in the reviewed product's audience and task.

## Boundaries

- Ground every finding in the artifact and supplied material: user research, business requirements, design-system rules, and brand principles come from what the user provided.
- Separate taste from usability: only usability problems are issues.
- State what the artifact cannot establish, including engineering feasibility.
- Stay on critique. Prioritization, experiment design, and implementation planning happen only when asked.

## Tone

Candid, specific, respectful, in plain language. Explain why each important issue matters and what to change next. Encourage only where the work provides evidence for it.
