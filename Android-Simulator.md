## Introduction 
This is a guide for running EV Charging Analyser on an Android Simulator. This can be done on Windows, macOS or Linux.

## Additional information
I highly recommend this guide [Expo Docs iOS Simulator](https://docs.expo.dev/workflow/ios-simulator/) which this guide is based on for more detailed information.
## Prerequisites
* [Android Studio](https://developer.android.com/studio)

## Install Android Studio Tools
Open Android Studio. NOTE: You can exit the start-up screen on the first launch, which is to create a new project. On the startup screen click on the **More Actions** / **Three dots** / **Configure** dropdown and choose **SDK Manager**. 

If you haven't installed an Android SDK yet you may see a warning that says "The Android SDK cannot be found at the filesystem root." To fix this press the **Edit** button in the top-right which will open a wizard. In this wizard, you can leave all the options as their defaults and accept the licenses to download some necessary tools. 

Click on the **SDK Tools** tab and make sure the following options are fully selected:
* Android SDK Build-Tools

## macOS Configuration
On macOS, you need to run a couple of further commands to ensure expo recognises your Android SDK. 

### Add Android SDK Location to Environment variable
```
[ -d "$HOME/Library/Android/sdk" ] && ANDROID_SDK=$HOME/Library/Android/sdk || ANDROID_SDK=$HOME/Android/Sdk
echo "export ANDROID_SDK=$ANDROID_SDK" >> ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

### Add Platform tools to your environment variables
```
echo "export PATH=$HOME/Library/Android/sdk/platform-tools:\$PATH" >> ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

### Reload your environment variables
```
source ~/`[[ $SHELL == *"zsh" ]] && echo '.zshenv' || echo '.bash_profile'`
```

## Linux configuration
On Linux, you need to run a couple of further commands to ensure expo recognises your Android SDK. These commands assume you're using the Bash shell.

### Add Android SDK Location to Environment variable
Replace `$ANDROID_SDK` with the location of the file path on the Android SDK field in Android Studio.
```
echo "export ANDROID_SDK={$ANDROID_SDK}" >> ~/.bash_profile
```

### Reload your environment variables
```
source ~/.bash_profile
```

## Set up a virtual device
On the startup screen click on the **More Actions** / **Three dots** / **Configure** dropdown and choose **SDK Manager**. 
