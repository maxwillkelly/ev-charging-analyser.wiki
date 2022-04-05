## Description
This article will teach you how to set up and build the application for general development.

## Main Prerequisties
* [Node.js LTS](https://nodejs.org/en/)
* [Yarn v1](https://classic.yarnpkg.com/lang/en/)
* [Git](https://git-scm.com/)
* [Watchman](https://facebook.github.io/watchman/docs/install#buildinstall) (Only required for macOS and Linux)

## Getting started
### Clone the Github
You can use many tools to clone the Github for this repository, my favourite is a tool called [Gitkraken](https://www.gitkraken.com/) which you can download for free with a [Github Student](https://education.github.com/pack) account. However, for the purposes of this tutorial you can just run:
```
git clone https://github.com/maxwillkelly/ev-charging-analyser.git
```

### Install expo-cli
To install the expo-cli which we will use to run the application, we can run:
```
npm install -g expo-cli
```

### Install dependencies
To install the dependencies of our application.
```
yarn install
```

### Start development server
To start a basic development server that you can use for iOS/Android devices or simulators, you run:
```
yarn start
```

### Running on your phone
You can run a development build of the application without having to set up a simulator. However, any application you run on your phone won't be able to connect to a locally-run API version (at least without hosting it). To do this you need to install Expo Go on your phone via either the [Google Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent) or the [App Store](https://apps.apple.com/app/apple-store/id982107779) on iOS.

You should then be able to log in using your expo account and start the development server, although it can be fiddly you should be able with relative ease to get the project running on your phone: with support for features such as hot reloading. Just make sure both your computer and your phone are connected to the same network otherwise this will not work!

### Start simulators
To start simulators for Android and iOS, you can run:
```
yarn android
```

```
yarn ios
```

## Simulator Prequestites
* [Android Studio]()
* [Xcode]()

## Simulator
### Android
I highly recommend this guide [Android Studio Emulator](https://docs.expo.dev/workflow/android-studio-emulator/) for more detailed information.

### iOS
I highly recommend this guide [Android Studio Emulator](https://docs.expo.dev/workflow/ios-simulator/) for more detailed information