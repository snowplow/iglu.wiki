<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > Scala repo

The scala repository is a standalone server which you can use to share JSON
schemas privately.

<a name="architecture" />
## Technical architecture

The scala repository is simply a RESTful API with different services to
interact with schemas.

The two main services are:

### The schema service

The schema service is the main entry point to the scala server and lets you
work with single schemas through HTTP requests.

For example, adding a schema is as simple as sending a POST request following
this url pattern:

```
/vendor/name/format/version?json=ourJson
```

In the same way, getting back this json is done by sending a GET request like
so:

```
/vendor/name/format/version
```

If you do not need the schema itself and want to retrieve only metadata, you
can do so with the `filter` query parameter:

```
/vendor/name/format/version?filter=metadata
```

### The catalog service

If you want to retrieve multiple schemas in one HTTP requests you can do so
thanks to the catalog service.

If you want to get back every version of a schema, simply send a GET request:

```
/vendor/name/format
```

or, if you want to fetch every version of every format of a schema:

```
/vendor/name
```

finally, if you want to retrieve every schema belonging to a vendor:

```
/vendor
```

Similarly to the schema service, you can use the `filter` query parameter at any
point of the hierarchy, for example:

```
/vendor?filter=metadata
```

To use those services, there are to main constraints:

### Schema validation

Every JSON schema which goes in the repository needs to be
[[Self-describing JSON Schemas]], which means it has to contain a `self`
property containing itself the necessary `vendor`, `name`, `format` and
`version` properties.

### Api authentication

In order to gain access to the RESTful api, you need an api key which you will
have to provide with each HTTP request you make through an `api-key` HTTP
header.

<a name="example" />
## Example

to fill in

<a name="setup" />
## Setup

For help setting up a scala repository see [[Scala repo setup]] wiki page.

Back to [[Iglu repositories]].
