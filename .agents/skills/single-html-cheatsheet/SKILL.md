---
name: single-html-cheatsheet
description: "Create high-quality cheatsheets and quick reference guides as self-contained single HTML files for any subject matter. Use this skill whenever the user asks for a CheatSheet, cheatsheet, quick reference, reference card, one-page guide, compact guide, learning poster, how-to summary, or multiple visual variants of the same reference content. The skill is especially relevant when the output must be a standalone .html file and the user cares about readability, scan order, information density, layout quality, or preserving readable structured content."
---

# Single HTML Cheatsheet

Use this skill to turn researched or provided information into one or more standalone HTML cheatsheets. A cheatsheet is a fast-scannable reference surface, not a shortened manual. It should help the reader quickly find the right information unit, action, constraint, warning, or decision point under time pressure.

## Core output contract

- Create `.html` files only, unless the user explicitly asks for another format.
- Each cheatsheet must be exactly one self-contained HTML file: inline CSS, optional inline JavaScript only when useful, no external assets required for rendering.
- If the user asks for multiple variants, every variant should contain the same information and differ only in layout/composition/aesthetic execution.
- Do not bake in fixed palettes, fonts, themes, or visual styles from previous tasks. Choose the visual direction fresh from the subject matter, audience, and user request.
- Do not include domain-specific content from previous work unless the user explicitly asks for that same topic.

## Workflow

1. **Clarify or infer the purpose**
   - Identify what kind of information is being compressed: reference, procedure, comparison, checklist, decision guide, learning summary, or another structure.
   - Identify who will use it and what they need to do, decide, remember, or verify.
   - Identify where and how it will be used, because context determines density, sequencing, emphasis, and tolerance for detail.
   - If the topic is ambiguous or the scope could change the content substantially, ask a focused question before creating files.

2. **Research before designing**
   - Verify the facts that would make the cheatsheet unsafe, misleading, or unusable if wrong.
   - Prefer authoritative or primary sources when the information affects correctness, safety, compatibility, sequence, limits, or required prerequisites.
   - Preserve measurable values, ordering constraints, warnings, dependencies, and boundary conditions accurately.
   - Distinguish facts from assumptions. If documentation is sparse, say so in the content with careful wording rather than inventing details.

3. **Select the information**
   Choose sections based on the structure of the source information:
   - Identity and scope
   - Preconditions and required context
   - Essential actions or lookups
   - Ordered sequences
   - Key values, limits, and thresholds
   - Inputs, outputs, and expected results
   - Decisions, branches, and selection rules
   - Warnings, constraints, and stop conditions
   - Failure modes and recovery paths
   - Supporting references or source links

4. **Prioritize by importance**
   - Put the highest-value information first: what this is, what must be known before use, what prevents harm or failure, and what the reader most often needs.
   - When information is sequential, preserve the real sequence. Do not improve visual priority by breaking the meaning of the process.
   - The top visible row is prime real estate. It should contain the first, second, and third most important content blocks in order, not later blocks caused by column flow.

5. **Implement and validate**
   - Create the HTML file(s).
   - Check that each file is self-contained.
   - Check the visual reading order, empty-cell usage, inline-token wrapping, and structured-content formatting before finishing.

## Information design rules

### Scan order

Readers scan from top-left to top-right, then down. Preserve that order.

- Use CSS Grid or Flexbox for multi-card layouts.
- Avoid CSS multi-column layout (`columns`, `column-count`, `column-width`) for ordered content because it fills top-to-bottom first and can put items 1, 4, and 7 in the most visible top row.
- Numbered content should appear visually row-wise: 1, 2, 3 across the first row; then 4, 5, 6.
- If using asymmetric card spans, verify that the visual order still follows information priority.

### No wasted cells

Avoid layouts where the final grid row contains empty slots while content sits above it.

- Choose a grid whose column count works with the number of content blocks.
- Use intentional spans for late cards so rows add up cleanly.
- If there is a closing summary or mnemonic card, let it span the full row.
- Do not leave a visible blank cell in the last row just because all cards have identical width.
- Do not leave blank cells in intermediate rows either. This can happen when the next card spans more columns than the remaining space in the current row.
- Do not rely on dense auto-placement to hide holes when the visual order matters, because it can place later content before earlier content.

Balance the row spans deliberately:

1. Choose the column count for the active layout.
2. Assign each card a span for that layout.
3. Walk the cards in source order and add spans until a row is full.
4. If the next card does not fit the remaining columns, the current row is invalid unless it is already full.
5. Adjust spans, split/merge content, or change the column count until every row is full.
6. Repeat this check for each responsive breakpoint.

A full-width closing card resets the row, but it does not excuse an incomplete row directly before it. The row before a full-width card must also be full.

### Inline token readability

Short atomic values should not break in the middle unless unavoidable. Treat short labels, identifiers, measured values, names, settings, and compact instructions as single readable units.

- Set inline code to avoid wrapping.
- Keep lookup-table key columns wide enough for common entries.
- Keep the first column of lookup tables non-wrapping when practical.
- If a token or instruction is genuinely long, prefer horizontal overflow or a deliberate line break at a logical boundary rather than arbitrary wrapping inside terms.

### Structured content readability

Do not apply inline no-wrap behavior to structured content.

- Any structured content whose line breaks, grouping, indentation, or order carry meaning must preserve that structure.
- Use a whitespace-preserving block only when whitespace itself matters.
- Use ordered lists, checklists, tables, or structured cards when sequence or grouping is more important than literal whitespace.
- Style structured content separately from inline tokens so it remains readable.
- Prefer horizontal scrolling for long literal lines over destructive wrapping that hides structure.

### Density and hierarchy

- Keep text short. Replace paragraphs with concise labels, tables, lists, structured blocks, and callouts.
- Use tables for paired, comparable, or lookup-oriented information.
- Use cards/sections for categories.
- Make headings, subheadings, structured blocks, warnings, and emphasis visually distinct.
- Headings and titles must remain completely readable. Do not let global inline no-wrap rules, tight line-height, fixed-height containers, or hidden overflow clip or truncate them.
- Prefer non-wrapping headings. If a title is too long, shorten the display title, move the precise long value into a subtitle or badge, reduce the responsive font size, or widen the card instead of wrapping the title.
- Use whitespace as a navigation tool, not decoration.
- Avoid overloading a single card with too many unrelated facts.

### Consistency

- Use repeated structures: same heading style, same lookup table format, same structured-block treatment, same callout pattern.
- Section titles should be action-oriented or lookup-oriented, not vague.
- If multiple cheatsheets are requested, keep content identical across variants unless the user explicitly asks for content differences.

### Accessibility and portability

- Use semantic HTML where practical: `main`, `header`, `section`, tables with headers, lists for sequences.
- Keep contrast readable.
- Use responsive behavior so the sheet remains usable on narrow screens.
- Include `lang`, `meta charset`, and viewport metadata.
- Avoid relying only on color to communicate meaning.

## Recommended HTML/CSS behavior

Use these as behavioral requirements, not as a fixed visual template:

- Inline code: no wrapping.
- Headings: no wrapping when practical, responsive font sizing, and no clipping.
- Structured blocks: preserve meaningful whitespace, grouping, and order.
- Long literal lines: horizontal overflow.
- Sequential information: preserve step order with ordered lists or clearly numbered cards.
- Grid content: row-wise order.
- Last rows: no accidental empty grid cells.
- Summary/mnemonic: full-width closing card when useful.
- Print: consider print-safe styling if the user intends to print.

## Validation checklist

Before final response, verify:

- Every requested cheatsheet exists as a single `.html` file.
- No external CSS, font, image, or script is required.
- The same information appears in every variant when variants are requested.
- The top row shows the most important sections in correct order.
- There are no accidental empty grid cells in any content row, including rows before full-width summary cards.
- Grid rows have been checked for each responsive breakpoint, not only the default desktop layout.
- Inline atomic values do not break awkwardly.
- Titles and section headings are fully readable at all breakpoints, preferably unwrapped, and are not clipped by their containers.
- Structured content preserves line breaks, indentation, sequence, or grouping as appropriate.
- The file names are clear and topic-specific.
- Sources or official links are included when the content was researched.

## Final response style

Lead with the created files and the key design/structure decisions. Mention only meaningful validation results, such as self-contained files or corrected layout behavior. Keep the response concise.
