# Repository Instructions

This repository is a workspace for creating, testing, and refining standalone HTML cheatsheets and the reusable project-local skill that generates them.

## Repository purpose

- Create high-quality cheatsheets / quick reference guides as **single self-contained HTML files**.
- Maintain a reusable skill at `.agents\skills\single-html-cheatsheet\SKILL.md`.
- Use generated cheatsheets in this repo as test artifacts and examples while keeping the skill itself generic.

## Important files and folders

- `.agents\skills\single-html-cheatsheet\SKILL.md` - project-local skill for generating standalone HTML cheatsheets.
- `.agents\skills\single-html-cheatsheet\evals\evals.json` - test prompts for the skill.
- `csspin-cheatsheet-01-terminal.html` through `csspin-cheatsheet-05-pocket-cards.html` - early design variants used to develop layout rules.
- `bambulab-h2c-maintenance-cheatsheet.html` - later test artifact used to catch and fix grid-row holes.

## Skill intent

The `single-html-cheatsheet` skill must stay **domain-agnostic**. It should work for any kind of information, not only technical references.

Do not bake topic-specific examples into the skill instructions. If examples are needed, put them in evals, not in the general skill guidance.

## Cheatsheet output rules

When creating or revising cheatsheets in this repo:

- Output must be a single `.html` file unless the user explicitly asks otherwise.
- HTML must be self-contained: inline CSS, optional inline JS only when useful, no required external assets.
- If multiple variants are requested, every variant should contain the same information and differ only in layout/composition/aesthetic execution.
- Do not reuse fixed colors, typography, or visual styles by default. Choose style based on the subject and user request.
- Preserve semantic structure where practical: `main`, `header`, `section`, tables with headers, ordered lists for sequences.

## Layout rules learned in this repo

- Preserve row-wise reading order: top-left to top-right, then down.
- Avoid CSS multi-column layout for ordered cards because it fills top-to-bottom first and can put later items in the top row.
- Prefer CSS Grid/Flexbox for card layouts.
- The most important content should appear in the first visible row in the correct order.
- No accidental blank grid cells are allowed in **any** content row, not just the last row.
- Check grid spans in source order: add card spans until a row is full; if the next card does not fit the remaining space, adjust spans, split/merge content, or change the grid.
- A full-width summary card does not excuse an incomplete row directly before it.
- Re-check row fill for each responsive breakpoint.
- Do not use `grid-auto-flow: dense` to hide holes when reading order matters.

## Readability rules learned in this repo

- Short atomic inline values should not break awkwardly.
- Apply no-wrap behavior to inline tokens where appropriate.
- Prefer non-wrapping headings and titles. If a title is too long, shorten the display title, reduce responsive font size, widen the card, or move the exact long value into a subtitle/badge instead of wrapping it.
- Avoid clipping text with `overflow: hidden`; use it only when decorative layers cannot obscure or cut off content.
- Do **not** let inline no-wrap rules break structured blocks.
- Structured content whose line breaks, grouping, indentation, or order carry meaning must preserve that structure.
- Use a separate rule for `pre code` so code/config/structured examples remain human-readable.
- Long literal lines may scroll horizontally rather than being destructively wrapped.

## Information design principles

- A cheatsheet is not a shortened manual. It is a fast-scannable reference surface.
- Prioritize what the reader needs to identify, do, decide, avoid, or verify quickly.
- Use compact cards, tables, lists, callouts, and structured blocks instead of long prose.
- Keep section titles lookup-oriented or action-oriented.
- Use consistent component patterns across a sheet.
- Include sources or official links when content was researched.
- If facts are uncertain or source material is incomplete, use careful wording or placeholders rather than inventing details.

## Validation before final response

Before saying a cheatsheet or skill change is complete:

- Confirm every requested `.html` file exists.
- Confirm files are self-contained.
- Confirm grid rows have no accidental holes in the default layout and responsive breakpoints.
- Confirm visual order matches information priority.
- Confirm inline tokens remain readable.
- Confirm structured content remains human-readable.
- Validate the skill with `python C:\Users\alexa\.agents\skills\skill-creator\scripts\quick_validate.py .agents\skills\single-html-cheatsheet` after editing the skill.

## Notes from prior work

- `csspin` was used only as an example topic for early cheatsheets. It must not shape the general skill.
- The user explicitly prefers reusable skills to be generic and not overfit to example domains.
- Concrete examples are acceptable in `evals.json`; general skill instructions should avoid domain-specific example lists.
