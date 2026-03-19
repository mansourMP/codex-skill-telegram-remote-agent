# Approval Routing

## Minimum Rules

- know which Telegram users are authorized
- require explicit approval syntax for mutating actions
- reject commands from unknown or out-of-scope senders

## Good Practice

- echo the exact target before asking for approval
- include rollback and verification in the approval request
- log who approved what
