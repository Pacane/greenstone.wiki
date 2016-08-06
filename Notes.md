# Features:

- Generate Routing Based on annotations
- Support annotations on classes and functions
- Handler functions should have their parameters type as domain types (not JSON or Map)
- Handler functions should have their parameters injected, deserialized
- Handler functions should have access to the request object
- Support interceptors/call chain
- Support plugin system

## Routing:

Should take into account:

- parameters deserialization
- call chain built for each handler, with the matching interceptors added to the chain
- delegate to groups/functions annotated with the matching annotations