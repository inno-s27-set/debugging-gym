# Architecture

Active decisions and proposals guide the current design.
Each record distinguishes accepted constraints from proposed implementation choices.

## Active

| ADR                       | Title                                                     | Review question                                                                           |
| ------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [ADR-001](adr/ADR-001.md) | Keep exercise rules independent of delivery and execution | Which rules can we test without starting the application?                                 |
| [ADR-002](adr/ADR-002.md) | Share a prebuilt Python runtime across exercises          | How could the verification VM carry its runtime for offline startup?                      |
| [ADR-003](adr/ADR-003.md) | Bundle service images and build the student’s revision    | How can students use Compose without Nix commands or registry access in class?            |
| [ADR-004](adr/ADR-004.md) | Store verification jobs in PostgreSQL                     | How can students inspect pending jobs and recover them after restart?                     |
| [ADR-005](adr/ADR-005.md) | Run tests with the solution and restrict result data      | How can the worker report failures without forwarding arbitrary text from submitted code? |
| [ADR-006](adr/ADR-006.md) | Use cookies for browser sessions                          | Which session choices apply to the browser and which remain open for VS Code?             |

## Inactive

| ADR | Title | Reason | Successor |
| --- | ----- | ------ | --------- |
