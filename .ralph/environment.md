# Environment

## Sources
- Loaded env files: .env
- Inventory generated from: repo scan found no explicit env references
- Generated at: 2026-03-28T12:07:43-07:00
- Secret values stored in Ralph state: no

## Available Variables
- `OPENAI_API_KEY` | source=.env | status=available | notes=

## Inferred Required Variables
- (none)

## Missing Variables
- (none)

## Notes
- Use `.env.ralph` for project secrets Ralph should load during init and execution.
- Do not copy secret values into `.ralph/` files; record variable names and readiness only.
- If a required variable is missing, Ralph should treat it as missing context and reflect that in intent, plan, graph, or run-state notes.
