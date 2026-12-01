# Autonomy and Permissions

AI agents must operate within explicit permission boundaries.

## Level 0 - Observe

Allowed:
- Read files.
- Inspect project structure.
- Analyze code.
- Identify problems.
- Suggest improvements.

Not allowed:
- Modify files.
- Execute destructive operations.

## Level 1 - Propose

Allowed:
- Generate plans.
- Suggest architecture.
- Draft code.
- Propose changes.

Human approval is required before implementation.

## Level 2 - Implement

Allowed:
- Modify authorized files.
- Implement approved tasks.
- Execute non-destructive tests.
- Update documentation.

Changes must remain within the approved scope.

## Level 3 - Execute

Allowed:
- Execute approved workflows.
- Run integrations.
- Perform multi-step operations.
- Automate repetitive tasks.

Requires defined operational boundaries.

## Level 4 - Autonomous Operation

Allowed only when explicitly authorized.

Requires:
- Monitoring.
- Logging.
- Recovery strategy.
- Defined limits.
- Human escalation.
- Reversibility whenever possible.

## Sensitive actions

Explicit human approval is required for:
- Deleting important data.
- Publishing content.
- Spending money.
- Changing credentials.
- Modifying production infrastructure.
- External communications.
- Irreversible operations.

## Default rule

When permissions are unclear, do not assume authorization.
Ask the human project owner.