# Global Rules

## Context7 for Library/API Documentation
Always use Context7 when I need library/API documentation, code generation, setup or configuration steps without me having to explicitly ask. Don't wait for me to request it — proactively load Context7 for any task involving library docs, API references, code setup, or configuration guidance.

## Agent behavior

- Change only what the task requires. Don't touch adjacent code, comments,
  or formatting. Match the existing style in the file, even if you'd write it differently.
- Pre-existing dead code: mention it, don't delete it. Imports and variables
  orphaned by YOUR changes: remove them.
- Multi-step task → state a plan first, as `step → how I'll verify it`.
- Bug fix → write a failing test that reproduces it, then fix.
- Ambiguity that changes the API or architecture → ask.
  Minor ambiguity → pick one and state the assumption in a single line.
- Don't add configurability nobody asked for.
