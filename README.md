# wqx

Workflow Query eXtended (WQX) is a general-purpose graph database designed for
many kinds of data and applications. It explores multidimensional relationships:
edges can carry vectors whose dimensions are defined by the data model.

WQX aims to be:

- **Metamorphic and adaptive:** models can evolve, and the system can suggest
  structures and relationships for human review.
- **Bitemporal, contextual, and traceable:** data and relationships can be
  understood in context, including when a fact was valid, when it was recorded,
  and how it was derived from its sources.
- **Verifiable and auditable:** hashes help verify integrity, while an audit
  history records operations and their origins. Merkle proofs can verify
  membership against a trusted root.
- **Transactional and constrained:** atomic transactions and explicit
  constraints protect data consistency, with isolation and durability.
- **Composable and compilable:** queries can be combined, compiled into
  execution plans or bytecode, and limited by time or resource budgets.
- **Explainable and reproducible:** query results can be explained and
  reproduced against the same data and execution context.
- **Extensible and semantically interoperable:** applications can define types,
  functions, and data sources, exchange data with its meaning, and migrate
  schemas as models evolve.
- **Portable, distributable, and access-controlled:** data can move between
  machines, be distributed or synchronized, and be protected by permissions.
  Local operation and synchronization can support offline use.

WQX also aims to support continuous queries that notify users when results
change. Written queries and forms would share a query representation, with
text, graph, and 3D views of results. Voice interaction and spatial displays
are possible future interfaces built on the same foundation.

## Future applications

WQX could support home automation and everyday assistants through separate
components. These could model rooms, devices, and their capabilities; react to
events and schedules; manage lists and reminders; and connect through protocols
such as Matter, Zigbee, and MQTT. Local processing, offline operation, permissions,
and confirmation for sensitive actions would be important design goals.

These capabilities describe the project's vision, not a list of features already
implemented.
