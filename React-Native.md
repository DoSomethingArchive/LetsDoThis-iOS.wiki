`RCT_EXPORT_METHOD` functions call this

````
dispatch_async(dispatch_get_main_queue(), ^{
    // code here
});
````
to avoid this:
http://stackoverflow.com/questions/28302019/getting-a-this-application-is-modifying-the-autolayout-engine-error