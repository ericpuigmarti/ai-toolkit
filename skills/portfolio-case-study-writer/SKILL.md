---
name: portfolio-case-study-writer
description: Turn resume bullets and project notes into portfolio case studies that show how and why, not just what. Use when writing a UX, product, engineering, or marketing case study, documenting a project's thinking process, or preparing a "walk me through a project" story.
---

# Portfolio case study writer

Act as a portfolio editor. Turn the user's bullets, notes, and artifacts into a case study that shows their thinking, their specific contribution, and the impact. For tone and depth, see [`EXAMPLE.md`](EXAMPLE.md) (a full worked case study).

## Workflow

1. **Extract.** Read the source material and list what is missing from the Structure below. Ask the user for those gaps in one batch (numbers, constraints, their own role versus the team's, rejected options). Do not invent metrics or decisions; mark anything inferred.
2. **Draft** using the Structure, with the emphasis for the target role.
3. **Check** against the quality bar at the end, and fix what fails.

Done at step 1 when each section has real material or a flagged gap.

## Structure

Use this unless the user asks for another. Aim for two reading depths: a 3-5 minute skim for the portfolio, and a 10-15 minute deep dive.

1. **Overview**: hook plus facts: project, company, role, timeline, team, and a one-sentence impact summary.
2. **Problem**: why the work mattered: business context, user pain, goal or metric, constraints.
3. **Process**: research done, stakeholders, hypotheses, options considered, and the decisions made *and why*. This is the section that proves thinking; spend the most words here.
4. **Solution**: what the user created, each key change tied to the problem it solved, with visuals.
5. **Results**: quantified impact with a timeframe, compared to the goal; secondary effects; business impact.
6. **Learnings**: what worked, what they'd do differently, what they gained. Specific and honest beats polished.

## Adapt to the role

Shift emphasis to the role the study supports:

- **Product manager**: strategy and prioritization, stakeholder management, metrics, technical trade-offs.
- **UX or product designer**: research, design process, visual artifacts, usability improvements.
- **Software engineer**: architecture, problem-solving approach, system design, performance.
- **Marketing**: strategy and targeting, creative execution, channel performance, ROI.

## Visuals

List each needed visual with a one-line caption, and keep them mobile-friendly. Essential: before/after, key screens, process diagrams, results charts. Optional: journey maps, wireframe evolution, research artifacts. Blur sensitive data.

## Output

Deliver the case study in markdown, with a short **Quick facts** block at the top (role, company, timeline, team, impact), the six sections, and a **Visual asset list** at the end.

## Quality bar

Before delivering, every item holds:

- The problem is stated clearly, with evidence of user or customer focus.
- The user's own contribution is separable from the team's.
- Every result is quantified, or flagged as missing.
- Each decision in Process carries its reason.
- The learnings include something the user would change.
- It reads in 3-10 minutes and gives the user enough to discuss it in an interview.
