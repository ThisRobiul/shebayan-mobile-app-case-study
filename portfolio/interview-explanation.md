# Interview walkthrough

Open with the user handoff: app user → sync service. Explain the consequence of failure using this scenario: A user submits an update offline and receives no clear explanation when server data later conflicts.

Describe how the service and datastore protect the primary write. Store an encrypted or appropriately scoped local queue and retain a stable operation ID across restarts. Server checks resource authorization and base version. Replays return the prior confirmation and true conflicts enter an explicit review state.

Explain the trade-off. Use Flutter where one interface can serve both platforms. Prefer native modules or native apps where platform-specific accessibility, background policies or hardware integrations dominate.

Close with the acceptance criteria and the evidence boundary. A user can explain which draft is waiting, which reached the server and which needs review. This reference design draws on a related public project. The related project does not verify this design’s complete scope.
