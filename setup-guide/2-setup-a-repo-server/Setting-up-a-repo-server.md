<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > Setting-up-a-repo-server

An Iglu repo server acts as a schema repository for data schemas. Host an Iglu repo server to:

1. Use your own schemas in Iglu-capable systems such as [Snowplow] [snowplow-wiki], _and/or_:
2. Create a mirror or private clone of [[Iglu Central]]

<a name="choose" />
## 1. Choose a repo server

There is currently only one Iglu repo server technology available for setup:

| **Repo server**                                | **Description**                                          | **Status**       |
|:-----------------------------------------------|:---------------------------------------------------------|:-----------------|
| [Static repo server](Static-repo-server-setup) | An Iglu repository server structured as a static website | Production-ready |

<a name="setup" />
## 2. Setup your repo server

1. [Setup a static repo server](Static-repo-server-setup)

## 3. Hosting a mirror or private clone of Iglu Central

If you want to setup a mirror or private clone of Iglu Central, consult the [Iglu Central setup guide](Iglu-Central-setup).

Back to [Iglu setup](Setting-up-Iglu).

[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki
