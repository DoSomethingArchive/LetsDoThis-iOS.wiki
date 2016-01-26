## Getting started
### Installation
Run `pod install` to create `Lets Do This.xcworkspace.` Working on the News Feed requires installing [React Native locally](https://facebook.github.io/react-native/docs/getting-started.html#requirements).

#### Untracked files
Add the following files to the project, which are untracked in our repo:
* Lets Do This/keys.plist
* Lets Do This/environment.plist
* Lets Do This/Resources/Fonts/Brandon_bld.otf
* Lets Do This/Resources/Fonts/Brandon_med.otf

## Contributing
* We use [Gitflow](http://nvie.com/posts/a-successful-git-branching-model/) for branching.
* We're  adhering to [Ray Wenderlich's style guide.](https://github.com/raywenderlich/objective-c-style-guide)

## React Native
We're using React Native to render the News Feed.  

The `LDTNewsFeedViewController` view is set to a [`RCTRootView`](https://github.com/facebook/react-native/blob/master/React/Base/RCTRootView.h) which embeds a `NewsFeedView` React Native component.  The `NewsFeedView` queries the LDT News API to populate the News Feed content and render it as a React Native `ListView`.

### Local development
`LDTAppDelegate.jsCodeLocation` is a `NSURL` property which all `RCTRootView` instances should use to facilitate local development.
````
NSURL *jsCodeLocation = ((LDTAppDelegate *)[UIApplication sharedApplication].delegate).jsCodeLocation;
RCTRootView *rootView = [[RCTRootView alloc] initWithBundleURL:jsCodeLocation moduleName: @"NewsFeedView" initialProperties:nil launchOptions:nil];
````

`LDTAppDelegate -(BOOL)application:didFinishLaunchingWithOptions:` determines whether to run React Native from a [local development server or from the offline bundle](https://facebook.github.io/react-native/docs/running-on-device-ios.html) based on the `environment.plist` value for `"ReactNativeUseOfflineBundle"` (see [#781](https://github.com/DoSomething/LetsDoThis-iOS/pull/781)). 
