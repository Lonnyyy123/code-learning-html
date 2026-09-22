# Code Learning HTML

A Codex skill that turns one specified source file into a standalone, beginner-friendly HTML lesson without changing the input code.

The generated page is designed for source-level study rather than code review. It explains the file's execution flow, data ownership and control flow, unfamiliar language syntax, and relevant domain APIs. It also separates observed behavior from external assumptions and optional improvement ideas.

## What it produces

- A self-contained UTF-8 HTML file with no external fonts, frameworks, or CDN dependencies.
- A progressive tutorial layout: purpose, vocabulary, execution map, focused source excerpts, syntax glossary, caveats, and exercises.
- Original source excerpts with line numbers, internal table-of-contents links, and copy buttons.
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

