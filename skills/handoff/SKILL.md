---
name: handoff
description: Use when asked to pause work, wrap up a session or save progress for later.
---

# Handoff

Compare the current changes with the request. Check the latest revision and any unfinished edits if available. Write a note that someone without this conversation could use.

- Goal and decisions — include the reason for each confirmed choice. Label any open proposal.
- Changes — if only a plan exists, record it and state what is still unimplemented. Otherwise point to the relevant files and distinguish saved, committed and deployed work.
- Checks — report what ran, the observed result and any failure or gap. State when a result predates the latest change.
- Next step — give one concrete action and any blocker or approval it depends on.

Omit secrets, personal data and raw logs. Check that references exist and that the note claims only verified results.

Follow the project's existing handoff process when present. Otherwise create or update a dedicated "## Handoff" section in STATUS.md at the project root. Read the file first and preserve unrelated content. Respect write restrictions and avoid following links outside the project. Read back the saved note and tell the user where it is. If you cannot save it, explain why and show the unsaved note in chat.
