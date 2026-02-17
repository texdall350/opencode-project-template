# docs/reference/

This directory holds technology-specific reference docs: best practices, conventions, and proven patterns for the tech stack used in this repo.

Agents (and humans) should treat these as quick "how we do it here" guides. They are not a replacement for official docs; they capture the highest-signal decisions and defaults we want repeated across the codebase.

## What belongs here

- Best practices for a specific framework/library/runtime used in the project
- Project-specific conventions (naming, folder structure, error handling, logging)
- "Do / Don't" lists and common pitfalls
- Copy-pastable snippets (small, representative patterns)
- Links to the official docs for deeper reading

## Example reference docs (from coleam00-style setups)

These are good examples of the kind of files that live here:

- fastapi-best-practices.md
- sqlite-best-practices.md
- react-frontend-best-practices.md
- testing-and-logging.md
- deployment-best-practices.md

Do NOT add these exact files unless your project actually uses those technologies; use them as inspiration for structure and level of detail.

## How to create a new reference doc

1. Pick a single technology or topic and make it the filename:

   - `docs/reference/<tech>-best-practices.md`
   - `docs/reference/<topic>.md` (when it is cross-cutting, e.g. `testing-and-logging.md`)

2. Use an AI prompt like this (edit the bracketed parts):

```text
Research best practices for [technology] in the context of this repository.

Create a reference doc at docs/reference/[technology]-best-practices.md that includes:
- When to use it (and when not to)
- Project defaults and conventions
- Recommended libraries/tools (if any)
- "Do / Don't" checklist
- Common pitfalls and how to avoid them
- Minimal, copy-pastable examples
Keep it concise, practical, and oriented around decisions we want repeated.
```

3. Keep the doc focused and skimmable:

- Prefer short sections with concrete guidance
- Avoid duplicating large chunks of official documentation
- Include examples that match this repo's style and tooling

## How these docs are used

`AGENTS.md` points agents to `docs/reference/` as the place to look for tech-specific guidance.

When working on a task:

- Read the relevant reference doc first (if it exists)
- Follow it as the default approach
- If you discover a better pattern, update or add a reference doc so the next agent repeats the improvement
