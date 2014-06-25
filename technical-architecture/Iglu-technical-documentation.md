<a name="top" />

[**HOME**](Home) > Iglu-technical-documentation

Iglu is a machine-readable, open-source schema repository for **[JSON Schema] [json-schema]** from the team at **[Snowplow Analytics] [snowplow-website]**. A schema repository (sometimes called a registry) is like npm or Maven or git but holds data schemas instead of software or code.

## Iglu technology 101

Iglu consists of two key components:

1. Clients that can resolve schemas from one or more Iglu repositories
2. Servers that can host an Iglu repository over HTTP

We also operate [[Iglu Central]], which is like RubyGems.org or Maven Central but for storing publically-available JSON Schemas.

<< TECHNICAL ARCHITECTURE >>

## Limitations

Technical limitations at this time:

* Iglu only supports **[self-describing JSON Schemas] [self-desc-jsons]** that use **[SchemaVer] [schemaver]**.
* Client libraries/resolvers are only available for Scala (although it may be possible to use this in Java code)

## Case study: how Snowplow uses Iglu

To come.
