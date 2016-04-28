<a name="top" />

[**HOME**](Home) > [**ABOUT IGLU**](Iglu-overview) > [[Developer FAQ]]

## Frequently Asked Questions

1. [Is Iglu only for self-describing JSONs?](#scope)
2. [How do I write a self-describing JSON?](#authoring)
3. [How do I host a schema privately?](#private-schemas)
4. [What's next on the roadmap?](#roadmap)
5. [Any other question?](#other)

<a name="scope"/>
## Is Iglu only for self-describing JSONs?

Currently Iglu is focused on supporting [self-describing JSONs](Self-describing-JSONs), which easily fit into the vendor/name/format/version taxonomy specified in the Iglu documentation.

There is no reason why Iglu cannot be extended to support self-describing [XML Schema] [xml-schema] or [Avro schemas] [avro]. We are actively exploring Avro Schema support.

<a name="authoring"/>
## How do I write a self-describing JSON?

As a first step, make sure that you can operate "plain" JSON Schemas - check out [this great guide] [json-schema-pdf] for details. Nowadays you may not want to write JSON Schema manually, in that case [Schema Guru] [schema-guru] ([Web UI][schema-guru-webui]) can be used. It is a tool for automatic JSON Schema derivation, which also can make Schemas self-describing. Schema Guru is pretty intelligent tool, but it's always better to be able to review result Schemas.

Also following wiki pages can be useful:

* [[Self-describing-JSONs]]
* [[Self-describing-JSON-Schemas]]
* [[SchemaVer]]

<a name="private-schemas"/>
## How do I host a schema privately?

As we say in [[Origins of Iglu]], the ability to host schemas privately is a major design requirement of Iglu. At the moment, we do not yet have support for private schema hosting. Until this is available, we recommend:

1. Create an Iglu static schema repository on an obscure, un-indexable URI like `http://43gf34.acme.com/gh4f6se/schemas`
2. Do not share the URI to your Iglu static schema repository with anyone

We are working to add support for private schema repositories to Iglu. Please +1 either or both of the following tickets to register your interest:

* [Add support for private hosting to Iglu Central] [iglu-central-issue-7], if you want us to host your private schemas
* [Scala Repo Server: add authentication support] [iglu-issue-9], if you want to host your private schemas yourself

<a name="roadmap"/>
## What's next on the roadmap?

Plenty! Check out our [[Product roadmap]] for details.

<a name="other">
## Question not on this list?

Get in touch with us and ask it! Check out our [[Talk to us]] page for different ways of getting in touch.

[xml-schema]: http://en.wikipedia.org/wiki/XML_Schema_%28W3C%29
[avro]: http://avro.apache.org/docs/1.7.6/spec.html

[schema-guru]: https://github.com/snowplow/schema-guru
[schema-guru-webui]: http://schemaguru.snowplowanalytics.com/
[iglu-central-issue-7]: https://github.com/snowplow/iglu-central/issues/7
[iglu-issue-9]: https://github.com/snowplow/iglu/issues/9
[json-schema-pdf]: http://spacetelescope.github.io/understanding-json-schema/UnderstandingJSONSchema.pdf
