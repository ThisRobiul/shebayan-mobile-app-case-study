# Roadmap · Mobile App Development Framework

## Milestones

| Phase | Work | Exit condition |
| --- | --- | --- |
| Discovery | Confirm roles, exception boundaries and the current handoff | Walk through save draft and pending operation → retry with stable id after reconnect → apply or show conflict → confirm and retire local queue entry with representative operators |
| Design | Prototype offline mobile flow and sync status | Review on small and large screens with keyboard-only navigation |
| MVP | Navigation and deep links; Offline storage; Notification routing | Primary acceptance criteria pass with synthetic records |
| Release readiness | Replay, concurrent writes, permissions and backup restore | Confirm the source-of-truth record after each exception |
| Expansion | Crash diagnostics; Mobile distribution | Approve scope and integration ownership before implementation |
| Maintenance | Monitor errors and verify recovery routinely | Document incident and change ownership |

This reference design draws on a related public project. The related project does not verify this design’s complete scope.
