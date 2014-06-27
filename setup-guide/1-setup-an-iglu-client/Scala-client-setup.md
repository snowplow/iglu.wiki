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

The Scala client has been compiled against Scala 2.10.

[Back to top](#top)

<a name="dependencies" />
### 2.2 Dependencies

To minimize jar bloat, we have tried to keep external dependencies to a minimum. The main dependencies are on Jackson and JSON Schema-related libraries.

Unfortunately, the first release of the Scala client has a dependency on an as-yet-unreleased version of [json4s] [json4s-repo]. Until this is published, please follow these manual steps to publish the relevant json4s version locally:

```
$ git clone https://github.com/json4s/json4s.git
$ cd json4s
$ git checkout -t origin/scala_2.10
$ sbt publish-local
```

[Back to top](#top)

<a name="setup" />
## 3. Setup

<a name="hosting" />
### 3.1 Hosting

The Scala client is published to Snowplow's [hosted Maven repository] [maven-snplow], which should make it easy to add it as a dependency into your own Java app.

The current version of the Scala client is 0.1.0.

<a name="sbt" />
### 3.2 SBT

The Snowplow Java Tracker is also usable from Scala. Add this to your SBT config:

```scala
// Resolvers
val snowplowRepo = "SnowPlow Repo" at "http://maven.snplow.com/releases/"

// Dependency
val snowplowTracker = "com.snowplowanalytics"  % "iglu-scala-client"  % "0.1.0"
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
    compile 'com.snowplowanalytics:iglu-scala-client:0.1.0'
}
```

Done? Now read the [Scala client API](Scala-client) to start using the Scala client.

[Back to top](#top).
[Back to Iglu setup](Setting-up-Iglu).

[maven-snplow]: http://maven.snplow.com
[json4s-repo]: https://github.com/json4s/json4s
