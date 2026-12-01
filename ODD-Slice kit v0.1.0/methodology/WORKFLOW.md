# ODD-Slice Workflow

The development cycle is:

DISCOVER → SHAPE → SLICE → PAIR → VERIFY → EVOLVE

## DISCOVER

Objective:
Understand what needs to be built and why.

Activities:
- Understand the problem.
- Identify stakeholders.
- Review the current project state.
- Identify requirements.
- Identify constraints.
- Identify unknowns and risks.

Output:
A clear understanding of the problem.

## SHAPE

Objective:
Transform the problem into manageable work.

Activities:
- Define user stories.
- Establish acceptance criteria.
- Identify dependencies.
- Prioritize backlog items.
- Define the expected outcome.

Output:
An actionable backlog.

## SLICE

Objective:
Select a small and valuable unit of delivery.

Activities:
- Define slice boundaries.
- Identify required components.
- Establish verification criteria.
- Estimate complexity and risk.

Output:
A clearly defined vertical slice.

## PAIR

Objective:
Implement the slice collaboratively.

Activities:
- Inspect existing implementation.
- Propose a solution.
- Discuss trade-offs.
- Implement incrementally.
- Keep documentation updated.

Output:
A working implementation.

## VERIFY

Objective:
Confirm that the implementation works.

Activities:
- Run relevant tests.
- Verify acceptance criteria.
- Inspect edge cases.
- Review security and performance when relevant.
- Perform independent QA when risk justifies it.

Output:
Verified or rejected implementation.

## EVOLVE

Objective:
Improve the project based on evidence.

Activities:
- Review results.
- Identify technical debt.
- Update architecture.
- Update backlog.
- Record important decisions.
- Identify the next slice.

Output:
An updated project state and next steps.

## Iteration rule

The workflow is iterative, not necessarily linear.

Discovery and shaping can happen again at any moment.
A failed verification returns the slice to PAIR or SHAPE.