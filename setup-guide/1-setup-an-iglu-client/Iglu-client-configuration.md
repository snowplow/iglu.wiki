<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP AN IGLU CLIENT**](Setting-up-an-Iglu-client) > Iglu client configuration

All Iglu clients are configurable using a standard JSON, which is itself a self-describing JSON. You can check out the JSON Schema here:

[http://iglucentral.com/schemas/com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0] [resolver-config-schema]

## Standard configuration

The standard configuration for a "vanilla" Iglu client which **only** uses Iglu Central looks like this:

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

A few notes:

* To come
* To come
* To come

In many cases this standard configuration will be sufficient for your application. For example, you will find this Iglu configuration embedded in the Snowplow [EmrEtlRunner's configuration file] [emr-etl-runner-config.

However, if you have [setup your own Iglu repository](Setting-up-an-Iglu-repository), then you will have to update your Iglu client's configuration so that it knows about the new repository. Read on for two examples:

## Example 1: two remote repositories

In this example we add your new remote repository into the configuration file, alongside Iglu Central. We are keeping [[Iglu Central]] in our configuration because we still want to lookup some of the public JSON Schemas available from Iglu Central.

Check out the JSON:

```json
{
  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0",
  "data": {
    "cacheSize": 1000,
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
      },
      {
        "name": "Acme Iglu Repo (HTTP)",
        "priority": 5,
        "vendorPrefixes": [ "com.acme" ],
        "connection": {
          "http": {
            "uri": "http://iglu.acme.com"
          }
        }
      }
    ]
  }
}
```

Some notes on this:

* We have doubled the cache size because we are expecting lots more schemas to be fetched from Acme's remote repository
* The order the repositories are listed in does not matter - the order in which repositories will be checked for a given schema will be determined by Iglu's [[repository resolution algorithm]]
* The `vendorPrefixes` and `priority` have been tweaked to make repository lookups as efficient as possible - against check out Iglu's [[repository resolution algorithm]] for details

## Example 2: just one embedded repository

In this example we have removed Iglu Central and added just one embedded repository - embedded meaning that the JSON Schema files will be co-located in the software alongside the Iglu client.

Check out the JSON:

```json
{
  "schema": "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0",
  "data": {
    "cacheSize": 10,
    "repositories": [
      {
        "name": "Acme Iglu Repo (Embedded)",
        "priority": 1,
        "vendorPrefixes": [ "com.acme.bootstrap" ],
        "connection": {
          "embedded": {
            "path": "/iglu-embed-path"
          }
        }
      }
    ]
  }
}
```

Some notes on this:

* We know that we will be embedding only 10 schemas in the repository, so we reduce the `cacheSize` to 10
* More notes

[resolver-config-schema]: http://iglucentral.com/schemas/com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-0
[emr-etl-runner-config]: https://github.com/snowplow/snowplow/blob/master/3-enrich/emr-etl-runner/config/config.yml.sample
