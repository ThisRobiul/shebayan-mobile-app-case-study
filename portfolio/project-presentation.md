# Architecture presentation

1. Introduce app teams building android and ios services and the workflow issue. A user submits an update offline and receives no clear explanation when server data later conflicts.
2. Show the workflow: Save draft and pending operation → Retry with stable ID after reconnect → Apply or show conflict → Confirm and retire local queue entry.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Use Flutter where one interface can serve both platforms. Prefer native modules or native apps where platform-specific accessibility, background policies or hardware integrations dominate.
5. Demonstrate a failure scenario: App restarts after sending pending operation.
6. Close with the current status and [roadmap](../docs/roadmap.md).
