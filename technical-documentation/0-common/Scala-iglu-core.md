<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Scala Iglu Core

Scala Iglu Core currently consists of following data structures fundamental for all Iglu applications:

* SchemaKey
* SchemaMap
* SchemaVer
* SchemaCriterion
* SelfDescribingData
* SelfDescribingJson

These simple data structures and related functions for parsing and validation must be implemented in any Iglu core library for other programming languages. More detailed explanation can be found on [[Iglu-core]] wiki page.

## Scala-specific features

Also, scala-core provides few auxiliary type classes specific for Scala language, making use of core structures more convenient and type-safe.
Usage and implementation of these type classes as well as implementation of similar features for other languages are completely optional (if make sense for other languages at all).

Type classes:

* NormalizeData
* NormalizeSchema
* ToData
* ToSchema

## Generality

Type classes is advanced Scala technique. By instantiating type class trait parametrized by some concrete type `E` you're defining behavior for this type `E` (let's say `JValue`).
In our case this behavior is `extracting SchemaKey/SchemaMap` and `attaching SchemaKey/SchemaMap`.
But what is more important that as with usual instances, you can provide several type class instances parametrized by `JValue` type, which means instances of `JValue` can be implemented independently from artifact provided by Snowplow.


## Container types

Container types `SelfDescribingData` and `SelfDescribingSchema` are basically pairs of `SchemaKey` or `SchemaMap` and its content (either data or Schema itself).
Using it you can be sure that some compile-time unknown `JValue` will not accidentally turn into JSON Schema and you can safely pass it around knowing what's inside this `JValue`.

## Examples

All example implementations of type class instances and all other features of Iglu Scala Core can be found in test suite.

<a name="setup" />

## Setup

Scala Iglu Core can be used as a dependency in Scala and Java projects.
Artifact has been compiled for Scala 2.10, 2.11, 2.12. The current version is 0.2.0.

Scala Iglu Core is published to Maven Central and can be added to SBT-project using following configuration:

```scala
// Dependency
val igluClient = "com.snowplowanalytics" %% "iglu-core"  % "0.2.0"
```

The current version of the Iglu Core is 0.2.0.

As well as core entities we also have published instances for Iglu Core type classes for several most popular libraries. 
So if you are using some particular JSON library, you can add corresponding Iglu implementation. 
Currently we support following:

```scala
val igluCirce = "com.snowplowanalytics" %% "iglu-core-circe"  % "0.2.0"
val igluJson4s = "com.snowplowanalytics" %% "iglu-core-json4s"  % "0.2.0"
```

All of above artifacts have same version as Iglu Core and should be compatible across all source-compatible versions of their dependencies.

<a name="usage" />

## Usage

Iglu Scala Core provides all its features with two imports:

```scala
// All AST-independent entities such as SchemaKey, SchemaMap, SelfDescribingData etc
import com.snowplowanalytics.iglu.core._

// All AST-related functionality to parse and transform above entities
import com.snowplowanalytics.iglu.core.json4s.implicits._
// OR
import com.snowplowanalytics.iglu.core.circe.implicits._
```

`json4s` artifact compiled against Json4s 3.2.11. `circe` artifact compiled against Circe 0.8.0.
If these versions don't match ones used in your code-base - you can simply extend type classes provided by core to avoid binary incompatibility.


Back to [[Iglu core]].

[circe]: http://circe.io
[json4s]: http://json4s.org/
[snowplow-maven]: http://maven.snplow.com
