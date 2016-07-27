<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Igluctl

Iglu provides a CLI application, called igluctl which allows you to perform most common tasks on Iglu registry.
So far, it consists of two subcommands: `static` and `lint`, whereas former itself contains two subcommands `generate` and `push`, so overall structure of commands looks like following:

* `lint` - validate set of JSON Schemas for syntax and consistency of their properties
* `static` - work with static Iglu registry
  + `generate` - generate DDLs and migrations (only for Redshift now) from set of JSON Schemas
  * `push` - push set of JSON Schemas from static registry to full-featured (Scala Registry for example) one


## lint

`igluctl lint` can check JSON Schemas for various subtle (and not) errors very common for schemaing process.

It should be used against static registry with correct filepaths like `/path/to/schema/registry/schemas/com.acme/event/jsonschema/1-0-0`.
In above example you can validate registry with `igluctl lint /path/to/schema/registry/schemas/` or `igluctl lint /path/to/schema/` or just `igluctl lint /path/to/schema/registry/schemas/com.acme/event/` in case if you want to check only subset of schemas.

Few common cases where it can help:

* JSON Schema has inconsistent self-describing information and path on filesystem.
* JSON Schema has invalid `$schema` keyword. It should be always set to iglu-specific, while users tend to set it to Draft v4 or even to self-referencing Iglu URI
* JSON Schema is invalid against its standard (empty `required`, string `maximum` and similar)
* JSON Schema contains properties which are controveral to each other, like `{"type": "integer", "maxLength": 0}` or `{"maximum": 0, "minimum": 10'}`. These schemas are inherently useless as JSON instance they could validate doesn't exist at all.

Above cases can very hard to spot without specialized tools as they're still valid JSONs and in last case it is even valid JSON Schema!

`lint` has only one option - `--skip-warnings` which will omit warnings like unknown properties.
However it is strongly adviced to not use this option.

`igluctl lint` will exit with status code 1 if encounter at least one error.

## static generate

`igluctl static generate` generates DDL files (`CREATE TABLE` statements) and necessary migration scripts (`ALTER TABLE`) for various data storages 
(for now only [Redshift] [redshift] is supported). 
This command was previously known as `schema-guru ddl`, but has been moved into iglu in r5 release.

```bash
$ ./igluctl static generate {{input}}
```

You also can specify directory for output (current dir is used as default):

```bash
$ ./igluctl static generate --output {{ddl_dir}} {{input}}
```

### Migrations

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

### Union types

The most embarrassing part of shifting from dynamic-typed world to static-typed is union types, like this in JSON Schema: ``["integer", "string"]``.
How to represent them in SQL DDL? It's a taught question and we think there's no perfect solution.
Thus we provide you two options. 
By default union types will be transformed as most general ``VARCHAR(4096)``.
But there's another way - you can split column with product types into separate ones with it's types as postfix, 
for example property `model` with type `["string", "integer"]` will be transformed into two columns ``mode_string`` and ``model_integer``.
This behavior can be achieved with `--split-product-types`.

### Other options

If you're not a Snowplow Platform user, don't use [Self-describing Schema] [self-describing] or just don't want anything Iglu-specific, you can produce raw DDL:

```bash
$ ./igluctl static generate --raw {{input}}
```

But bear in mind that Self-describing Schemas bring many benefits. 
For example, raw Schemas will not preserve an order for your columns (it's just impossible!) and also you will not have a migrations.

You may also want to get JSONPaths file for Redshift's **[COPY] [redshift-copy]** command. 
It will place ``jsonpaths`` dir alongside with ``sql``:

```bash
$ ./igluctl static generate --with-json-paths {{input}}
```

If there's no clues about it (like ``maxLength``) 4096 will be used, which is still arbitrary value.
You can also specify this default value:

```bash
$ ./igluctl static generate --varchar-size 32 {{input}}
```

You can also specify Redshift Schema for your table. For non-raw mode `atomic` used as default.

```bash
$ ./igluctl static generate --raw --schema business {{input}}
```

Some users do not full rely on Igluctl for DDL generation and edit their DDLs manually.
By default, Igluctl will not override your files (either DDLs and migrations) if user made any significant changes (comments and whitespaces are not significant).
Instead Igluctl will print warning that file has been changed manually.
To change this behavior you may specify ``--force`` flag.

```bash
$ ./igluctl static generate --force {{input}}
```

## static push

`igluctl static push` 

[issue-147]: https://github.com/snowplow/iglu/issues/147
Back to [[Iglu technical documentation]].

