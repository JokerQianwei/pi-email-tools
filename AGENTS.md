# Agent Instructions

## Commands

| Task | Command |
|---|---|
| Check extension loading | `pi -e ./extensions/email-tools/index.ts --list-models` |
| Inspect package contents | `npm pack --dry-run` |

## Conventions

- Keep mailbox IDs, email addresses, endpoints, and credentials out of the repository.
- Preserve lazy tool activation so email schemas do not occupy every model request.
- Never retry `send_email`; retries are limited to read-only tool discovery.
