---
description: Generate or update technical documentation for one target (file, folder or feature).
argument-hint: <file | folder | feature> [output path]
model: sonnet
disable-model-invocation: true
---

Write or update technical docs for: $ARGUMENTS

Keep this cheap:
1. If $ARGUMENTS is empty, ask the user for the target in one short question and stop. Do not explore the repo to guess.
2. Do not spawn subagents or load other skills.
3. Read only the target and the files it imports directly, at most 8 files. Use grep to find references instead of opening whole files.
4. Write one Markdown file: README.md next to the target, or the output path if given. Update an existing doc rather than creating a new one.
5. Sections: Purpose, How it works, Key files, Config/API contracts, Open questions. Skip empty sections.
6. Follow the language and conventions in the project's CLAUDE.md.
7. Reply with the file path and a summary of at most 5 lines. Do not paste the doc into chat.
