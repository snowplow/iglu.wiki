<a name="top" />

[**HOME**](Home) > [**ABOUT IGLU**](Iglu-overview) > [[Origins of Iglu]]

When we created [Snowplow] [snowplow-wiki] at the beginning of 2012, it didn't need a lot of explanation - as an open source web analytics system, it fitted into a well-understood software category. Iglu is a much more unusual beast - what is a schema repository? Why did we create it? What is it useful for? We will endeavor to answer these questions on this page.

## Our Snowplow use case

We identified the need for a schema repository during our work adding support for unstructured events and custom contexts to [Snowplow] [snowplow-wiki].

We made the design decision that whenever a developer or analyst wanted to send in any JSON to Snowplow, they should first create a [JSON Schema] [json-schema] for that event. (The reasons for that decision are out of scope but covered in [this presentation] [flexible-schemas-post].)

Here is an example JSON Schema for a `video_played` event:

```json
{
	"$schema": "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
	"description": "Schema for a video_played event",
	"self": {
		"vendor": "com.channel2.vod",
		"name": "video_played",
		"format": "jsonschema",
		"version": "1-0-0"
	},
	"type": "object",
	"properties": {
		"length": {
			"type": "number"
		},
		"id": {
			"type": "string"
		},
		"tags": {
			"type": "array",
			"items": {
				"type": "string"
			}
		},
	},
	"required": ["length", "id"],
	"additionalProperties": false
}

```

(Note that this is actually a [self-describing JSON Schema](Self-describing-JSONs-and-JSON-Schemas).)

We made a further design decision that the JSON sent in to Snowplow should report the exact JSON Schema that could be used to validate it. Rather than embed the JSON Schema inside the JSON, which would be extremely wasteful of space, we came up with a convenient short-hand that looked like this:

```json
{
	"schema": "iglu:com.channel2.vod/video_played/jsonschema/1-0-0",
	"data":	{
		"length": 213,
		"id":     "hY7gQrO"
	}
}
```

We called this format a [self-describing JSON](Self-Describing-JSONs-and-JSON-Schemas).

Next, we needed somewhere to store JSON Schemas like `video_played` above - a home for schemas where:

1. Developers and analysts could refer back to the schema to help with analytics instrumenting and data analysis
2. Snowplow could retrieve the schema in order to validate that the incoming events indeed conformed to the schemas that they claimed to represent
3. Snowplow could retrieve the schema to support converting the incoming events into other formats, such as Redshift database tables
4. Developers could upload new versions of the schema (with analysts' oversight)

It became obvious that we needed some kind of "registry" or "repository" of schemas.

## Our requirements for a schema repository system

As we worked more with JSON Schema in Snowplow we were able to define some key requirements for this "schema repository system":

1. It must store schemas in **semantic namespaces** - the storage taxonomy should support the four elements (vendor, name, format, version) we had identified for [[Self-describing JSONs and JSON Schemas]]
2. It must allow schemas to be stored **privately** - because many companies regard their data models as commercially sensitive IP
3. It must support a **central repository** of publically available schemas - similar to how [RubyGems.org] [rubygems] or [Maven Central] [maven-central] host publically available Ruby gems or Java libraries
4. It must be **de-centralized** - meaning that a user can self-host this schema repository system end-to-end, even replacing or ignoring the central repository if they want
5. It must be **storage-agnostic** - so that repositories can be embedded inside software, hosted over HTTP(S), stored in private Amazon S3 buckets and so on
6. It must support **efficient schema resolution** - in other words, a client library should be able to track down a schema from all the available repositories with a minimum of lookups, and then cache that schema for subsequent use

With this laundry list of requirements, we started to look at what open-source software was already available.

## Prior art

We looked to see if there were any existing solutions around schema registries or repositories for JSON Schema or other schema systems.

We found very little in the way of schema systems for JSON Schema or XML: for JSON Schema we only found this static repository [sample-json-schemas] [sample-json-schemas] by Francis Galiegue, one of the JSON Schema authors. Googling for "XML schema repository" turned up very little: only [xml.org] [xml-org], but this seemed to be article-oriented rather than machine-readable.

By contrast, the Apache Avro community seemed ahead of the pack. We found two projects to develop machine-readable schema repositories for Avro:

* A community-wide effort to build a [RESTful schema repository for Avro] [avro-1124]
* An [Avro schema registry from LinkedIn] [camus-schema-registry] to support their Kafka->HDFS pipeline (which is called Camus)

The main differences we could ascertain between our requirements and the Avro efforts were as follows:

1. Obviously the Avro focus versus our JSON Schema requirements
2. The Avro efforts seemed to assume that each user would install one, private schema repository. We envisage a de-centralized set of private schema repositories plus a central public repository - so fundamentally resolving schemas from N repositories, not 1
3. The Avro community does not seem to have a semantic versioning approach to schemas like [[SchemaVer]]. This would make reasoning about schema-data compatibility difficult and 

Given these differences, we decided to take the learnings from the Avro community and start work on our own repository technology designed to meet our specific requirements: Iglu.

## Read more

If you've made it this far, why not check out:

* [[Iglu technical documentation]]
* [[Snowplow Iglu case study]]

[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki
[json-schema]: http://json-schema.org/
[flexible-schemas-post]: http://snowplowanalytics.com/blog/2014/06/06/making-snowplow-schemas-flexible-a-technical-approach/

[rubygems]: http://rubygems.org/
[maven-central]: http://search.maven.org/

[sample-json-schemas]: https://github.com/fge/sample-json-schemas
[xml-org]: http://www.xml.org/

[avro-1124]: https://issues.apache.org/jira/browse/AVRO-1124
[camus-schema-registry]: https://github.com/linkedin/camus/tree/master/camus-schema-registry
