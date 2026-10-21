# Open Data Protection API

ODPAPI is an open protocol for exchanging object and library information
between information owners and custodians. It was designed to reduce the
number of one-off integrations between tape library management systems,
backup software, off-site storage providers, and systems that coordinate them.

This project maintains the protocol and a small C helper library. It does not
include the TapeTrack adapter, which is a separate closed-source implementation.

## Start here

- [Purpose and goals](Purpose-and-goals)
- [Protocol overview](Protocol-overview)
- [Integration guidance](Integration-guidance)
- [API operations](API-operations)
- [Community adapter projects](Adapter-projects)

These pages provide orientation for integrators. Agree on version-specific
routes, payloads, and status semantics with each provider, and check those
decisions against the current C helper enums before implementing an adapter.
