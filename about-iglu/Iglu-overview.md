Iglu is a schema repository for **[JSON Schema] [json-schema]** from the team at **[Snowplow Analytics] [snowplow-website]**. A schema repository (sometimes called a registry) is like npm or Maven or git but holds data schemas instead of software or code.

Iglu is used extensively in **[Snowplow] [snowplow-wiki]**. For an explanation of how we came to build Iglu, check out **[[origins of Iglu]]**.

## Intended audience

This wiki is the main source of documentation for:

* **Analysts** looking to make use of Iglu in conjunction with **[Snowplow] [snowplow-wiki]**
* **Developers** looking to integrate Iglu into their own projects

## Iglu technology 101

Iglu consists of two key components:

1. **[[Clients]]** that can resolve schemas from one or more embedded or remote Iglu repositories
2. **[[Servers]]** that can host a remote Iglu repository

We also operate **[[Iglu Central]]**, which is like RubyGems.org or Maven Central but for storing publically-available JSON Schemas.

At this time, Iglu only supports **[self-describing JSON Schemas](self-describing schemas)** that use **[[SchemaVer]]**.

### More information

For documentation geared towards business, product and analytics folk, please see the [Snowplow website](http://snowplowanalytics.com).

This wiki is the main source of documentation for **analysts** and **developers** working with (or contributing to) the Iglu project. Sections include:
* [[About Iglu|Iglu-overview]](this section) - introducing Iglu, why we built it and what it does
* [[Project and Community|Iglu-project-and-community]] - the open-source project, our community and how to contribute
* [[Setup Guide|Setting-up-Iglu]] - a step-by-step guide to setting up and running Iglu
* [[Technical Documentation|Iglu-technical-documentation]] - technical documentation on Iglu

[json-schema]: http://json-schema.org/
[snowplow-website]: http://snowplowanalytics.com
[snowplow-repo]: https://github.com/snowplow/snowplow
[snowplow-wiki]: https://github.com/snowplow/snowplow/wiki
[iglu-central-repo]: https://github.com/snowplow/iglu-central

[snowplow-schema-post]: http://snowplowanalytics.com/blog/2014/06/06/making-snowplow-schemas-flexible-a-technical-approach/
[self-desc-jsons]: http://snowplowanalytics.com/blog/2014/05/15/introducing-self-describing-jsons/
[schemaver]: http://snowplowanalytics.com/blog/2014/05/13/introducing-schemaver-for-semantic-versioning-of-schemas/

[iglu-central]: http://iglucentral.com

[techdocs-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/techdocs.png
[setup-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/setup.png
[roadmap-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/roadmap.png
[contributing-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/contributing.png

[techdocs]: https://github.com/snowplow/iglu/wiki/Iglu-technical-documentation
[setup]: https://github.com/snowplow/iglu/wiki/Setting-up-Iglu
[roadmap]: https://github.com/snowplow/iglu/wiki/Product-roadmap
[contributing]: https://github.com/snowplow/iglu/wiki/Contributing

[talk-to-us]: https://github.com/snowplow/snowplow/wiki/Talk-to-us
