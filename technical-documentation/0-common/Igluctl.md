<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Igluctl

This page refers to Igluctl 0.4.0.

## Contents

1. [Overview](#overview)  
2. [Quickstart](#quickstart)
3. [lint](#lint)  
4. [static generate](#static-generate)  
4.1 [Migrations](#migrations)<br>
4.2 [Union types](#union-types)<br>
4.3 [Missing schema versions](#missing-versions)<br>
4.4 [Other options](#other-options)<br>
5. [static push](#static-push)  
6. [static s3cp](#static-s3cp)  

<a name="overview" />

## 1. Overview

Iglu provides a CLI application, called igluctl which allows you to perform most common tasks on Iglu registry.
So far, it consists of two subcommands: `static` and `lint`, whereas former itself contains three subcommands `generate`,`push` and `s3cp`, so overall structure of commands looks like following:

* `lint` - validate set of JSON Schemas for syntax and consistency of their properties
* `static` - work with static Iglu registry
  * `generate` - generate DDLs and migrations (only for Redshift now) from set of JSON Schemas
  * `push`     - push set of JSON Schemas from static registry to full-featured (Scala Registry for example) one
  * `s3cp`     - copy JSONPaths or schemas to S3 bucket


<a name="quickstart" />

## 2. Quickstart

Download the latest Igluctl from Bintray:

```bash
$ wget http://dl.bintray.com/snowplow/snowplow-generic/igluctl_0.4.0.zip
$ unzip -j igluctl_0.4.0.zip
```

Now you can use executable:

```bash
$ ./igluctl --help
```

Note that Igluctl supports only JRE/JDK8. Java 7 is not supported and at least `s3cp` does not work with Java 9.

<a name="lint" />

## 3. `lint`

`igluctl lint` validates JSON Schemas.

It is designed to be run against schema registries with a folder structure that follows the [iglu-example-schema-registry](https://github.com/snowplow/iglu-example-schema-registry).

You can validate *all* the schemas in the registry:

```
$ /path/to/igluctl lint /path/to/schema/registry/schemas
```

Alternatively you can validate an individual schema e.g.:

```
$ /path/to/igluctl lint /path/to/schema/registry/schemas/com.example_company/example_event/jsonschema/1-0-0
```

Examples of errors that are identified:

* JSON Schema has inconsistent self-describing information and path on filesystem
* JSON Schema has invalid `$schema` keyword. It should be always set to [iglu-specific][self-describing-schema], while users tend to set it to Draft v4 or even to self-referencing Iglu URI
* JSON Schema is invalid against its standard (empty `required`, string `maximum` and similar)
* JSON Schema contains properties which contradict each other, like `{"type": "integer", "maxLength": 0}` or `{"maximum": 0, "minimum": 10'}`. These schemas are inherently useless as for some valiators there is no JSON instance they can validate

The above cases can very hard to spot without a specialized tool as they are still valid JSONs and in last case it is even valid JSON Schemas - so will validate against a standard JSON schema validator.

`lint` has two options, **--severityLevel option is deprecated as of version 0.4.0**:
* `--skip-warnings` which will omit warnings like unknown properties. However we strongly advise to not use this option.
* `--skip-checks` which will lint without specified linters, given comma separated. To see available linters and their explanations, ```$ /path/to/igluctl --help```

Below are two groups of linters; allowed to be skipped and not allowed to be skipped. By default, all of them are enabled but igluctl users can skip any combination of `rootObject`, `unknownFormats`, `numericMinMax`, `stringLength`, `optionalNull`, `description` through `--skip-checks`.    

Igluctl let you skip below checks;

| name             | definition                               |
|------------------|------------------------------------------|
| `rootObject`     | Check that root of schema has object type and contains properties |
| `unknownFormats` | Check that schema doesn't contain unknown formats |
| `numericMinMax`  | Check that schema with numeric type contains both minimum and maximum properties |
| `stringLength`   | Check that schema with string type contains maxLength property or other ways to extract max length |
| `optionalNull`   | Check that non-required fields have null type |
| `description`    | Check that schema contains description property |

A sample usage could be as following:
```
$ /path/to/igluctl lint --skip-checks description,rootObject /path/to/schema/registry/schemas
```

Linter names are case sensitive, please ensure linter names are provided exactly as above.

```
$ /path/to/igluctl lint --skip-checks rootobject /path/to/schema/registry/schemas
Error: Option --skip-checks failed when given 'rootobject'. Unknown linters [rootobject]
Try --help for more information.
```

Igluctl also lint your schemas against linters below, however they can't be excluded through `--skip-checks`.

| name                    | definition                               |
|-------------------------|------------------------------------------|
| `numericMinimumMaximum` | Check that schema with numeric type has minimum property not greater than maximum |
| `stringMinMaxLength`    | Check that schema with string type has minLength property not greater than maxLength |
| `stringMaxLengthRange`  | Check that schema with string type has maxLength property not greater than Redshift VARCHAR(max) 65535 |
| `arrayMinMaxItems`       | Check that schema with array type has minItems property not greater than maxItems |
| `numericProperties`      | Check that schema with non-numeric type doesn't contain numeric properties |
| `stringProperties`       | Check that schema with non-string type doesn't contain string properties |
| `objectProperties`       | Check that schema with non-object type doesn't contain object properties |
| `arrayProperties`        | Check that schema with non-array type doesn't contain array properties |
| `requiredPropertiesExist`| Check that all required properties exist in properties |

Trying to skipping any of these linters would result in error.

```
$ /path/to/igluctl lint --skip-checks arrayProperties /path/to/schema/registry/schemas
Error: Option --skip-checks failed when given 'arrayProperties'. Linters [arrayProperties] can NOT be excluded.
Try --help for more information.
```

`igluctl lint` will exit with status code 1 if encounter at least one error.

<a name="static-generate" />

## 4. `static generate`

`igluctl static generate` generates corresponding [Redshift][redshift] DDL files (`CREATE TABLE` statements) and migration scripts (`ALTER TABLE` statements).

This command previously was a part of [Schema Guru][schema-guru] and was known as `schema-guru ddl`, but has been moved into iglu in r5 release.

```bash
$ ./igluctl static generate $INPUT
```

You also can specify directory for output (current dir is used as default):

```bash
$ ./igluctl static generate --output $DDL_DIR $INPUT
```

<a name="migrations" />

### 4.1 Generating migration Redshift table scripts to accommodate updated schema versions

If an input directory is specified with several self-describing JSON schemas with a single REVISION, Igluctl will generate migration scripts to update (`ALTER`) Redshift tables for older schema versions to support the latest schema version.

For example, having the following Self-describing JSON Schemas as an input:

* schemas/com.acme/click_event/1-0-0
* schemas/com.acme/click_event/1-0-1
* schemas/com.acme/click_event/1-0-2

Igluctl will generate the following migration scripts:

* sql/com.acme/click_event/1-0-0/1-0-1 to alter table from 1-0-0 to 1-0-1
* sql/com.acme/click_event/1-0-0/1-0-2 to alter table from 1-0-0 to 1-0-2
* sql/com.acme/click_event/1-0-1/1-0-2 to alter table from 1-0-1 to 1-0-2

This migrations (and all subsequent table definitions) are aware of column order and will ensure that new columns are added at the end of the table definition. This means that the tables can be updated in-place with single `ALTER TABLE` statements.

<a name="union-types" />

### 4.2 Handling union types

One of the more problematic scenarios to handle when generating Redshift table definitions is handling `UNION` field types e.g. ``["integer", "string"]``.

How should these be represented in SQL DDL? It's a tough question and we believe there is no perfect solution.

Igluctl provides two options: 

1. Union types will be transformed as most general. In the above example (union of an integer and string type) the corresponding Redshift column will be a ``VARCHAR(4096)``. This is the default behaviour.
2. Alternative approach: split the column with product types into separate ones with it's types as postfix. In the case of a field with type `["string", "integer"]` two corresponding columns will be generated in Redshift: ``model_string`` and ``model_integer``. To get Igluctl to split columns add the following flag: `--split-product-types`.

<a name="other-options" />

### 4.3 Missing schema versions

`static generate` command will check versions of schemas inside `input` as following:

*  If user specified folder and one of schemas has no 1-0-0 or misses any other schemas in between (like it has 1-0-0 and 1-0-2) - refuse to do anything (but proceed with --force option)
* If user specified full path to file with schema and this file is not 1-0-0 - just print a warning
* If user specified full path to file with schema and it is 1-0-0 - all good

### 4.4 Other options

If you're not a Snowplow Platform user, don't use [Self-describing Schema][self-describing] or just don't want anything Iglu-specific, you can produce raw DDL:

```bash
$ ./igluctl static generate --raw $INPUT
```

But bear in mind that Self-describing Schemas bring many benefits. 
For example, raw Schemas will not preserve an order for your columns (it's just impossible as it doesn't know about previous revisions) and also you will not have a migrations.

You may also want to get JSONPaths file for Redshift's [COPY][redshift-copy] command. 
It will place ``jsonpaths`` dir alongside with ``sql``:

```bash
$ ./igluctl static generate --with-json-paths $INPUT
```

If there's no clues about string length (e.g. ``maxLength`` specifications in the schema), Igluctl will set the length of `VARCHAR` columns to 4096 by default
.
You can also specify this your own VARCHAR size used by default:

```bash
$ ./igluctl static generate --varchar-size 32 $INPUT
```

You can also specify Redshift Schema for your table (don't confuse database [schema][db-schema] and schemas like JSON).
For non-raw mode `atomic` used as default.

```bash
$ ./igluctl static generate --raw --dbschema business $INPUT
```

Some users do not full rely on Igluctl for DDL generation and edit their DDLs manually.
By default, Igluctl will not override your files (either DDLs and migrations) if user made any significant changes (comments and whitespaces are not significant).
Instead Igluctl will print warning that file has been changed manually.
To change this behavior you may specify ``--force`` flag.

```bash
$ ./igluctl static generate --force $INPUT
```

It is possible to forget about ownership once table is created. It could be achieved within igluctl as following.

```bash
$ ./igluctl static generate $INPUT --set-owner <owner>
```

igluctl also has an option `--no-header` which will not place header comments into output DDL.

```bash
$ ./igluctl static generate $INPUT --no-header
```

<a name="static-push" />

## 5. static push


`igluctl static push` publishes schemas stored locally to a remote [Scala Iglu Registry][scala-iglu-registry].

It accept three required arguments:

* `host` - Scala Iglu Registry host name or IP address with optional port and endpoint. It should conform pattern `host:port/path` (or just `host`) **without** http:// prefix.
* `apikey` - master API key, used to create temporary write and read keys
* `path` - path to your static registry

Also it accepts optional `--public` argument which makes schemas available without `apikey` header.

You can find out more about Master API key`and how to get on [Scala Registry Setup Guide][scala-registry-setup].

```bash
$ ./igluctl static push /path/to/static/registry iglu.acme.com:80/iglu-server f81d4fae-7dec-11d0-a765-00a0c91e6bf6
```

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

[redshift]: http://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html
[redshift-copy]: http://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html
[self-describing]: https://github.com/snowplow/iglu/wiki/Self-describing-JSON-Schemas
[self-describing-schema]: http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#
[scala-registry-setup]: https://github.com/snowplow/iglu/wiki/Scala-repo-server-setup
[db-schema]: http://docs.aws.amazon.com/redshift/latest/dg/r_Schemas_and_tables.html
[schema-guru]: http://github.com/snowplow/schema-guru
[scala-iglu-registry]: https://github.com/snowplow/iglu/tree/master/2-repositories/scala-repo-server

Back to [[Iglu technical documentation]].
