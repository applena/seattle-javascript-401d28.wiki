# Native React Deployment Training
https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7

* What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us.

## how to update
1. Over-the-Air (OTA)
2. App Store

# Deploying Native React
https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed

## iOS
* Create a development account with apple (this can take some time for verification so do it early — $99/year)
* Add app icons to your app (I typically use this tool to generate all necessary sizes)
* Add splash screens to your app (I typically use this tool to generate all necessary sizes)
* Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
* Select your explicit app id as the bundle identifier in Xcode
* Create development and production certificates for your app (Fastlane match can help with this)
* Create development and production provisioning profiles for your app (Fastlane match can help with this)
* Create app in iTunes Connect
* Upload

## Android
* Create Google Play Developer Account ($25)
* Add app icons to your app (I typically use this tool to generate all necessary sizes)
* Add splash screens to your app (I typically use this tool to generate all necessary sizes)
* Update the package name of your application
* Generate the Signed Production APK
* Create app in the Google Play Console
* Upload