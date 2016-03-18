## Overview

### Networking

* `DSOAPI` - subclass of `AFHTTPSessionManager`, handles all requests to the DS API and transforms response into relevant Model classes. 
    - Ideally this class will be split out into a CocoaPod to re-use networking code, like Github's [Octokit](https://octokit.github.io/)

* `DSOUserManager` - singleton class with a `user` property, which stores our logged in `DSOUser` (also referred to as Current User in documentation) 
    - Also contains a `campaigns` property - an array of `DSOCampaign` objects loaded from `DSOAPI`. We store these in memory to avoid making extraneous network calls. This may get refactored to store in Core Data to further cut down on network calls [#734](https://github.com/DoSomething/LetsDoThis-iOS/issues/734) 

### Controllers

* `LDTTabBarController` - Our `LDTAppDelegate` root view controller.
    * Presents modals for Authentication, Reporting Back, and Settings
    * Loads the current user if app starts with a saved API session token
 

* `LDTReactBridge` - implements `RCTBridgeModule` protocol to communicate between native controllers and React Native components

## Building

In our `[LDTAppDelegate application:didFinishLaunchingWithOptions:]`, we compile React Native from either a [local development server or from the offline bundle](https://facebook.github.io/react-native/docs/running-on-device-ios.html) based on the `environment.plist` value for `ReactNativeUseOfflineBundle` (see [#781](https://github.com/DoSomething/LetsDoThis-iOS/pull/781)). 

* When building to device or archiving, make sure your `ReactNativeUseOfflineBundle` is set to `YES` in your `environment.plist`, otherwise the build fails on device with a `npm` not running.

* Alternatively, when developing locally and testing in iOS Simulator,  `ReactNativeUseOfflineBundle` must be set to `NO`. Testing in Simulator with the value set to `YES` will result in a: `Unable to execute JS call: __fbBatchedBridge is undefined` error until we fix [#920](https://github.com/DoSomething/LetsDoThis-iOS/issues/920) -- this may be a local setup issue only.

## Notes

* Don't render a `ListView` within a `View` - it's a [gotcha](http://stackoverflow.com/questions/31492526/rendering-rows-in-react-natives-listview-component)

## Graveyard
Deprecated and removed because they were [refactored as React Components](https://github.com/DoSomething/LetsDoThis-iOS/pull/831):
 
* [LDTCampaignDetailViewController](https://github.com/DoSomething/LetsDoThis-iOS/blob/8681087f29276fa077b50f182d93695ce30cebce/Lets%20Do%20This/Controllers/Campaign/LDTCampaignDetailViewController.m)
*  [LDTProfileViewController](https://github.com/DoSomething/LetsDoThis-iOS/blob/8681087f29276fa077b50f182d93695ce30cebce/Lets%20Do%20This/Controllers/Profile/LDTProfileViewController.m)