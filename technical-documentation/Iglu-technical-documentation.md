<a name="top" />

[**HOME**](Home) > Iglu technical documentation

Iglu is a machine-readable, open-source schema repository for [JSON Schema] [json-schema] from the team at [Snowplow Analytics] [snowplow-website]. A schema repository (sometimes called a schema registry) is like npm or Maven or git but holds data schemas instead of software or code.

## Iglu technology 101

Iglu consists of three key technical aspects:

0. [A common architecture](Common-architecture) that informs all aspects of Iglu
1. [[Iglu clients]] that can resolve schemas from one or more Iglu repositories
2. [[Iglu repositories]] that can host a set of JSON Schemas

![iglu-technical-architecture] [iglu-technical-architecture]

## Limitations

Technical limitations at this time:

* Iglu only supports [[self-describing JSON Schemas]]
* Client libraries/resolvers are only available for Scala (although it may be possible to use this in Java code)
* Iglu only supports clients reading schemas from repositories at this time; this is no functionality for clients to publish new schemas to repositories (instead new schemas must be manually added)
* No way of making a truly private (versus privacy through obscurity) remote repository

## Case study: how Snowplow uses Iglu

Check out the [[Snowplow Iglu case study]].

[json-schema]: http://json-schema.org/
[snowplow-website]: http://snowplowanalytics.com/

[iglu-technical-architecture]: technical-documentation/images/technical-architecture.png
