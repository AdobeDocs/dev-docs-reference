---
title: Table
description: Create structured data tables using markdown syntax, including formatting tips for bullet lists in cells.
---

# Table

Display structured data in rows and columns using standard markdown table syntax.

## Syntax

```markdown
| Column 1 | Column 2 | Column 3 |
| -------- | -------- | -------- |
| Value 1  | Value 2  | Value 3  |
```

## Example

| Month    | Savings |
| -------- | ------- |
| January  | $250    |
| February | $80     |
| March    | $420    |

## Block-authoring example

Use the `block-example` variant to create a table that looks like a block used in Document Authoring. Add `[[table:block-example]]` at the start of the first header cell and leave all other header cells empty. The rendered header spans all columns.

### Syntax

```markdown
| [[table:block-example]] section-metadata | |
| --- | --- |
| Style | *light (optional)* |
| Padding | *medium (optional)* |
```

### Example

| [[table:block-example]] section-metadata | |
| --- | --- |
| Style | *light (optional)* |
| Padding | *medium (optional)* |

## Bullets in Cells

Markdown does not support bullet lists inside table cells. Use the bullet point character `*` (Unicode U+2022) with escaped `\<br/>` for line breaks.

**Syntax:**

```markdown
| Parameter | Values                    |
| --------- | ------------------------- |
| color     | * red\<br/>* green\<br/>* blue |
```

**Example:**

| Parameter | Values                       |
| --------- | ---------------------------- |
| color     | * red\<br/>* green\<br/>* blue |
| size      | * small\<br/>* medium\<br/>* large |

