###Step 1

First of all go to the [Busnag Dashboard](https://app.bugsnag.com/) and create one or more projects (read on to decide how many you need). 
You can:
 - either create a single project (of type javascript) that handles errors from every source (all iOS, Android, and react-native). (This is my preferred method)
 - or you can use two separate projects (of types ios and java) to logically separate the stack traces generated on each platform respectively.


p.s: One of the guys from Bugsnag told me that in time they plan to add a project of type `hybrid`, that would have several benefits.

####More details about the lines above - if not interested move to Step 2

Below you can see how each error is handled based on what kind of project you setup in the Bugsnag dashboard.

ProjectTypes / Platform error | iOS native induced error | Android native induced error  | React-Native javascript induced error
| ------------- | :-------------: | :-------------: | :-------------: |
| Bugsnag iOS project type  | :white_check_mark:   | :x:   | :x: |
| Bugsnag Android project  | :x:   | :white_check_mark:   | :x:  |
| Bugsnag javascript project  (one project for all errors) | :white_check_mark:   | :white_check_mark:   | :white_check_mark:  |


p.s: Bugsnag claims to be working on a hybrid project type that can detect different types of stack traces better.