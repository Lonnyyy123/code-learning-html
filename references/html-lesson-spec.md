# HTML lesson specification

Use this reference when generating a code lesson with `code-learning-html`.

## Deliverable

Produce a self-contained UTF-8 HTML document: embed all CSS and small JavaScript in the file. It must work when opened locally, without a network connection or a build step. Do not use external fonts, frameworks, CDNs, or analytics.

Use a calm, readable documentation layout modeled on a hands-on tutorial: a compact header, a sticky table of contents on wide screens, clear progressive sections, annotated code cards, and a responsive single-column layout on narrow screens. The goal is clarity, not visual imitation of a particular site.

## Required content

Adapt the headings to the file, but include these concepts when applicable:

1. **一句话目标** — what the file accomplishes and its position in the program.
2. **先修知识与词汇** — only the concepts required to understand the page, with short definitions.
3. **运行全景** — an ordered flow or small diagram from invocation to output. Include the main thread/worker split and packet/data flow if present.
4. **分段精读** — source excerpts grouped by coherent responsibility. Every excerpt has original line numbers, a plain-language explanation, and focused syntax/API callouts.
5. **关键数据如何流动** — describe ownership, mutation, lifetime, byte order, or synchronization as relevant.
6. **特定语法词典** — explain each non-obvious syntax feature actually seen in the file. For every item provide the original form, language meaning, a minimal independent example, and why it matters here.
7. **注意事项与边界** — distinguish an observed issue, a deliberate simplification, and an external assumption. Do not present suggestions as existing behavior.
8. **读完后能做什么** — two to four small, scoped exercises that extend understanding without requiring unexplained rewrites.

## Annotation rules

- Give source blocks a `data-start-line` attribute and render line numbers in a separate non-selectable column. Use escaped source text exactly as it appears in the input excerpt.
- Use stable fragment IDs for each major section and a linked contents list. Add a small copy button to code blocks and a concise "回到目录" link after substantial sections.
- Color must not be the only way to convey meaning. Maintain strong contrast, visible keyboard focus, and readable code overflow handling.
- Use a visual flow diagram only if it clarifies at least three steps or relationships; otherwise use an ordered list.
- Do not claim an API's exact contract without having inspected a local declaration or an authoritative source. If the contract is inferred from naming and usage, say so.

## Quality check

Before delivering, verify that the title names the examined file, all anchors are unique and linked, every highlighted syntax item occurs in the source, quoted code does not alter the original tokens, and the page clearly says that the input source was not changed.
