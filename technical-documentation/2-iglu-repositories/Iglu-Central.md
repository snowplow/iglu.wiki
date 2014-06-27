<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > JVM-embedded repo

Iglu Central ([http://iglucentral.com] [iglucentral-website]) is a public repository of JSON Schemas hosted by [Snowplow Analytics Ltd] [snowplow-website].

As far as we know, Iglu Central is the first public **machine-readable** schema repository - all prior efforts we have seen are human-browsable directories of articles about schemas (e.g. [schema.org] [schema-org]).

Think of Iglu Central as like [RubyGems.org] [rubygems-org] or [Maven Central] [maven-central] but for storing publically-available JSON Schemas.

<a name="available" />
## Technical architecture

Under the covers, Iglu Central is built and run as a [static Iglu repository](Static-repo), hosted on Amazon S3.

[[/technical-architecture/images/iglu-central.png|alt=Iglu Central|align=center]]

![iglu-central-img] [iglu-central-img]

The [deployment process](Iglu-Central-setup) for Iglu Central is documented on this wiki in case a user wants to setup a public mirror or private instance of Iglu Central.

Iglu Central is available for view at [http://iglucentral.com] [iglucentral-website]. Although Iglu Central is primarily designed to be consumed by [[Iglu clients]], the root index page for Iglu Central links to all schemas currently hosted on Iglu Central.

<a name="schemas" />
## Existing and new schemas

The schemas for Iglu Central are stored in GitHub, in [snowplow/iglu-central] [iglucentral-github].

If you would like to contribute new schemas for Iglu (perhaps for use with Snowplow), then please check out [[Contributing to Iglu Central]].

Back to [[Iglu repositories]].

[iglucentral-website]: http://iglucentral.com/
[iglucentral-github]: https://github.com/snowplow/iglu-central
[snowplow-website]: http://snowplowanalytics.com/

[schema-org]: http://schema.org/
[rubygems-org]: http://rubygems.org/
[maven-central]: http://central.maven.org

[technical-architecture-img]: technical-architecture/images/iglu-central.png
