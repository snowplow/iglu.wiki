<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Common architecture

Iglu is built on a set of technical design decisions which are documented in this section. It is this set of design decisions that allow Iglu clients and repositories to interoperate.

<a name="aspects" />
## Common architecture aspects

Please review the following design documents:

* [[Self-describing JSONs]] - a standardized JSON format which co-locates a reference to the instance's JSON Schema alongside the instance's data
* [[Self-describing JSON Schema]] - simple extensions to JSON Schema which **semantically identify** and version a given JSON Schema
* [[SchemaVer]] - how we semantically version schemas
* [[Repository resolution]] - our public algorithm for how we determine in which order we check Iglu repositories for a given schema

Back to [[Iglu technical documentation]].
