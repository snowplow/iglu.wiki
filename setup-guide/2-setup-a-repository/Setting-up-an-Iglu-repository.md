<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > Setting up an Iglu repository

An Iglu repository acts as a store of data schemas (currently JSON Schemas only). Hosting JSON Schemas in an Iglu repository allows you to use those schemas in Iglu-capable systems such as [Snowplow] [snowplow-wiki].

So far we support two types of Iglu repository:

1. **Hosted Repositories** - essentially websites containing schemas which an Iglu client can query over HTTP
2. **Embedded Repositories** - which are embedded in a piece of software (typically alongside an Iglu client)

[[Iglu Central]] is an example of a hosted repository.

<a name="choose" />
## 1. Choose a repository technology

We currently have two Iglu "repo" technologies available for deploying your Iglu repository:

| **Repository**                                 | **Category** | **Description**                                            | **Status**       |
|:-----------------------------------------------|:-------------|:-----------------------------------------------------------|:-----------------|
| [Static repo server](Static-repo-server-setup) | Hosted       | An Iglu repository server structured as a static website   | Production-ready |
| [JVM-embedded repo](JVM-embedded-repo-setup)   | Embedded     | An Iglu repository embedded in a Java or Scala application | Production-ready |

<a name="setup" />
## 2. Setup your repository technology

1. [Setup a static repo server](Static-repo-server-setup)
2. [Setup a JVM-embedded repo](JVM-embedded-repo-setup)

## 3. Update your Iglu client configuration

Next, update your Iglu client configuration so that it can resolve your new repository.

Given a standard Iglu client configuration:

```json
{
  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0",
  "data": {
    "cacheSize": 500,
    "repositories": [
      {
        "name": "Iglu Central",
        "priority": 0,
        "vendorPrefixes": [ "com.snowplowanalytics" ],
        "connection": {
          "http": {
            "uri": "http://iglucentral.com"
          }
        }
      }
    ]
  }
}
```

You can update this to include your new repository

## 4. Hosting a mirror or private clone of Iglu Central

Alternatively, if you want to setup a mirror or private clone of Iglu Central, consult the [Iglu Central setup guide](Iglu-Central-setup).

Back to [Iglu setup](Setting-up-Iglu).

[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki
