To simplify setting up and running Iglu, the Snowplow Analytics team provide public hosting for some of the Iglu sub-components. These hosted assets are publically available through:

* Snowplow's [snowplow-generic] [bintray] Bintray repository
* Appropriate programming language-specific package repositories (e.g. Maven, CocoaPods)

**Disclaimer: While Snowplow Analytics Ltd will make every reasonable effort to host these artifacts, we will not be liable for any failure to provide this service. All of the source code for the hosted assets listed below is freely available through Snowplow's [snowplow] [snowplow-org] GitHub organization, and you are encouraged to build these artifacts from source yourselves.** 

The current artifacts published by the Snowplow Analytics team are as follows:

## 1. Clients

All client libraries are hosted on their respective package repositories:

| Client      | Hosting        |
|-------------|----------------|
| Objective-C | [CocoaPods](http://cocoadocs.org/docsets/SnowplowIgluClient/) |
| Scala       | [Snowplow Maven](http://maven.snplow.com/releases/)|

## 2. Repositories

### 2.1 Scala Repo Server

The Scala Repository Server is packaged as a fat jarfile and hosted on Bintray:

    https://bintray.com/snowplow/snowplow-generic/iglu-server

Browse to this [link] [scala-repo-server-dl] and download the zipfile for the latest stable (i.e. non-rc) version.

[bintray]: https://bintray.com/snowplow/snowplow-generic

[iglu-repo]: https://github.com/snowplow/iglu
[snowplow-org]: https://github.com/snowplow
[scala-repo-server-dl]: https://bintray.com/snowplow/snowplow-generic/iglu-server
