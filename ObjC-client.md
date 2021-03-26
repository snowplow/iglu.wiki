<a name="top" />

[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU CLIENTS**](Iglu clients) > ObjC client

This page refers to version 0.1.0 of the Iglu ObjC client.

## Contents

- 1. [Overview](#overview)  
- 2. [Initialization](#init)  
  - 2.1 [Importing the library](#importing)
  - 2.2 [JSON-based initialization](#json-init)
- 3. [Validating JSON](#validation)

<a name="overview" />

## 1. Overview

The [Iglu Objc client](https://github.com/snowplow/iglu-objc-client) allows you to resolve JSON Schemas from embedded and remote repositories. It does not yet let you write to repositories in any way (e.g. you can't publish new schemas to an Iglu repository).

This client library should be straightforward to use if you are comfortable with Objective-C development.

<a name="init" />

## 2. Initialization

Assuming you have completed the [[Objc client setup]] for your Objective-C project, you are now ready to initialize the Obj-C client.

<a name="importing" />

### 2.1 Importing the library

All interactions are handled through the ObjC client's `IGLUClient` class.

Import the header for the client like so:

```objective-c
#import "IGLUClient.h"
```

You are now ready to create your Obj-C Client.  

<a name="json-init" />

### 2.2 JSON-based initialization

You will need to supply either a resolver-config as an `NSString` or the URL to your resolver-config as an argument for the client.  If a valid resolver-config is not passed in the client will throw an **exception**.

To make this step a touch easier we have included several utility functions for getting `NSString's` from URLs and File Paths.

For example; grabbing your resolver-config from a local source and creating the client could look like this:

```objective-c
// Import the Utilities header
#import "IGLUUtilities.h"

// Create Client
NSString * resolverAsString = [IGLUUtilities getStringWithFilePath:@"your_iglu_resolver.json" 
                                                      andDirectory:@"Your_Directory" 
                                                         andBundle:[NSBundle bundleForClass:[self class]]];
IGLUClient * client = [[IGLUClient alloc] initWithJsonString:resolverAsString andBundles:nil];
```

To create a client from a URL:

```objective-c
// The URL is passed as an NSString
IGLUClient * client = [[IGLUClient alloc] initWithUrlPath:@"https://raw.githubusercontent.com/snowplow/snowplow/master/3-enrich/config/iglu_resolver.json" andBundles:nil];
```

The `andBundle:` argument of the client init accepts an `NSMutableArray` of bundle objects.  These objects will be used to search for files for any embedded repositories you include.

To add to the available bundles you can use:

```objective-c
[client addToBundles:yourBundleObject];
```

[Back to top](#top)

<a name="validation" />

## 3. Validating JSON

Once you have successfully created a client you can start validating your self-describing JSON.

**NOTE:** All JSONs must first be parsed into an NSDictionary before they can be validated.

To parse your JSON String as an `NSDictionary` you can use `IGLUUtilities` like so:

```objective-c
NSDictionary * jsonDictionary = [IGLUUtilities parseToJsonWithString:yourStringHere];
```

To validate your JSON:

```objective-c
BOOL result = [client validateJson:jsonDictionary];
```

The above command is telling the client to:
* Check the JSON is a valid self-describing JSON
* Check the JSON validates against it's own schema

Currently the only output from the client will be a `YES` or `NO` response as the underlying library does not support error printing as of yet.

[Back to top](#top)
