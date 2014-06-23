<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPO SERVER**](Setting-up-a-repo-server) > Iglu Central setup

This guide is designed for Iglu users wanting to create a mirror or private clone of [[Iglu Central]]. There are a couple of reasons you may want to do this:

1. You may want to access Iglu Central from a software system that cannot access the open internet
2. You may want a mirror of Iglu Central which has lower latency to your software system

This guide is divided into two sections:

1. Deploy Iglu Central
2. Update your Iglu client configuration to point to your new Iglu Central

## Deploy Iglu Central

Iglu Central is built on top of the Iglu static repo server, so the first step is to [setup a static repo server](Static-repo-server-setup). You can give your copy of Iglu Central a name like:

```
http://iglucentral.acme.com
```

Once you have completed this static repo setup, then copy into your `/schemas` sub-folder **all** of the schemas that you can find in GitHub here:

[https://github.com/snowplow/iglu-central/tree/master/schemas] [iglu-central-repos]

Once you have done this, check that your schemas are publically accessible, for example:

```
http://iglucentral.acme.com/schemas/com.snowplowanalytics.self-desc/instance/jsonschema/1-0-0
```

## Update your Iglu client configuration

You now need to update your Iglu client configuration to point to your Iglu Central mirror, rather than the original.

Given a standard Iglu client configuration:

```json
{
  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0",
  "data": {
    "cacheSize": 500,
    "repositories": [
      {
        "name": "Iglu Central",
        "priority": 0,
        "vendorPrefixes": [ "com.snowplowanalytics" ],
        "connection": {
          "http": {
            "uri": "http://iglucentral.com"
          }
        }
      }
    ]
  }
}
```

Update it to point to your Iglu Central mirror:

```json
{
  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0",
  "data": {
    "cacheSize": 500,
    "repositories": [
      {
        "name": "Acme Corp's Iglu Central mirror",
        "priority": 0,
        "vendorPrefixes": [ "com.snowplowanalytics" ],
        "connection": {
          "http": {
            "uri": "http://iglucentral.acme.com"
          }
        }
      }
    ]
  }
}
```

And that's it - your Iglu client should now resolve to your Iglu Central mirror, rather than the original.

Back to [Iglu setup](Setting-up-Iglu).

[iglu-central-repos]: https://github.com/snowplow/iglu-central/tree/master/schemas
