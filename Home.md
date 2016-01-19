## Getting started
### Installation
Run `pod install` to create `Lets Do This.xcworkspace.` Working on the News Feed requires installing [React Native locally](https://facebook.github.io/react-native/docs/getting-started.html#requirements).

#### Untracked files
Add the following files to the project, which are untracked in our repo:
* Lets Do This/keys.plist
* Lets Do This/Resources/Fonts/Brandon_bld.otf
* Lets Do This/Resources/Fonts/Brandon_med.otf

## Contributing
* We use [Gitflow](http://nvie.com/posts/a-successful-git-branching-model/) for branching.
* We're  adhering to [Ray Wenderlich's style guide.](https://github.com/raywenderlich/objective-c-style-guide)

## React Native
We're using React Native to render the News Feed.  The `LDTNewsFeedViewController` view is set to a [`RCTRootView`](https://github.com/facebook/react-native/blob/master/React/Base/RCTRootView.h) which embeds a `NewsFeedView` React Native component.

The `NewsFeedView` queries the LDT News API to populate the News Feed content and render it as a React Native `ListView`.


### Building locally
Our `LDTAppDelegate` stores a global `jsLocation` property that all `RCTRootView` classes should use, in order to make local development easier.  Developing from `localhost` requires running the command below in the project directory (you'll see a red React Screen of Death if you build without it):

 `(JS_DIR=`pwd`/ReactComponent; cd node_modules/react-native; npm run start -- --root $JS_DIR)`

### Hacks for now:
To develop locally, I comment/uncomment relevant lines in `LDTAppDelgate - (BOOL)application:didFinishLaunchingWithOptions:` (see inline comments).

To compile any `index.io.js` changes to the `main.jsbundle`, run this in the project directory:

`curl 'http://localhost:8081/index.ios.bundle?platform=ios&dev=true' -o main.jsbundle`

Looking to solve this with a build step in [#752](https://github.com/DoSomething/LetsDoThis-iOS/issues/752)
