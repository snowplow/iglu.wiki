<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Static repo server setup

A static repo is simply an Iglu repository server structured as a static website.

Setup is simple:

1. Choose a hosting partner
2. Prepare your files
3. Host the files in your schema repository
4. Update your Iglu client configuration

<a name="choose" />
## 1. Choose a hosting partner

We host static Iglu repositories using Amazon S3, but you can choose any existing webserver your company is already using, such as Apache, IIS or Nginx.

<a name="prepare" />
## 2. Prepare your files

You need to create a file structure for your JSON Schemas. Please check out the template we provide here:

[https://github.com/snowplow/iglu/tree/master/2-repositories/static-repo-server/template] [static-repo-template]

Make the following changes:

* Replace `com.myvendor` with your company domain, reverse-ordered
* Replace `myschema` with the name of your first JSON Schema
* Leave `jsonschema` as-is (we only support JSON Schemas for now)
* Replace `1-0-0` with the schema specification of your first JSON Schema

Writing JSON Schemas is out of scope for this setup guide - see [[Self-describing-JSONs-and-JSON-Schemas]] for details.

Done? Now you are ready to host your files.

<a name="host" />
## 3. Host the files in your schema repository

To host your static schema repository, follow the AWS guide, [Host a Static Website on Amazon Web Services] [aws-hosting-guide].

To host your static schema on an alternative webserving platform, please consult the appropriate webserver documentation or talk to your Systems team.

<a name="client-config" />
## 4. Update your Iglu client configuration

Finally, update your Iglu client configuration so that it can resolve your new repository.

For details on how to do this, check out the page on [[Iglu client configuration]].

Back to [Iglu setup](Setting-up-Iglu).

[static-repo-template]: https://github.com/snowplow/iglu/tree/master/2-repositories/static-repo-server/template
[aws-hosting-guide]: http://docs.aws.amazon.com/gettingstarted/latest/swh/website-hosting-intro.html
