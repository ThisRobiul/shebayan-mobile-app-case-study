# Testing · Mobile App Development Framework

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A user can explain which draft is waiting, which reached the server and which needs review. |
| Integration | App restarts after sending pending operation | Denied. No protected state changes. |
| API | unique account/device/operation key; compare resource version on apply; user-scoped queue and receipt lookup | New login replays previous account's pending event |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Save draft and pending operation → Retry with stable ID after reconnect → Apply or show conflict → Confirm and retire local queue entry | Previous receipt or explicit account mismatch |
| Concurrency | Reconnect with duplicate replay | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Close app mid-submit.
- Reconnect with duplicate replay.
- Resolve stale resource revision.
- Sign out with unsent edits and confirm queue policy.

### Evidence

This reference design draws on a related public project. The related project does not verify this design’s complete scope. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
