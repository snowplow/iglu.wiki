To simplify setting up and running Iglu, the Snowplow Analytics team provide public hosting for some of the Iglu sub-components. These hosted assets are publically available through:

* Snowplow's [snowplow-generic] [bintray] public Bintray repository
* Appropriate programming language-specific package repositories (e.g. Maven, CocoaPods)

**Disclaimer: While Snowplow Analytics Ltd will make every reasonable effort to host these assets, we will not be liable for any failure to provide this service. All of the source code for the hosted assets listed below is freely available through Snowplow's [snowplow] [github-org] GitHub organization, and you are encouraged to build these assets from source yourselves.** 

The **current versions** of the assets hosted by the Snowplow Analytics team are as follows:

## 1. Clients

No hosted assets currently.

## 2. Repositories

### 2.1 Scala Repo Server

The Scala Repository Server is packaged as a fat jarfile:

    s3://iglu-hosted-assets/2-repositories/scala-repo-server/iglu-server-0.1.0

Right-click on this [Download link] [scala-repo-server-dl] to save it down locally via CloudFront CDN.

## See also

As well as these hosted assets for running Iglu, the Snowplow Analytics team also make code components and libraries available through Ruby and Java artifact repositories.

Please see the [[Artifact repositories]] wiki page for more information.

[bintray]: https://bintray.com/snowplow/snowplow-generic

[iglu-repo]: https://github.com/snowplow/iglu
[snowplow-org]: https://github.com/snowplow
[scala-repo-server-dl]: http://d3usn368cyagrg.cloudfront.net/2-repositories/scala-repo-server/iglu-server-0.1.0
