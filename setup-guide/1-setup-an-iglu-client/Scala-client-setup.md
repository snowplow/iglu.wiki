<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP AN IGLU CLIENT**](Setting-up-an-Iglu-client) > Scala client setup

## Contents

- 1. [Overview](#overview)  
- 2. [Integration options](#integration-options)
  - 2.1 [Tracker compatibility](#compatibility)  
  - 2.2 [Dependencies](#dependencies)
- 3. [Setup](#setup)
  - 3.1 [Hosting](#hosting)
  - 3.2 [Maven](#maven)
  - 3.3 [Gradle](#gradle)
  - 3.4 [SBT](#sbt)

<a name="overview" />
## 1. Overview

The [Scala client](https://github.com/snowplow/iglu-scala-client) is an Iglu client and schema resolver implemented in Scala.

Setting up the Scala client to use from your own code is straightforward.

Ready? Let's get started.

[Back to top](#top)

<a name="integration-options" />
## 2. Integration options

<a name="compatibility" />
### 2.1 Client compatibility

The Scala client has been compiled against Scala 2.10 and 2.11. However, it has a [scalaz 7.0][scalaz] dependency, which means if your project using Scala 2.11 and scalaz as well you need to use [binary-compatible][scalaz-maven] version of scalaz (7.0.8 is most recent).

[Back to top](#top)

<a name="dependencies" />
### 2.2 Dependencies

To minimize jar bloat, we have tried to keep external dependencies to a minimum. The main dependencies are on Jackson and JSON Schema-related libraries.

[Back to top](#top)

<a name="setup" />
## 3. Setup

<a name="hosting" />
### 3.1 Hosting

The Scala client is published to Snowplow's [hosted Maven repository] [maven-snplow], which should make it easy to add it as a dependency into your own Java app.

The current version of the Scala client is 0.4.0.

<a name="sbt" />
### 3.2 SBT

The Snowplow Java Tracker is also usable from Scala. Add this to your SBT config:

```scala
// Resolvers
val snowplowRepo = "SnowPlow Repo" at "http://maven.snplow.com/releases/"

// Dependency
val snowplowTracker = "com.snowplowanalytics"  % "iglu-scala-client"  % "0.4.0"
```

<a name="gradle" />
### 3.3 Gradle

If you are using Gradle instead of SBT, then add our Maven repository in your `build.gradle` file:

```groovy
repositories {
    ...
    maven {
        url "http://maven.snplow.com/releases"
    }
}
```

Then add into the same file:

```groovy
dependencies {
    ...
    // Snowplow Java Tracker
    compile 'com.snowplowanalytics:iglu-scala-client:0.4.0'
}
```

Done? Now read the [Scala client API](Scala-client) to start using the Scala client.

[Back to top](#top).
[Back to Iglu setup](Setting-up-Iglu).

[maven-snplow]: http://maven.snplow.com
[json4s-repo]: https://github.com/json4s/json4s
[scalaz]: https://github.com/scalaz/scalaz
[scalaz-maven]: http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.scalaz%22%20AND%20a%3A%22scalaz_2.11%22