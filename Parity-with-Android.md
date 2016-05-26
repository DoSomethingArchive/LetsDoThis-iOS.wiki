### Missing functionality

* Campaign Resources section [iOS#1014](https://github.com/DoSomething/LetsDoThis-iOS/issues/1014) -- should allow for saving Campaign attachments (PDF's) for offline / printing in [iOS#1031](https://github.com/DoSomething/LetsDoThis-iOS/issues/1031)

* Potential: [Campaign webview URL for Organation campaign](https://docs.google.com/a/dosomething.org/document/d/1Z64cd2ebJkO-VZk2LGlDJchA5sAoJmcdt72KUGrBb5g/edit?usp=sharing)

### Blocked by design

* Sponsor images colors (we had to hardcode NewsCorp to avoid [iOS#1002](https://github.com/DoSomething/LetsDoThis-iOS/issues/1002))

### Known issues

#### Features
* Change photo from profile [android#243](https://github.com/DoSomething/LetsDoThis-Android/issues/243)
* Display self reportback on completed Campaign view - [android#193](https://github.com/DoSomething/LetsDoThis-Android/issues/193)

#### Bugs
* Networking error message [android#248](https://github.com/DoSomething/LetsDoThis-Android/issues/248)
* Profile sort - [android#242](https://github.com/DoSomething/LetsDoThis-Android/issues/242)

### Refactor

* Cause List/Detail (Actions tab) colors, images, and headlines are currently hardcoded -- iOS pulls from the DS News API `get_category_index`  endpoint

* As mentioned in [android#273](https://github.com/DoSomething/LetsDoThis-Android/issues/273) -- rebuild native News Feed instead of React Native? (React Native currently at v26, and releases happen faster than we are likely to keep up with on Android. We definitely see our fair share of [crash reports](https://github.com/DoSomething/LetsDoThis-Android/issues/278) referencing React Native code)
