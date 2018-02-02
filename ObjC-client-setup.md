<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP AN IGLU CLIENT**](Setting-up-an-Iglu-client) > Objc client setup

## Contents

- 1. [Overview](#overview)  
- 2. [Integration options](#integration-options)
  - 2.1 [Tracker compatibility](#compatibility)  
  - 2.2 [Dependencies](#dependencies)
- 3. [Setup](#setup)
  - 3.1 [CocoaPods](#cocoapods)
  - 3.2 [Manual Setup](#manual)

<a name="overview" />

## 1. Overview

The [Obj-C client](https://github.com/snowplow/iglu-objc-client) is an Iglu client and schema resolver implemented in Objective-C.

Setting up the Objc client to use from your own code is straightforward.

Ready? Let's get started.

[Back to top](#top)

<a name="integration-options" />

## 2. Integration options

<a name="compatibility" />

### 2.1 Client compatibility

The Obj-C client is compatible with OSX 10.9+ and iOS 7.0+.

[Back to top](#top)

<a name="dependencies" />

### 2.2 Dependencies

The library is dependant on [KiteJSONValidator](https://github.com/samskiter/KiteJSONValidator) for all JSONSchema validation.

[Back to top](#top)

<a name="setup" />

## 3. Setup

<a name="cocoapods" />

### 3.1 CocoaPods
We support installing the Obj-C Client via CocoaPods since it's the easiest way to install the client. Doing so is simple:

1. Install CocoaPods using `gem install cocoapods`
2. Create the file `Podfile` in the root of your XCode project directory, if you don't have one already
3. Add the following line into it:
```
pod 'SnowplowIgluClient'
```
4. Run `pod install` in the same directory

[Back to top](#top)

<a name="manual" />

### 3.2 Manual Setup

If you prefer not to use CocoaPods, you can grab the client from our [GitHub repo](https://github.com/snowplow/iglu-objc-client.git) and import it into your project.

#### Clone the client

First, git clone the latest version of the client to your local machine:

    git clone https://github.com/snowplow/iglu-objc-client.git

If you don't have git installed locally, [install it] [git] first.

#### Copy the client into your project

You first need to copy the client's `SnowplowIgluClient` sub-folder into your XCode project's folder. The command will look something like this:

    cp -r iglu-objc-client/SnowplowIgluClient MyObjcApp/MyObjcApp/

* Replace `MyObjcApp` with the name of your own app, and tweak the source code sub-folder accordingly.
* Next, drag and drop the sub-folder `MyObjcApp/MyObjcApp/SnowplowIgluClient` into your XCode project's workspace.
* Make sure that the suggested options for adding `SnowplowIgluClient` are set **Create groups**, then click **Finish**.

#### Copy required resources (Optional)

The client requires two schemas for initial operation; the first for validating that a JSON is a correct self-describing JSON and the second for validating the resolver-config JSON passed to it in startup.  The client will look for these in a resource bundle named `SnowplowIgluResources`.

To get this bundle you will need to:

* Open the `SnowplowIgluClient.xcworkspace` in XCode.
* Build the `SnowplowIgluResources` schema.
* In your `Products` folder within XCode you should now see a `SnowplowIgluResources.bundle`.
* Copy this bundle to your project.

Alternatively you can also include the standard Snowplow repository in your resolver-config:

```json
{
  "name": "Iglu Central", 
  "vendorPrefixes": [
    "com.snowplowanalytics"
  ],
  "connection": {
    "http": {
      "uri": "http://iglucentral.com"
    }
  }, 
  "priority": 0
}
```

This will allow the client to download the required schemas at runtime.

Done? Now read the [Obj-C client API](Objc-client) to start using the Obj-C client.

[Back to top](#top).
[Back to Iglu setup](Setting-up-Iglu).

[git]: http://git-scm.com/downloads
