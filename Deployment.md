## Introduction
To deploy the mobile application, Expo has a build tool, EAS CLI that can be used to compile a manage a variety of different deployments. In this project, the EAS CLI uploads the source code to Expo's build service which then builds and hosts an APK file which can be installed on an Android device.

## Environments
There are three main profiles that are used to develop the mobile application. Though they actually don't vary that much, they are:
* **Development:** This is used when the application is launched using the development server, this uses the back-end configured by the developer using a .env file.
* **Staging:** This is a deployed environment which uses the Staging back-end.
* **Production:** This is a deployed environment which uses the Production back-end.

This guide will teach you how to deploy a deployed environment.

## Limitations
Currently, the EAS Configuration file at `eas.json` is only set up to produce APK files that are installable on Android devices. You can visit the [EAS Configuration Docs](https://docs.expo.dev/build/eas-json/) for more information on how to edit this file to perform other deployments.

## Install EAS
We need to install the EAS CLI to perform a deployment:
```
npm install -g eas-cli
```

## Starting a deployment
To start a deployment, you run:

```
eas build --profile {insert profile here} --platform {insert platform here}
```

For example, to run a staging android deployment, you run:
```
eas build --profile staging --platform android
```

## More information
For more information check out the [EAS Build Docs](https://docs.expo.dev/build/introduction/).