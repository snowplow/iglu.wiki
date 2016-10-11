<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Igluctl

This page refers to Igluctl 0.2.0.

## Contents

- 1. [Overview](#overview)  
- 2. [Quickstart](#quickstart)
- 3. [lint](#lint)  
- 4. [static generate](#static-generate)
  - 4.1 [Migrations](#migrations)
  - 4.2 [Union types](#union-types)
  - 4.3 [Other options](#other-options)
- 5. [static push](#static-push)
- 6. [static s3cp](#static-s3cp)

<a name="overview" />
## 1. Overview

Iglu provides a CLI application, called igluctl which allows you to perform most common tasks on Iglu registry.
So far, it consists of two subcommands: `static` and `lint`, whereas former itself contains two subcommands `generate` and `push`, so overall structure of commands looks like following:

* `lint` - validate set of JSON Schemas for syntax and consistency of their properties
* `static` - work with static Iglu registry
  * `generate` - generate DDLs and migrations (only for Redshift now) from set of JSON Schemas
  * `push` - push set of JSON Schemas from static registry to full-featured (Scala Registry for example) one
  * `s3cp` - copy JSONPaths or schemas to S3 bucket


<a name="quickstart" />
## 2. Quickstart

Download the latest Igluctl from Bintray:

```bash
$ wget http://dl.bintray.com/snowplow/snowplow-generic/igluctl_0.2.0.zip
$ unzip -j igluctl_0.2.0.zip
```

Now you can use executable fat jar:

```bash
$ ./igluctl --help
```

<a name="lint" />
## 3. lint

`igluctl lint` can check JSON Schemas for various subtle (and not) errors very common for schemaing process.

It should be used against static registry with correct filepaths like `/path/to/schema/registry/schemas/com.acme/event/jsonschema/1-0-0`.
In above example you can validate registry with `igluctl lint /path/to/schema/registry/schemas/` or `igluctl lint /path/to/schema/registries/` or just `igluctl lint /path/to/schema/registry/schemas/com.acme/event/` in case if you want to check only subset of schemas.

Few common cases where it can help:

* JSON Schema has inconsistent self-describing information and path on filesystem
* JSON Schema has invalid `$schema` keyword. It should be always set to [iglu-specific][self-describing-schema], while users tend to set it to Draft v4 or even to self-referencing Iglu URI
* JSON Schema is invalid against its standard (empty `required`, string `maximum` and similar)
* JSON Schema contains properties which contradict each other, like `{"type": "integer", "maxLength": 0}` or `{"maximum": 0, "minimum": 10'}`. These schemas are inherently useless as for some valiators there is no JSON instance they can validate

Above cases can very hard to spot without specialized tools as they're still valid JSONs and in last case it is even valid JSON Schema!

`lint` has only one option - `--skip-warnings` which will omit warnings like unknown properties.
However we strongly advise to not use this option.

Since 0.2.0 version `lint` command has also `--severityLevel` option to
restrict linting up to certain level of strictness:

* First level (default) - only incorrect schemas refused
* Second level - string/numeric properties without min/max constraints are refused. This helps to determine if `static generate` command can determine correct restrictions.

`igluctl lint` will exit with status code 1 if encounter at least one error.

<a name="static-generate" />
## 4. static generate

`igluctl static generate` generates DDL files (`CREATE TABLE` statements) and necessary migration scripts (`ALTER TABLE`) for various data storages 
(for now only [Redshift][redshift] is supported). 
This command previously was a part of [Schema Guru][schema-guru] and was known as `schema-guru ddl`, but has been moved into iglu in r5 release.

```bash
$ ./igluctl static generate {{input}}
```

You also can specify directory for output (current dir is used as default):

```bash
$ ./igluctl static generate --output {{ddl_dir}} {{input}}
```

<a name="migrations" />
### 4.1 Migrations

If you specified as input a directory with several Self-describing JSON Schemas belonging to a single REVISION, Igluctl will also generate a migration scripts.
So, you can migratte any of previous tables to any of subsequent.

For example, having following list of Self-describing JSON Schemas as input:

* schemas/com.acme/click_event/1-0-0
* schemas/com.acme/click_event/1-0-1
* schemas/com.acme/click_event/1-0-2

You will have following migrations as output:

* sql/com.acme/click_event/1-0-0/1-0-1 to alter table from 1-0-0 to 1-0-1
* sql/com.acme/click_event/1-0-0/1-0-2 to alter table from 1-0-0 to 1-0-2
* sql/com.acme/click_event/1-0-1/1-0-2 to alter table from 1-0-1 to 1-0-2

This migrations (and all subsequent table definitions) are aware of column order and it will never put a new column in the middle of table, 
so you can safely alter your tables while they belong to a single REVISION.

<a name="union-types" />
### 4.2 Union types

The most embarrassing part of shifting from dynamic-typed world to static-typed is union types, like following: ``["integer", "string"]``.
How to represent them in SQL DDL? It's a taught question and we think there's no perfect solution.
Thus we provide you two options. 
First one is default - union types will be transformed as most general ``VARCHAR(4096)``.
But there's another way - you can split column with product types into separate ones with it's types as postfix, 
for example property `model` with type `["string", "integer"]` will be transformed into two columns ``model_string`` and ``model_integer``.
This behavior can be achieved with `--split-product-types`.

<a name="other-options" />
### 4.3 Other options

If you're not a Snowplow Platform user, don't use [Self-describing Schema] [self-describing] or just don't want anything Iglu-specific, you can produce raw DDL:

```bash
$ ./igluctl static generate --raw {{input}}
```

But bear in mind that Self-describing Schemas bring many benefits. 
For example, raw Schemas will not preserve an order for your columns (it's just impossible as it doesn't know about previous revisions) and also you will not have a migrations.

You may also want to get JSONPaths file for Redshift's [COPY] [redshift-copy] command. 
It will place ``jsonpaths`` dir alongside with ``sql``:

```bash
$ ./igluctl static generate --with-json-paths {{input}}
```

If there's no clues about string length (like ``maxLength``), 4096 will be used as default, which is still arbitrary value.
You can also specify this your own VARCHAR size used by default:

```bash
$ ./igluctl static generate --varchar-size 32 {{input}}
```

You can also specify Redshift Schema for your table (don't confuse database [schema][db-schema] and schemas like JSON).
For non-raw mode `atomic` used as default.

```bash
$ ./igluctl static generate --raw --dbschema business {{input}}
```

Some users do not full rely on Igluctl for DDL generation and edit their DDLs manually.
By default, Igluctl will not override your files (either DDLs and migrations) if user made any significant changes (comments and whitespaces are not significant).
Instead Igluctl will print warning that file has been changed manually.
To change this behavior you may specify ``--force`` flag.

```bash
$ ./igluctl static generate --force {{input}}
```

<a name="static-push" />
## 5. static push

`igluctl static push` was previously known as Registry Syncer shell-script (was deleted in r5).
Using it you can syncronize your static Iglu registry with full-featured Scala Iglu Registry (or any other that can accept HTTP PUT requests).
In other words, it just uploads JSON Schemas from local machine to remote server.

It accept three required arguments:

* `host` - Scala Iglu Registry host name or IP address with optional port
* `apikey` - master API key, used to create temporary write and read keys
* `path` - path to your static registry

You can find out more about `apikey` and how to get on [Scala Registry Setup Guide][scala-registry-setup].

<a name="static-s3cp" />
## 5. static s3cp

`igluctl static s3cp` is basically a wrapper around AWS Java SDK and closely
follows semantics of `aws s3 cp` command from AWS CLI (you don't have to install
it!). It enables you to upload JSON Schemas or any other files to chosen S3 
bucket. Note that it doesn't perform any syntax/linting checks as it suited to
work like simple cp command.

`igluctl static s3cp` accepts two required arguments and several options:

* `input` - path to your files. Required.
* `bucket` - S3 bucket name. Required.
* `s3path` - optional S3 path to prepend your input root. Usually you don't need it.
* `accessKeyId` - your AWS Access Key Id. This may or or may not be required, depending on your preferred authentication option.
* `secretAccessKey` - your AWS Secret Access Key. This may or or may not be required, depending on your preferred authentication option.
* `profile` - your AWS profile name. This may or or may not be required, depending on your preferred authentication option.
* `region` - AWS S3 region. Default: `us-west-2`

`igluctl static s3cp` tries to closely follow AWS CLI authentication process.
First it checks if profile name or `accessKeyId`/`secretAccessKey` pair provided and uses it.
If netither of above provided - it looks into `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` environment variables.
If above aren't available as well - it ` ~/.aws/config` file.
If all above failed - it exits with error.

You can find out more about `apikey` and how to get on [Scala Registry Setup Guide][scala-registry-setup].


[redshift]: http://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html
[redshift-copy]: http://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html
[self-desc-schema]: http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#
[scala-registry-setup]: https://github.com/snowplow/iglu/wiki/Scala-repo-server-setup
[db-schema]: http://docs.aws.amazon.com/redshift/latest/dg/r_Schemas_and_tables.html
[schema-guru]: http://github.com/snowplow/schema-guru

Back to [[Iglu technical documentation]].
