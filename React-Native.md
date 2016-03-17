`LDTAppDelegate -(BOOL)application:didFinishLaunchingWithOptions:` determines whether to run React Native from a [local development server or from the offline bundle](https://facebook.github.io/react-native/docs/running-on-device-ios.html) based on the `environment.plist` value for `ReactNativeUseOfflineBundle` (see [#781](https://github.com/DoSomething/LetsDoThis-iOS/pull/781)). 

When building to device or archiving, make sure your `ReactNativeUseOfflineBundle` is set to `YES` in your `environment.plist`, otherwise the build fails on device with a `npm` not running.

Alternatively, when testing in Simulator,  `ReactNativeUseOfflineBundle` must be set to `NO`. Testing in Simulator with the value set to `YES` will result in a: `Unable to execute JS call: __fbBatchedBridge is undefined` error until we fix [#920](https://github.com/DoSomething/LetsDoThis-iOS/issues/920) -- this may be a local setup issue only.

## Notes

* Don't render a `ListView` within a `View` - it's a [gotcha](http://stackoverflow.com/questions/31492526/rendering-rows-in-react-natives-listview-component)

## Native Code graveyard
Deprecated and removed because they were [refactored as React Components](https://github.com/DoSomething/LetsDoThis-iOS/pull/831):
 
* [LDTCampaignDetailViewController](https://github.com/DoSomething/LetsDoThis-iOS/blob/8681087f29276fa077b50f182d93695ce30cebce/Lets%20Do%20This/Controllers/Campaign/LDTCampaignDetailViewController.m)
*  [LDTProfileViewController](https://github.com/DoSomething/LetsDoThis-iOS/blob/8681087f29276fa077b50f182d93695ce30cebce/Lets%20Do%20This/Controllers/Profile/LDTProfileViewController.m)