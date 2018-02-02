<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU CLIENTS**](Iglu clients) > Ruby client

This page refers to version 0.1.0 of the Iglu Ruby client.

## Contents

- 1. [Overview](#overview)  
- 2. [Initialization](#init)  
  - 2.1 [Importing the library](#importing)  
  - 2.2 [JSON-based initialization](#json-init)  
- 3. [Usage](#usage)  
  - 3.1. [Validating JSONs](#validation)  
  - 3.2. [Core entities](#core)  
  - 3.2. [Embedded registry](#embedded)  


<a name="overview" />

## 1. Overview

The [Iglu Ruby client](https://github.com/snowplow/iglu-ruby-client) allows you to resolve JSON Schemas from embedded and remote repositories. 

This client library should be straightforward to use if you are comfortable with Ruby development.

<a name="init" />

## 2 Initialization

Assuming you have completed the [[Ruby client setup]] for your Ruby project, you are now ready to initialize the Ruby client.

<a name="importing" />

### 2.1 Importing the library

All entities can be accessed by importing `iglu-client` package.
Client is placed in `Iglu::Resolver` module, while core entities are in root `Iglu` module.

You are now ready to instantiate a Ruby Client.  

<a name="json-init" />

### 2.2 JSON-based initialization

```ruby
require 'iglu-client'

resolver_config = {:schema => "iglu:com.snowplowanalytics.iglu/resolver-config/jsonschema/1-0-2",
 :data => {
   :cacheSize => 500,
   :repositories => [{:name => "Iglu Central", :priority => 0, :vendorPrefixes => ["com.snowplowanalytics"], :connection => {:http => {:uri => "http://iglucentral.com"}}}]
  }
}

resolver = Iglu::Resolver.parse(resolver_config)
```

Note that it is highly recommended to use JSONs as hashes with symbolized keys, you can use `JSON.parse(json, {:symbolize_names => true})` to parse JSON with all keys as symbols instead of strings.


[Back to top](#top)

<a name="usage" />

## 3 Usage

<a name="validation" />

## 3.1 Validating JSON

Once you have successfully created a client you can start validating your self-describing JSON.

```ruby
json = resolver_config      # resolver config is plain self-describing JSON!
resolver.validate(json)     # this will return same `json` value in case of success or throw IgluError in case of any failure
```

Unlike Iglu Scala Client which never throws exceptions and return errors as values, Ruby client uses more common for dynamic languages approach,
specifically it throws `IgluError` exception on any non-success case, like non-self-describing JSON, not found schema, connection error etc and returns plain value (same self-describing JSON) on success.

To just lookup schema without any self-describing JSON, you can use `lookup_schema` method, which accepts schema key as object or URI.

<a name="core" />

### 3.2 Core entities

`iglu-ruby-client` gem also provides entities specific to [Iglu core's][iglu-core].
Specifically, you can initialize and utilize entities such as schema key, self-describing data, SchemaVer etc.
Same classes will be included in Iglu Ruby Core library when it'll be released.

```ruby
schema_key = SchemaKey.new("com.acme", "event", "jsonschema", SchemaVer.new(1,0,2))
# or 
schema_key = SchemaKey.parse("iglu:com.acme/event/jsonschema/1-0-2")
```

<a name="embedded" />

### 3.2 Embedded registry

Ruby Client supports somewhat similar to [JVM embedded][embedded] registry. 
It also can be constructed from `embedded` connection using path inside gems and JRuby jars (created using warbler) but it has few important differences with JVM embedded registry:

* It can accept absolute filesystem paths
* Paths are relative from ruby file where registry is initialized
* There's no way to automatically merge all embedded registries, each should be created explicitly

Our own's [bootstrap resolver][bootstrap-resolver] can be used as an example on how to use embedded regsitries in Ruby.

[Back to top](#top)


[iglu-core]: https://github.com/snowplow/iglu/wiki/Iglu-core
[embedded]: https://github.com/snowplow/iglu/wiki/JVM-embedded-repo
[bootstrap-resolver]: https://github.com/snowplow/iglu-ruby-client/blob/release/0.1.0/lib/iglu-client/bootstrap.rb


