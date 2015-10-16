<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU CLIENTS**](Iglu clients) > ObjC client

This page refers to version 0.1.0 of the Iglu ObjC client.

## Contents

- 1. [Overview](#overview)  
- 2. [Initialization](#init)  
  - 2.1 [Importing the library](#importing)
  - 2.2 [JSON-based initialization](#json-init)

<a name="overview" />
## 1. Overview

The [Iglu Objc client](https://github.com/snowplow/iglu-objc-client) allows you to resolve JSON Schemas from embedded and remote repositories. It does not yet let you write to repositories in any way (e.g. you can't publish new schemas to an Iglu repository).

This client library should be straightforward to use if you are comfortable with Objective-C development.

<a name="init" />
## 2 Initialization

Assuming you have completed the [[Objc client setup]] for your Objective-C project, you are now ready to initialize the Obj-C client.

<a name="importing" />
### 2.1 Importing the library

All interactions are handled through the ObjC client's `SPIClient` class.

Import the header for the client like so:

```objective-c
#import "SPIClient.h"
```

You are now ready to create your Obj-C Client.  

<a name="json-init" />
### 2.2 JSON-based initialization

You will need to supply either a resolver-config as an `NSString` or the URL to your resolver-config as an argument for the client.  If a valid resolver-config is not passed in the client will throw an **exception**.

To make this step a touch easier we have included several utility functions for getting `NSString's` from URLs and File Paths.

For example; grabbing your resolver-config from a local source and creating the client could look like this:

```objective-c
// Import the Utilities header
#import "SPIUtilities.h"

// Create Client
NSString * resolverAsString = [SPIUtilities getJSONAsStringWithFilePath:@"your_iglu_resolver.json" 
                                                           andDirectory:@"Your_Directory" 
                                                              andBundle:[NSBundle bundleForClass:[self class]]];
SPIClient * client = [[SPIClient alloc] initWithJsonString:resolverAsString];
```

To create a client from a URL:

```objective-c
// The URL is passed as an NSString
SPIClient * client = [[SPIClient alloc] initWithUrlPath:@"https://raw.githubusercontent.com/snowplow/snowplow/master/3-enrich/config/iglu_resolver.json"];
```

[Back to top](#top)
