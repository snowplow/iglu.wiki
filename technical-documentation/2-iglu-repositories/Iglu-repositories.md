<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Iglu repositories

An Iglu repository acts as a store of data schemas (currently JSON Schemas only). Hosting JSON Schemas in an Iglu repository allows you to use those schemas in Iglu-capable systems such as [Snowplow] [snowplow-wiki].

<a name="architecture" />
## Technical architecture

So far we support two types of Iglu repository:

1. **Remote repositories** - essentially websites containing schemas which an Iglu client can query over HTTP
2. **Embedded repositories** - which are embedded in a piece of software (typically alongside an Iglu client)

In this diagram we show an Iglu client resolving a schema from Iglu Central, one embedded repository and a further two remote HTTP repositories:

![iglu-repos-img] [iglu-repos-img]

<a name="available" />
## Available Iglu repositories

We currently have two Iglu "repo" technologies available for deploying your Iglu repository - follow the links to find out more:

| **Repository**                           | **Category** | **Description**                                            | **Status**       |
|:-----------------------------------------|:-------------|:-----------------------------------------------------------|:-----------------|
| [Static repo](Static-repo)               | Remote       | An Iglu repository server structured as a static website   | Production-ready |
| [JVM-embedded repo](JVM-embedded-repo)   | Embedded     | An Iglu repository embedded in a Java or Scala application | Production-ready |
| [Scala repo](Scala-repo)    | Remote | An Iglu repository server structured as a RESTful API            | Not production-ready |

<a name="iglu-central" />
## Iglu Central

Iglu Central ([http://iglucentral.com] [iglucentral-website]) is a public repository of JSON Schemas hosted by [Snowplow Analytics] [snowplow-website]. For more information on its technical architcture, see [[Iglu Central]].

Back to [[Iglu technical documentation]].

[iglu-repos-img]: technical-documentation/images/iglu-repos.png
[iglucentral-website]: http://iglucentral.com/
[snowplow-website]: http://snowplowanalytics.com/
[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki