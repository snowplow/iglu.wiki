<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > Igluctl

Iglu provides a CLI application, called igluctl which allows you to perform most common tasks on Iglu registry.
So far, it consists of two subcommands: `static` and `lint`, whereas former itself contains two subcommands `generate` and `push`, so overall structure of commands looks like following:

* `lint` - validate set of JSON Schemas for syntax and consistency of their properties
* `static` - work with static Iglu registry
  + `generate` - generate DDLs and migrations (only for Redshift now) from set of JSON Schemas
  * `push` - push set of JSON Schemas from static registry to full-featured (Scala Registry for example) one


## lint

`igluctl lint` can check set of JSON Schemas for various subtle (and not) errors very common for schemaing process.

It should be used against static registry with correct filepaths like `/path/to/schema/registry/schemas/com.acme/event/jsonschema/1-0-0`.
In above example you can validate registry with `igluctl lint /path/to/schema/registry/schemas/` or `igluctl lint /path/to/schema/` or just `igluctl lint /path/to/schema/registry/schemas/com.acme/event/` in case if you want to check only subset of schemas.

Few common cases where it can help:

* JSON Schema has inconsistent self-describing information and path on filesystem.
* JSON Schema has invalid `$schema` keyword. It should be always set to iglu-specific, while users tend to set it to Draft v4 or even to self-referencing Iglu URI
* JSON Schema is invalid against its standard (empty `required`, string `maximum` and similar)
* JSON Schema contains properties which are controveral to each other, like `{"type": "integer", "maxLength": 0}` or `{"maximum": 0, "minimum": 10'}`. These schemas are inherently useless as JSON instance they could validate doesn't exist at all.

Above cases can very hard to spot without specialized tools as they're still valid JSONs and in last case it is even valid JSON Schema!

`lint` has only one optional key `--skip-warnings` which will omit warnings like unknown properties.
However it is strongly adviced to not use this option.

`igluctl lint` will exit with status code 1 if encounter at least on error.


[issue-147]: https://github.com/snowplow/iglu/issues/147
Back to [[Iglu technical documentation]].
