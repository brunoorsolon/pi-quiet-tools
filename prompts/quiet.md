---
description: Quiet, targeted execution with compact final response
argument-hint: "[task]"
---
Work quietly and directly on this task:

$ARGUMENTS

Rules:

- Do not narrate tool calls or announce next steps.
- Prefer targeted reads and bounded commands.
- If Quiet Tools compacts an output, treat the preview as incomplete and read the saved artifact path only when the missing detail matters.
- Keep the final answer concise: changed files, key result, and any commands the user should run.

Quiet Tools enforces large tool-result compaction; this prompt only guides prose and workflow.
