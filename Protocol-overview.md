# Protocol overview

ODPAPI uses stateless HTTP or HTTPS requests with JSON
request and response data. Authentication follows HTTP authentication; each
call is authenticated independently. The protocol does not define a
session-token exchange. Use HTTPS in deployments and supply credentials
through a secure runtime configuration rather than source files or examples.

Responses contain common result information for the request and may include
per-object results. A sequence number can associate each object result with
its corresponding request entry. A zero common result indicates success;
nonzero values indicate errors. Per-operation status
enumerations refine the result for individual objects.

## Libraries and GUIDs

The protocol identifies libraries with 128-bit GUIDs. The protocol
requires uniqueness within a server scope, not global uniqueness. It permits
providers to encode local identifiers such as account, media type, or location
in a GUID. Those encodings are provider conventions: clients should not assume
that they can decode or compare identifiers across unrelated providers.

## Version and compatibility caution

Agree on routes, query parameters, required fields, and status semantics for
each provider and protocol version. Check the current C helper enums against
the provider's contract and resolve differences before deploying an integration.
