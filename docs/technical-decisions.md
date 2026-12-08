# Technical Decisions · Mobile App Development Framework

## Decision record

**Workflow:** Make every sync outcome visible.

Store an encrypted or appropriately scoped local queue and retain a stable operation ID across restarts. Server checks resource authorization and base version. Replays return the prior confirmation and true conflicts enter an explicit review state.

**Trade-off:** Use Flutter where one interface can serve both platforms. Prefer native modules or native apps where platform-specific accessibility, background policies or hardware integrations dominate.

**Technology:** Flutter with repository abstraction, local database and versioned API. Native bridges are selective.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot offline writes reach one deterministic outcome even after restart, or when measured throughput or regulatory requirements justify a different model.
