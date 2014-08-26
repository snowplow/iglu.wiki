<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > Setting up an Iglu repository

So far we support two types of Iglu repository:

1. **Remote repositories** - essentially websites containing schemas which an Iglu client can query over HTTP
2. **Embedded repositories** - which are embedded in a piece of software (typically alongside an Iglu client)

[[Iglu Central]] is an example of a hosted repository.

<a name="choose" />
## 1. Choose a repository technology

We currently have two Iglu "repo" technologies available for deploying your Iglu repository - follow the links to find out more:

| **Repository**                           | **Category** | **Description**                                            | **Status**       |
|:-----------------------------------------|:-------------|:-----------------------------------------------------------|:-----------------|
| [Static repo](Static-repo)               | Remote       | An Iglu repository server structured as a static website   | Production-ready |
| [JVM-embedded repo](JVM-embedded-repo)   | Embedded     | An Iglu repository embedded in a Java or Scala application | Production-ready |
| [Scala repository server](Scala-repo)    | Remote       | An Iglu repository server structured as a RESTful API      | Not production-ready  |

<a name="setup" />
## 2. Setup your repository technology

1. [Setup a static repo](Static-repo-setup)
2. [Setup a JVM-embedded repo](JVM-embedded-repo-setup)
3. [Setup a Scala repository server](Setting-up-the-Scala-repository-server)

<a name="client-config" />
## 3. Update your Iglu client configuration

Next, update your Iglu client configuration so that it can resolve your new repository.

For details on how to do this, check out the page on [[Iglu client configuration]].

## 4. Hosting a mirror or private clone of Iglu Central

Alternatively, if you want to setup a mirror or private clone of Iglu Central, consult the [Iglu Central setup guide](Iglu-Central-setup).

Back to [Iglu setup](Setting-up-Iglu).

[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki
