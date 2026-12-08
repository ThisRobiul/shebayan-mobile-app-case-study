# Problem Statement · Mobile App Development Framework

## Workflow constraint

A user submits an update offline and receives no clear explanation when server data later conflicts.

The key handoff is **app user → sync service**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Wrong-user replay, lost draft, stale write, deep link unauthorized can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A user can explain which draft is waiting, which reached the server and which needs review.
