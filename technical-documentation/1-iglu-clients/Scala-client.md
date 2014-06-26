<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU CLIENTS**](Iglu clients) > Scala client

This page refers to version 0.1.0 of the Iglu Scala client.

## Contents

- 1. [Overview](#overview)  
- 2. [Initialization](#init)  
  - 2.1 [Importing the library](#importing)
  - 2.2 [Direct initialization](#direct-init)
  - 2.3 [JSON-based initialization](#json-init)

<a name="overview" />
## 1. Overview

The [Iglu Scala client](https://github.com/snowplow/iglu-scala-client) allows you to resolve JSON Schemas from embedded and remote repositories. It does not yet let you write to repositories in any way (e.g. you can't publish new schemas to an Iglu repository).

This client library should be straightforward to use if you are comfortable with Scala development; familiarity with [JSON Schema] [json-schema] and the [Jackson JSON library] [jackson-lib] for Java are both helpful but non-essential.

<a name="init" />
## 2 Initialization

Assuming you have completed the [[Scala client setup]] for your Scala project, you are now ready to initialize the Scala client.

Rest of guide to come.

Back to [[Iglu clients]].

<a name="importing" />
### 2.1 Importing the library

For now, all interactions are handled through the Scala client's `Resolver` case class.

Import the Scala client's `Resolver` into your Scala code like so:

```scala

```

That's it - you are now ready to initialize a `Resolver` instance. There are two ways of doing so:

1. Directly initialize a `Resolver` instance
2. Use the `parse` method in the `Resolver` singleton to initialize a `Resolver` instance from a JSON configuration

<a name="direct-init" />
### 2.2 Direct initialization

Section to come.

<a name="direct-init" />
### 2.3 JSON-based initialization

Section to come.

[Back to top](#top)
