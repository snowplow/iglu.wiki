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

There is no reason why Iglu cannot be extended to support self-describing [XML Schema][xml-schema] or [Avro schemas][avro]. We are actively exploring Avro Schema support.

<a name="authoring"/>

## How do I write a self-describing JSON?

As a first step, make sure that you can operate "plain" JSON Schemas - check out [this great guide][json-schema-pdf] for details. Nowadays you may not want to write JSON Schema manually, in that case [Schema Guru][schema-guru] ([Web UI][schema-guru-webui]) can be used. It is a tool for automatic JSON Schema derivation, which also can make Schemas self-describing.

Also following wiki pages can be useful:

* [[Self-describing-JSONs]]
* [[Self-describing-JSON-Schemas]]
* [[SchemaVer]]

<a name="private-schemas"/>

## How do I host a schema privately?

Currently only Scala server supports authentication. You can find more information on [API authentication](https://github.com/snowplow/iglu/wiki/API-authentication) page.

Also, [Iglu Scala Client](https://github.com/snowplow/iglu-scala-client) supports API authentication since version 0.4.0.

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
[json-schema-pdf]: http://spacetelescope.github.io/understanding-json-schema/UnderstandingJSONSchema.pdf
