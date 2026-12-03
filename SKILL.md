---
name: code-learning-html
description: Create or update a standalone HTML lesson that teaches a source file or a feature spanning several files. Use for code walkthroughs with relationship diagrams, syntax highlighting, and inline explanations. Preserve the input source files.
---

# Code Learning Html

Create a durable HTML study guide next to the requested output location while preserving the input source file byte-for-byte. This is an explanatory artifact, not a code rewrite or a code review.

## Workflow

1. Read the requested source and the directly relevant callers, dependencies, or headers. For a feature spanning several files, start at its entry point and follow the calls that implement it. When revising a lesson, read the existing page and preserve its useful examples and working anchors.
2. Trace control flow, data ownership, and any important synchronization or error paths. Convert that trace into a relationship diagram at the start of the lesson. Mark assumptions and unknown external behavior.
3. Follow [the HTML lesson specification](references/html-lesson-spec.md) for the diagram, code highlighting, and teaching comments. For a new lesson about one file, default to `<source-stem>.study.html` alongside the source. Apply a requested revision to the existing lesson files.
4. Verify that excerpts match the source and render the lesson on wide and narrow viewports when possible. Check that the diagram shows the actual call or data paths and that copying a code block excludes teaching comments and line numbers.

## Explanation standards

- Explain in the user's language; use Chinese when the request is Chinese. Lead with the file's purpose, then show how control and data move through it.
- Teach unfamiliar syntax at its first meaningful occurrence. Explain both what it means in the language and why this program uses it. Include terms such as decorators, ownership, macros, templates, qualifiers, attributes, packing/alignment, callbacks, and pointer arithmetic only when they actually occur.
- Separate facts from judgments: behavior already in the file, constraints imposed by external APIs, and optional improvement ideas must be visibly distinct.
- Preserve enough original code around an explanation for context, but do not reproduce a large file in full merely to create a line-by-line transcript. Prefer focused excerpts and line references.
- For unsafe, incomplete, or surprising code, add a clearly labeled "注意事项" section that explains the consequence and the relevant line(s), without modifying the code unless separately asked.
- Use local file paths and line numbers for source references. Link official documentation only when it materially improves a library/API explanation and the user asked for or benefits from it.
