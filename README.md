# Code Learning HTML

A Codex skill that creates or updates standalone HTML lessons for a source file or a feature spanning several files.

The generated page is designed for source-level study rather than code review. It explains the file's execution flow, data ownership and control flow, unfamiliar language syntax, and relevant domain APIs. It also separates observed behavior from external assumptions and optional improvement ideas.

## What it produces

- A self-contained UTF-8 HTML file with no external fonts, frameworks, or CDN dependencies.
- An opening relationship diagram that connects source files, classes, and functions and labels how control or data moves between them.
- Syntax-highlighted excerpts with original line numbers and inline teaching comments. Readers can hide the teaching comments or copy just the source.
- A guided walkthrough with focused explanations, a syntax glossary, caveats, and exercises.
- Syntax explanations in the user's language, including why a construct matters in the examined file.

## Use in Codex

After installing the skill in a Codex skill location, invoke it explicitly:

~~~text
Use $code-learning-html to explain path/to/source.c.
Write the lesson to docs/source.study.html and do not modify the source file.
~~~

The skill can also be selected automatically when a request clearly asks for a detailed HTML learning guide for a source file.

## Package layout

~~~text
SKILL.md                         Main workflow and quality constraints
agents/openai.yaml               Optional display metadata
references/html-lesson-spec.md   Standalone HTML lesson requirements
~~~

## Scope

This skill produces a learning artifact; it does not rewrite, refactor, or fix the source file unless the user separately asks for code changes.

