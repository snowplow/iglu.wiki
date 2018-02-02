<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP AN IGLU CLIENT**](Setting-up-an-Iglu-client) > Ruby client setup

## Contents

- 1. [Overview](#overview)  
- 2. [Integration options](#integration-options)  
  - 2.1 [Tracker compatibility](#compatibility)  
  - 2.2 [Dependencies](#dependencies)
- 3. [Setup](#setup)  
  - 3.1 [RubyGems](#rubygems)  
  - 3.2 [Manual Setup](#manual)  

<a name="overview" />

## 1. Overview

The [Ruby client](https://github.com/snowplow/iglu-ruby-client) is an Iglu client and schema resolver implemented in Ruby.

Setting up the Ruby client to use from your own code is straightforward.

Ready? Let's get started.

[Back to top](#top)

<a name="integration-options" />

## 2. Integration options

<a name="compatibility" />

### 2.1 Client compatibility

The Ruby client was tested with Ruby `2.1`, `2.2`, `2.4`, `JRuby 9.0.5.0`  and `JRuby 9.1.6.0`.

[Back to top](#top)

<a name="dependencies" />

### 2.2 Dependencies

The library is dependant on [Ruby JSON Schema Validator](https://github.com/ruby-json-schema/json-schema) library for all JSON Schema validation and [httparty](https://github.com/jnunemaker/httparty) for HTTP requests.

[Back to top](#top)

<a name="setup" />

## 3. Setup

<a name="rubygems" />

### 3.1 RubyGems

Ruby Iglu Client is published on [RubyGems.org](https://rubygems.org/).

You can either install it in shell via `gem`:

```bash
$ gem install iglu-ruby-client
```

or add it to `Gemfile`:

```ruby
gem 'iglu-ruby-client'
```

[Back to top](#top)

<a name="manual" />

### 3.2 Manual Setup

You can also build and install gem locally in case you need to introduce some changes.

#### Clone the client

First, git clone the latest version of the client to your local machine:

```bash
$ git clone https://github.com/snowplow/iglu-ruby-client.git
```

If you don't have git installed locally, [install it] [git] first.

#### Build a gem

```bash
$ cd iglu-ruby-client
$ gem build iglu-ruby-client.gemspec
$ gem install iglu-ruby-client-0.1.0.gem
```

Done? Now read the [Ruby client API](Ruby-client) to start using the Ruby client.  

[Back to top](#top).  
[Back to Iglu setup](Setting-up-Iglu).

[git]: http://git-scm.com/downloads
