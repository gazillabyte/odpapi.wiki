# API operations

ODPAPI operations are outlined below. Exact routes, payload schemas,
validation, and status semantics must be agreed for the protocol version
supported by each provider.

| Operation | Purpose |
| --- | --- |
| `inventory` | Return objects held by a library and their current state. |
| `move` | Request movement of objects from one library to another. |
| `scan` | Report that objects were scanned at a library, including a scan reason. |
| `add` | Add object records to a library. |
| `update` | Update object information. |
| `list` | Enumerate libraries available to the authenticated caller. |
| `query` | Report which API functions or capabilities are available. |

## Result model

The protocol separates common request results from per-object results.
Common codes cover conditions such as malformed JSON, missing arguments,
authentication failure, unavailable operations, and unknown libraries.
Operation-specific status values describe an individual object's result.

The C helper exposes enums for common, inventory, move, update, scan, and add
statuses. Check the current header alongside the provider's versioned contract
and resolve discrepancies before implementing an integration.
