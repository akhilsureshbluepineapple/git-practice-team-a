# Git Practice - Team A (4 members)

One branch and one pull request per ticket. Never push to `main`.
Every pull request is reviewed by a teammate, then squash and merged.
Everyone starts their branches before anyone merges.

Expect merge conflicts. Sort them out together with the author of the other change.

## Tickets

| Ticket | Member | Branch | Task | Commit message |
|---|---|---|---|---|
| ABC-1 | 1 | `feature/ABC-1-greeting-hi` | In `welcome.md`, change line 1 to `# Hi, team!` | `feature: change greeting to Hi` |
| ABC-2 | 2 | `feature/ABC-2-greeting-welcome` | In `welcome.md`, change line 1 to `# Welcome, team!` | `feature: change greeting to Welcome` |
| ABC-3 | 3 | `chore/ABC-3-ignore-logs` | In `.gitignore`, add a line `*.log` | `chore: ignore log files` |
| ABC-4 | 4 | `chore/ABC-4-ignore-temp` | In `.gitignore`, add a line `*.tmp` | `chore: ignore temp files` |
| ABC-5 | 1 | `docs/ABC-5-add-name` | In `team.md`, add a line `- Your Name` at the end | `docs: add <your name> to team.md` |
| ABC-6 | 2 | `docs/ABC-6-add-name` | In `team.md`, add a line `- Your Name` at the end | `docs: add <your name> to team.md` |
| ABC-7 | 3 | `docs/ABC-7-add-name` | In `team.md`, add a line `- Your Name` at the end | `docs: add <your name> to team.md` |
| ABC-8 | 4 | `docs/ABC-8-add-name` | In `team.md`, add a line `- Your Name` at the end | `docs: add <your name> to team.md` |

## When everything is merged

| Ticket | Member | Branch | Task |
|---|---|---|---|
| | 1 | | Tag `main` as `v1.0` |
| ABC-9 | 1 | `chore/ABC-9-revert-last-change` | Revert the most recently merged change |
