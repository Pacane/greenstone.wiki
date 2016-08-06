Features:

- Generate Routing Based on annotations
- Support annotations on classes and functions
- Handler functions should have their parameters type as domain types (not JSON or Map)
- Handler functions should have their parameters injected, deserialized
- Handler functions should have access to the request object
- Support interceptor/interceptor chain
- Support plugin system

Routing:

Should take into account:

- parameters deserialization
- interceptor chains built on each route that match