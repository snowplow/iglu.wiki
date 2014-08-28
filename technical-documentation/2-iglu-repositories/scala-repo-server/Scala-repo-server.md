<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > Scala repo server

## Overview

The [Scala repository server](https://github.com/snowplow/iglu/tree/master/2-repositories/scala-repo-server)
allows you to publish, test and serve schemas via an easy-to-use RESTful
interface. It is split into a few services which will be detailed in the
following sections.

If you want to setup your own repository server, please read
[the setup guide](Scala-repos-server-setup).

## Contents

* 1. [The schema service](1-The-schema-service)
  * 1.1 [POST requests](1-The-schema-service#post)
  * 1.2 [PUT requests](1-The-schema-service#put)
  * 1.3 [Single GET requests](1-The-schema-service#get)
  * 1.4 [Multiple GET requests](1-The-schema-service#gets)
  * 1.5 [Swagger support](1-The-schema-service#swagger)
* 2. [Schema validation and the validation service](2-Schema-validation-and-the-validation-service)
  * 2.1 [Schema validation](2-Schema-validation-and-the-validation-service#valid)
  * 2.2 [The validation service](2-Schema-validation-and-the-validation-service#service)
* 3. [API authentication](3-API-authentication)
