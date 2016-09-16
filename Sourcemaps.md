
## Source maps

In order to get a readable stacktrace with the exact place the error took place all you need to do is  [create sourcemaps for your app](http://stackoverflow.com/questions/34715106/how-to-added-sourcemap-in-react-native-for-production), then [upload them to bugsnag](http://docs.bugsnag.com/api/js-source-map-upload/#uploading-source-maps)  and then make your project of **type Javascript** in the bugsnag dashboard, (you do that from their Settings screen). I did that and now I get a translated stacktrace I can read.
