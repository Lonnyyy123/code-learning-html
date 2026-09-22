---
name: code-learning-html
description: Generate a standalone, beginner-friendly HTML lesson for a specified source file without modifying that source. Use when someone wants to understand a code file's execution flow, language-specific syntax, or domain APIs through detailed annotated explanation.
---

# Code Learning Html

Create a durable HTML study guide next to the requested output location while preserving the input source file byte-for-byte. This is an explanatory artifact, not a code rewrite or a code review.

## Workflow

1. Read the complete requested source file and the smallest set of directly relevant local headers, build files, or callers needed to explain it correctly. Identify the language, runtime/library APIs, and a beginner-reasonable knowledge baseline from the user's request.
2. Map the file's execution path before drafting: entry points, initialization, steady-state loop or call graph, cleanup, data ownership, and concurrency or error paths where relevant. Do not invent behavior that is outside the provided code; clearly label assumptions and unknown external behavior.
3. Read [the HTML lesson specification](references/html-lesson-spec.md), then create one standalone `.html` file. Default to `<source-stem>.study.html` alongside the source, unless the user chooses another location. Do not modify the source, its adjacent headers, or the project configuration.
4. Open or render the generated HTML when the environment supports it. At minimum, inspect the generated file and ensure it has one source excerpt per discussed region, internally working anchors, and no unresolved placeholders.

## Explanation standards

- Explain in the user's language; use Chinese when the request is Chinese. Lead with the file's purpose, then show how control and data move through it.
- Teach unfamiliar syntax at its first meaningful occurrence. Explain both what it means in the language and why this program uses it. Include terms such as decorators, ownership, macros, templates, qualifiers, attributes, packing/alignment, callbacks, and pointer arithmetic only when they actually occur.
- Separate facts from judgments: behavior already in the file, constraints imposed by external APIs, and optional improvement ideas must be visibly distinct.
- Preserve enough original code around an explanation for context, but do not reproduce a large file in full merely to create a line-by-line transcript. Prefer focused excerpts and line references.
- For unsafe, incomplete, or surprising code, add a clearly labeled "注意事项" section that explains the consequence and the relevant line(s), without modifying the code unless separately asked.
- Use local file paths and line numbers for source references. Link official documentation only when it materially improves a library/API explanation and the user asked for or benefits from it.
