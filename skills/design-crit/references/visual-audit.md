# Visual audit mode

Loaded from [SKILL.md](../SKILL.md) when the user asks to annotate, mark up, highlight, or locate issues on a screenshot.

Use visual audit mode when the user asks to annotate, mark up, highlight, or locate issues on a screenshot.
 
1. Confirm or infer the audience and core task; state assumptions.
2. Determine the image's actual pixel dimensions before calculating coordinates.
3. Identify issues against [usability-heuristics.md](usability-heuristics.md), judged against the audience and core task, using the same evidence and severity rules as the standard critique. Tag each issue with the heuristic it breaks.
4. Draft a numbered issue list before producing a marked-up artifact when the report is intended for a wider team or the findings are judgment-heavy.
5. For each confirmed issue, define a tight bounding box using percentages of the original image: `x`, `y`, `width`, and `height` from 0–100.
6. Create the requested annotated image or self-contained HTML report using the available image or document tools.
7. Keep labels legible, connect each marker to the matching issue, and preserve the original screenshot without obscuring important content.
If a concern requires a full accessibility audit, identify the visible risk and recommend a dedicated standards-based review. Do not present a visual inspection as proof of WCAG conformance.
