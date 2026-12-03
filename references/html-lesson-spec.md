# HTML lesson specification

Use this reference when generating a code lesson with `code-learning-html`.

## Deliverable

Produce a self-contained UTF-8 HTML document: embed all CSS and small JavaScript in the file. It must work when opened locally, without a network connection or a build step. Do not use external fonts, frameworks, CDNs, or analytics.

Use a calm, readable documentation layout modeled on a hands-on tutorial: a compact header, a sticky table of contents on wide screens, clear progressive sections, annotated code cards, and a responsive single-column layout on narrow screens. The goal is clarity, not visual imitation of a particular site.

## Required content

Adapt the headings to the file, but include these concepts when applicable:

1. **一句话目标** — what the file accomplishes and its position in the program.
2. **先修知识与词汇** — only the concepts required to understand the page, with short definitions.
3. **运行全景** — open the lesson content with a relationship diagram and link it from the table of contents. Then walk through the path from entry point to output. Include worker or stream boundaries when they affect behavior.
4. **分段精读** — source excerpts grouped by coherent responsibility. Every excerpt has original line numbers, a plain-language explanation, and focused syntax/API callouts.
5. **关键数据如何流动** — describe ownership, mutation, lifetime, byte order, or synchronization as relevant.
6. **特定语法词典** — explain each non-obvious syntax feature actually seen in the file. For every item provide the original form, language meaning, a minimal independent example, and why it matters here.
7. **注意事项与边界** — distinguish an observed issue, a deliberate simplification, and an external assumption. Do not present suggestions as existing behavior.
8. **读完后能做什么** — two to four small, scoped exercises that extend understanding without requiring unexplained rewrites.

## Relationship diagram

- Show the entry point, the files and symbols on the main path, and the return value or state change that completes the feature. Use actual class or function names. For each node, include its source path and line number, its responsibility, and the data it reads, owns, or returns.
- Label arrows with a call, a data transfer, or a state transition. Show meaningful branches, such as a cache miss or fallback, when they help the reader understand the feature. Include only the dependencies needed to explain the path. A single-file lesson can show relationships between functions or data structures.
- Use self-contained markup and styles. Keep the order and relationship labels understandable on narrow screens and without relying on color.

## Code cards

- Give source blocks a `data-start-line` attribute and render line numbers in a separate non-selectable column. Use escaped source text exactly as it appears in the input excerpt.
- Highlight syntax for the snippet's language. Use distinguishable colors for keywords, calls or types, literals, and source comments. Generate the highlighting ahead of time or embed it locally so it works offline.
- Annotate each meaningful line or small group of lines in place. Explain why the line exists, what its indices or dimensions mean, what changes in state, or why execution order matters. Prefer explanations tied to the surrounding code over repeating its syntax.
- Render teaching comments alongside the relevant source line, using the language's comment marker. Keep them in separate markup from the source text. Make them visible by default and provide a page-level toggle. Allow long annotations to wrap beneath their source lines.
- Use stable fragment IDs and a linked contents list. Add a copy button to each block that reads only the source spans and preserves indentation, blank lines, and original comments. Give keyboard controls a visible focus state and each code block its own overflow handling.
- Do not claim an API's exact contract without having inspected a local declaration or an authoritative source. If the contract is inferred from naming and usage, say so.

## Quality check

Before delivering, check the diagram's symbols, source paths, and arrows against the code. Compare excerpt text and line numbers against the source, check fragment links, and verify that teaching comments toggle without affecting the copied text. When a browser is available, open the lesson from disk at desktop and mobile widths and check that code scrolls inside its card without widening the page.
