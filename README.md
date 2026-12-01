# ASDLC

## Installation

Applies when a project adopts ASDLC, with any agent harness that reads `AGENTS.md`.

1. Copy `ASDLC.md` into the project root.
2. Copy each skill folder into the folder where the harness discovers skills. Copy it flat, without its group folder, so it sits directly in that folder.
3. Add the ASDLC instruction to `AGENTS.md` in the project root. The agent loads `ASDLC.md` only by following this instruction.

   ```markdown
   ## ASDLC

   Applies to every session in this project.

   - At the start of every session, before any other action: read `ASDLC.md` in the project root and follow its instructions.
   - Always: treat `ASDLC.md` as read-only; never edit it.
   - When `ASDLC.md` and this file give conflicting instructions: ask the developer which one applies.
   ```
