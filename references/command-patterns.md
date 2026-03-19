# Command Patterns

## Status Request

Examples:
- status api-prod
- check queue worker-a

Expected output:
- target
- current status
- top symptom
- next action if needed

## Plan Request

Examples:
- plan restart api-prod
- plan rollback web-staging

Expected output:
- target
- action
- approval need
- rollback path
- verification steps

## Approve And Run

Examples:
- approve restart api-prod
- approve rollback web-staging

Expected output:
- action taken
- current status
- verification result
