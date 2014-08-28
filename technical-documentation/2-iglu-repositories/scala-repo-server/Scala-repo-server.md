<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > Scala repo server

## Contents

* 1. [Overview](#overview)
* 2. [The schema service](1-The-schema-service)
  * 2.1 [POST requests](1-The-schema-service#post)
  * 2.2 [PUT requests](1-The-schema-service#put)
  * 2.3 [Single GET requests](1-The-schema-service#get)
  * 2.4 [Multiple GET requests](1-The-schema-service#gets)
  * 2.5 [Swagger support](1-The-schema-service#swagger)
* 3. [Schema validation and the validation service](2-Schema-validation-and-the-validation-service)
  * 3.1 [Schema validation](2-Schema-validation-and-the-validation-service#valid)
  * 3.2 [The validation service](2-Schema-validation-and-the-validation-service#service)
* 4. [API authentication](3-API-authentication)

<a name="overview" />
## 1. Overview

The [Scala repository server](https://github.com/snowplow/iglu/tree/master/2-repositories/scala-repo-server)
allows you to publish, test and serve schemas via an easy-to-use RESTful
interface. It is split into a few services which will be detailed in the
following sections.

If you want to setup your own repository server, please read
[the setup guide](Setting-up-the-Scala-repository-server).
