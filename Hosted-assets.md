To simplify setting up and running Iglu, the Snowplow Analytics team provide public hosting for some of the Iglu sub-components. These hosted assets are publically available through Amazon Web Services (CloudFront and S3), and using them is free for Snowplow community members.

As we release new versions of these assets, we will leave old versions unchanged on their existing URLs - so you won't have to upgrade your own Iglu installation or deployment processes unless you want to.

**Disclaimer: While Snowplow Analytics Ltd will make every reasonable effort to host these assets, we will not be liable for any failure to provide this service. All of the hosted assets listed below are freely available via [our GitHub repository] [iglu-repo] and you are encouraged to host them yourselves.** 

The **current versions** of the assets hosted by the Snowplow Analytics team are as follows:

## 1. Clients

No hosted assets currently.

## 2. Repositories

### 2.1 Scala Repo Server

The Scala Repository Server is packaged as a fat jarfile:

    s3://snowplow-hosted-assets/2-collectors/scala-stream-collector/snowplow-stream-collector-0.1.0

Right-click on this [Download link] [scala-repo-server-dl] to save it down locally via CloudFront CDN.

## See also

As well as these hosted assets for running Iglu, the Snowplow Analytics team also make code components and libraries available through Ruby and Java artifact repositories.

Please see the [[Artifact repositories]] wiki page for more information.

[iglu-repo]: https://github.com/snowplow/iglu
[scala-repo-server-dl]: http://xxx.cloudfront.net/2-repositories/scala-repo-server/scala-repo-server-0.1.0
