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

## Running on an Android simulator

### Prerequisites
* [Android Studio](https://developer.android.com/studio)

### Install Android Studio Tools
Open Android Studio. NOTE: You can exit the start-up screen on the first launch, which is to create a new project. On the startup screen click on the **More Actions** / **Three dots** / **Configure** dropdown and choose **SDK Manager**. 

If you haven't installed an Android SDK yet you may see a warning that says "The Android SDK cannot be found at the filesystem root." To fix this press the **Edit** button in the top-right which will open a wizard. In this wizard, you can leave all the options as their defaults and accept the licenses to download some necessary tools. 

Click on the **SDK Tools** tab and make sure the following options are fully selected:
* Android SDK Build-Tools

### macOS Configuration
On macOS, you need to run a couple of further commands to ensure expo recognises your Android SDK. 

#### Add Android SDK Location to Environment variable
```
[ -d "$HOME/Library/Android/sdk" ] && ANDROID_SDK=$HOME/Library/Android/sdk || ANDROID_SDK=$HOME/Android/Sdk
echo "export ANDROID_SDK=$ANDROID_SDK" >> ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

#### Add Platform tools to your environment variables
```
echo "export PATH=$HOME/Library/Android/sdk/platform-tools:\$PATH" >> ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

#### Reload your environment variables
```
source ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

### Linux configuration
On Linux, you need to run a couple of further commands to ensure expo recognises your Android SDK. These commands assume you're using the Bash shell.

#### Add Android SDK Location to Environment variable
Replace `$ANDROID_SDK` with the location of the file path on the Android SDK field in Android Studio.
```
echo "export ANDROID_SDK={$ANDROID_SDK}" >> ~/.bash_profile
```

#### Reload your environment variables
```
source ~/.bash_profile
```

### Set up a virtual device
On the startup screen click on the **More Actions** / **Three dots** / **Configure** dropdown and choose **SDK Manager**. 

### iOS
#### Install Xcode


## Simulator
### Android
I highly recommend this guide [Android Studio Emulator](https://docs.expo.dev/workflow/android-studio-emulator/) for more detailed information.

### iOS
I highly recommend this guide [Android Studio Emulator](https://docs.expo.dev/workflow/ios-simulator/) for more detailed information