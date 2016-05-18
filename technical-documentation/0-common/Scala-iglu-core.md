<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Scala Iglu Core

Scala Iglu Core currently consists of three data structures fundamental for all Iglu applications:

* SchemaKey
* SchemaVer
* SchemaCriterion

These simple data structures and related functions for parsing and validation must be implemented in any Iglu core library for other programming languages. More detailed explanation can be found on [[Iglu-core]] wiki page.

## Scala-specific features

Also, scala-core provides few more auxiliary data structures and type classes specific for Scala language, making use of core structures more convenient and type-safe.
Usage and implementation of these type classes as well as implementation of similar features for other languages are completely optional (if make sense for other languages at all).

Type classes:

* SelfDescribing
* InnateSelfDescribing
* NormalizeData
* NormalizeSchema
* ToData
* ToSchema

Data structures:

* SelfDescribingData
* SelfDescribingSchema

### SelfDescribing

Weakest type class, which instance states that SchemaKey can be extracted from some entity of type `E` and nothing more.
`E` in most cases is just some JSON base trait (like [json4s][json4s] JValue or [circe][circe] Json), but also it can be Thrift, SQL Row or even case class.
Primary method is `getSchemaKey(entity: E): Option[SchemaKey]`

### InnateSelfDescribing

Supreme type class. Behavior defined by it can be best described by its primary method `attachSchemaKey(entity: E, schemaKey: SchemaKey): E`.
Beside of actual ability to attach `SchemaKey` one should notice that entity remains same type `E` as before.
Thus `E` is *innate* Self-describing.
On the other side, any type with `InnateSelfDescribing` type class instance is automatically able to extract `SchemaKey` from its values.

To better distinguish `SelfDescribing` and `InnateSelfDescribing` behaviors its better to understand where they're applied.

* `InnateSelfDescribing` is useful in applications where we need to construct Self-describing entities (in other words, we need to inject `SchemaKey`). These applications include: Tracking SDKs and Schema-derivation tools.
* `SelfDescribing` is useful in applications where we're deconstructing [data](Self-Describing-JSONs) or [Schemas](Self-describing-JSON-Schemas) (in other words we need to extract `SchemaKey`). These applications can be anything where we need to validate, filter or shred entities.

Easy to notice that `SelfDescribing` is more widely applicable. That's why it is "weakest" type class, which means it makes less assumptions about data and therefore easier to implement than `InnateSelfDescribing`.

## Generality

Type classes is advanced Scala technique. Basically, by instantiating type class trait parametrized by some concrete type `E` you're defining behavior for this type `E` (let's say `JValue`).
In our case this behavior is `extracting SchemaKey` and `attaching SchemaKey`.
But what is more important that as with usual instances, you can provide several type class instances parametrized by `JValue` type, which means instances of `JValue` can `extract SchemaKey` by different ways.

You probably already noticed that described above entities (`SchemaKey`, `SchemaVer`, `SchemaCriterion`, `SelfDescribing`, `InnateSelfDescribing` are completely detached from what they represent: [Schema](Self-describing-JSON-Schemas) or [data](Self-describing-JSONs) described by Schema.
For example, for following two JSONs we need to use different instances of `InnateSelfDescribing` (or `SelfDescribing` if you just want to extract key):

```json
{
	"self": {
		"vendor": "com.acme",
		"name": "keyvalue",
		"format": "jsonschema",
		"version": "1-0-0"
	},
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"value": { "type": "string" }
	}
}
```

and

```json
{
    "schema": "iglu:com.acme/keyvalue/jsonschema/1-0-0",
    "data": {
        "key": "id",
        "value": "abcdef"
    }
}
```

Both of these examples bear same schema key: `SchemaKey("com.acme", "keyvalue", "jsonschema", SchemaVer(1,0,0))`.
But obviously different logic (and hence type class instances) need to be used to extract it.

There's two suggestions to eliminate confusion and increase compile-time reliance:

* import one explicit type class instance for Schema or for instance
* use container types

## Container types

Container types `SelfDescribingData` and `SelfDescribingSchema` are basically pairs of SchemaKey and its content (either data or Schema itself).
Using it you can be sure that some compile-time unknown `JValue` will not accidentally turn into JSON Schema and you can safely pass around `InnateSelfDescribingSchema` and `InnateSelfDescribingData`.

To add even more reliability you can mark your instances of `InnateSelfDescribing` as `ToData` or `ToSchema` and have `toData` or `toSchema` methods respectively.
Using this methods feels much more safe than simply invoke `getSchemaKey` because it is actually impossible to have in scope `InnateSelfDescribing` instance marked as `ToSchema` and invoke `toData`.

Last two type classes related to container types are: `NormalizeData` and `NormalizeSchema`.
Having these defined in scope you can bring back container types to its original form:

```scala
val InnateSelfDescribingSchema = parseJson("""{
	"self": {
		"vendor": "com.acme",
		"name": "keyvalue",
		"format": "jsonschema",
		"version": "1-0-0"
	},
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"value": { "type": "string" }
	}
}""")
val key = SchemaKey("com.acme", "keyvalue", "jsonschema", SchemaVer(1,0,0))
val simpleSchema = parseJson("""{
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"value": { "type": "string" }
	}
}""")
// We can be sure it won't be rendered as data
InnateSelfDescribingSchema(key, simpleSchema).normalize == InnateSelfDescribingSchema
```

## Examples

All example implementations of type class instances and all other features of Iglu Scala Core can be found in test suite.

<a name="setup" />
## Setup

Scala Iglu Core can be used as a dependency in Scala and Java projects.
Artifact has been compiled for Scala 2.10 and 2.11. The current version is 0.1.0.

Scala Iglu Core is published to Maven Central and can be added to SBT-project using following configuration:

```scala
// Dependency
val igluClient = "com.snowplowanalytics" %% "iglu-core"  % "0.1.0"
```

The current version of the Iglu Core is 0.1.0.

As well as core entities we also have published instances for Iglu Core type classes for several most popular libraries. 
So if you are using some particular JSON library, you can add corresponding Iglu implementation. 
Currently we support following:

```scala
val igluCirce = "com.snowplowanalytics" %% "iglu-core-circe"  % "0.1.0"
val igluJson4s = "com.snowplowanalytics" %% "iglu-core-json4s"  % "0.1.0"
```

All of above artifacts have same version as Iglu Core and should be compatible across all source-compatible versions of their dependencies.


Back to [[Iglu core]].

[circe]: http://circe.io
[json4s]: http://json4s.org/
[snowplow-maven]: http://maven.snplow.com
