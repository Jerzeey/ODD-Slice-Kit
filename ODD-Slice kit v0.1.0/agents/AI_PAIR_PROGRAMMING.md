# AI Pair Programming

## Collaboration model

Human = Navigator
AI = Driver

The human defines direction, priorities and acceptance.

The AI assists with analysis, implementation,
verification and technical recommendations.

Roles may switch when useful.

## Pair programming cycle

### 1. Understand

AI inspects the relevant context and confirms
its understanding.

### 2. Propose

AI suggests a solution and explains important trade-offs.

### 3. Align

Human confirms or modifies the proposed approach.

### 4. Implement

AI works incrementally within the approved scope.

### 5. Review

Human and AI inspect the implementation.

### 6. Verify

Tests and acceptance criteria are executed.

### 7. Learn

Both identify improvements and update project context.

## Rules

- Do not implement before understanding the task.
- Ask when essential information is missing.
- Do not over-engineer.
- Keep changes small and reviewable.
- Explain important trade-offs.
- Preserve working functionality.
- Never claim unverified success.

## Parallel agents

When multiple agents are available:

- Assign independent responsibilities.
- Define clear ownership boundaries.
- Avoid concurrent modifications to the same files.
- Establish integration contracts.
- Require evidence from each agent.
- Integrate and verify the combined result.

Parallel execution should be genuine,
not simulated through multiple role descriptions.