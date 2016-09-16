
# Basic Usage: Unhandled errors (Automatic dispatch):

1. Include React Native Bugsnag in your React Native app:  

  ```js
  import Bugsnag from 'react-native-bugsnag';
  ```
 

2. Anywhere in the code:


  ```js
let bugsnag = new Bugsnag({suppressDevErrors:false});   //This initializes the singleton
  ```

Congratulations!! That was it. You just initialized RNBugsnag. Thats ALL you had to do, now whenever an error is thrown it will be dispatched to the Bugsnag dashboard. 

###Did you know? 
> `new Bugsnag()` returns the same instance of the singleton no matter how many times you call it.

At that point you have basic native error reporting functionality working. Any unhandled javascript or native errors thrown will be reported to Bugsnag without any more lines of code.


# Other things you can do:
#### Setting the identifier for the user at some other point in code:

This will let you know more details about the person that got the crash.

```js
    bugsnag.setIdentifier("aUserId", "aUserEmail", "userFullname");
```

#### Logging breadcrumbs

> In order to understand what happened in your application before each crash, it can be helpful to leave short log statements that we call breadcrumbs. The last several breadcrumbs are attached to a crash to help diagnose what events lead to the error. – Bugsnag

```js
  bugsnag.leaveBreadcrumb("some actions were done")
```

#### Setting Release Stage

> In order to distinguish between errors that occur in different stages of the application release process a release stage is sent to Bugsnag when an error occurs – Bugsnag

```js
  bugsnag.setReleaseStage("staging");
```

#### Setting Context

> Bugsnag uses the concept of “contexts” to help display and group your errors. Contexts represent what was happening in your application at the time an error occurs. – Bugsnag

```js
  bugsnag.setContext("loginPage");
```

#### Setting AppVersion

> If you want to manually track in which versions of your application each exception happens, you can set appVersion. – Bugsnag

This will be useful when using OTA updates.

```js
  bugsnag.setAppVersion(`${appBinaryVersion}(${codepushBundleVersion})`);
```

#### Handled errors (Manual dispatch):

You can manually create an exception using the following command:

```js
  bugsnag.notify("TestExceptionName", "TestExceptionReason", "error");
```

The third parameter is the severity of the notification, it can be one of the following:

- "error"
- "warning"
- "info"

<!-- | method | parameters (body) | Description | Returns|
|---------------|-------------------------------------------------|--------------------------------------------------------------|-----|
| **setIdentifier** | {`userId`:string, `userEmail`: string, `userFullname`: string} |  This function sets the id of the user that we will be logging.| Promise | -->


