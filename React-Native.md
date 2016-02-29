## Build / Archive

When building to device or archiving, make sure your `ReactNativeUseOfflineBundle` is set to `YES` in your environment.plist, otherwise nothing will work when you build to device.

Alternatively, when testing in Simulator,  `ReactNativeUseOfflineBundle` must be set to `NO`. Testing in Simulator with the value set to `YES` will result in a: `Unable to execute JS call: __fbBatchedBridge is undefined` error.

## Notes

* `RCT_EXPORT_METHOD` functions use `dispatch_async(dispatch_get_main_queue()` to avoid this warning:
http://stackoverflow.com/questions/28302019/getting-a-this-application-is-modifying-the-autolayout-engine-error

* https://github.com/refinery29/react-native-cheat-sheet - helpful notes from refinery29

* Don't render a `ListView` in a `View` unless you want to spend 3 hours wondering why your code doesn't work: http://stackoverflow.com/questions/31492526/rendering-rows-in-react-natives-listview-component