<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU CLIENTS**](Iglu clients) > Scala client

This page refers to version 0.5.0 of the Iglu Scala client.

## Contents

- 1. [Overview](#overview)  
- 2. [Initialization](#init)  
  - 2.1 [Direct initialization](#direct-init)
  - 2.2 [JSON-based initialization](#json-init)

<a name="overview" />

## 1. Overview

The [Iglu Scala client](https://github.com/snowplow/iglu-scala-client) allows you to resolve JSON Schemas from embedded and remote repositories. It does not yet let you write to repositories in any way (e.g. you can't publish new schemas to an Iglu repository).

This client library should be straightforward to use if you are comfortable with Scala development; familiarity with [JSON Schema] [json-schema] and the [Jackson JSON library] [jackson-lib] for Java are both helpful but non-essential.

<a name="init" />

## 2 Initialization

Assuming you have completed the [[Scala client setup]] for your Scala project, you are now ready to initialize the Scala client.

<a name="direct-init" />

### 2.1 Direct initialization

For now, all interactions are handled through the Scala client's `Resolver` case class.
You can instantiate it with following code.

```scala
import com.snowplowanalytics.iglu.client._
import com.snowplowanalytics.iglu.client.repositories.HttpRepositoryRef
val igluCentral = RepositoryRefConfig("Iglu central", 0, "com.snowplowanalytics")
val httpRepository = HttpRepositoryRef(igluCentral, "http://iglucentral.com")
val resolver = Resolver(500, List(httpRepository))
```

That's it - you now have a `Resolver` configured similar to our [example configuration][resolver-example].

<a name="json-init" />

### 2.2 JSON-based initialization

Scala Iglu Client uses Json4s library to work with JSON and scalaz to handle errors.
You can initialize `Resolver` with configuration based on plain JSON.

```scala
import scalaz.Validation
import org.json4s.jackson.parseJson
import com.snowplowanalytics.iglu.client.Resolver

val jsonConfiguration: JValue = parseJson("""
|{
|  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-2",
|  "data": {
|    "cacheSize": 500,
|    "repositories": [
|      {
|        "name": "Iglu Central",
|        "priority": 0,
|        "vendorPrefixes": [ "com.snowplowanalytics" ],
|        "connection": {
|          "http": {
|            "uri": "http://iglucentral.com"
|          }
|        }
|      }
|    ]
|  }
|}""".stripMargin)

val resolver: Validation[String, Resolver] = Resolver.parse(jsonConfiguration)
```

[Back to top](#top)

[resolver-example]: https://github.com/snowplow/iglu/wiki/Iglu-client-configuration#standard-configuration
