<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP AN IGLU CLIENT**](Setting-up-an-Iglu-client) > Scala client setup

## Contents

- 1. [Overview](#overview)  
- 2. [Dependencies](#dependencies)
- 3. [Setup](#setup)
  - 3.1 [Hosting](#hosting)
  - 3.2 [SBT](#sbt)
  - 3.3 [Gradle](#gradle)

<a name="overview" />

## 1. Overview

The [Scala client](https://github.com/snowplow/iglu-scala-client) is an Iglu client and schema resolver implemented in Scala.

Setting up the Scala client to use from your own code is straightforward.
For actual examples of initialization you can look at [[Scala client]] page.

[Back to top](#top)

<a name="integration-options" />

## 2. Integration options

To minimize jar bloat, we have tried to keep external dependencies to a minimum. The main dependencies are on Jackson and JSON Schema-related libraries.

[Back to top](#top)

<a name="setup" />

## 3. Setup

<a name="hosting" />

### 3.1 Hosting

The Scala client is published to Snowplow's [hosted Maven repository][maven-snplow], which should make it easy to add it as a dependency into your own Java app.

The current version of the Scala client is 1.0.2.

<a name="sbt" />

### 3.2 SBT

Add this to your SBT config:

```scala
// Dependency
val igluClient = "com.snowplowanalytics" %% "iglu-scala-client"  % "1.0.2"
```

<a name="gradle" />

### 3.3 Gradle

Add into `build.gradle`:

```groovy
dependencies {
    ...
    // Iglu client
    compile 'com.snowplowanalytics:iglu-scala-client:0.4.0'
}
```

Done? Now read the [Scala client API](Scala-client) to start using the Scala client.

[Back to top](#top).
[Back to Iglu setup](Setting-up-Iglu).

[maven-snplow]: http://maven.snplow.com
[json4s-repo]: https://github.com/json4s/json4s
[scalaz-maven]: http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.scalaz%22%20AND%20a%3A%22scalaz_2.11%22
