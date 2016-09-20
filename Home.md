# React Native Bugsnag [![npm version](https://badge.fury.io/js/react-native-bugsnag.svg)](https://badge.fury.io/js/react-native-bugsnag)

Easily add **[Bugsnag](https://bugsnag.com/)** exception monitoring support to your React Native application.
This is a third party library and we are NOT affiliated with Bugsnag.

A logical way to use this library would be:

1. Create an account to bugsnag and get a project id
2. [Install (and configure*) this library](https://github.com/SudoPlz/react-native-bugsnag/wiki/Installation-(How-to-setup))
3. [(Optional) Upload sourcemaps of your project to bugsnag
(in case you need to deobfuscate errors coming from minified javascript)](https://github.com/SudoPlz/react-native-bugsnag/wiki/Translating-minified-gibberish-errors-(consuming-sourcemaps))
4. Enjoy



<sub>*By configure I mean set the id of your bugsnag project, install the cocoapod associated and write some init native code exactly as described in the installation guide.</sub>