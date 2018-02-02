<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Iglu clients

Iglu clients are used for interacting with Iglu server repos and for resolving schemas in embedded and remote Iglu schema repositories.

<a name="architecture" />

## Technical architecture

In this diagram we show an Iglu client resolving a schema from Iglu Central, one embedded repository and a further two remote HTTP repositories:

![iglu-clients-img] [iglu-clients-img]

For more information on the rules governing resolving schemas from multiple repositories, see [[Schema resolution]].

<a name="choose" />

## 2. Available Iglu clients

There are currently two Iglu client libraries implemented:

| **Repo server**  | **Description**                                          | **Status**       |
|:-----------------|:---------------------------------------------------------|:-----------------|
| [[Scala client]] | An Iglu client and resolver for Scala (2.10 and 2.11)    | Production-ready |
| [[Objc client]]  | An Iglu client and resolver for OSX (10.9+) & iOS (7+)   | Production-ready |
| [[Ruby client]]  | An Iglu client and resolver for Ruby and JRuby           | Production-ready |

Back to [[Iglu technical documentation]].

[iglu-clients-img]: technical-documentation/images/iglu-clients.png
