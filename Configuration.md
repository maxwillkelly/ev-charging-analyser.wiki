## Introduction
Thankfully, there's not much to configure in the mobile application but there are a few files to pay attention to

## app.json
`app.json` is the main configuration file for an expo project. Fortunately, you shouldn't have to change too much about it apart from two main items.

### Google Maps API Key
The API Key for Google Maps is essential as the application incorporates Google Maps natively. You can generate a key for free [Get Google Maps API Key](https://developers.google.com/maps/documentation/embed/get-api-key).

## app.config.js
`app.config.js` is a file for dynamic configuration in the expo. Any configuration that cannot be written in JSON can be written here.

### API Test URL
The variable `API_TEST_URL` is the variable that holds the API URL that is used when the application is not being deployed and running in development mode.

## eas.json
`eas.json` is the main configuration file for EAS CLI and its services. This is used to configure deployments of the application. You can visit the [EAS Configuration Docs](https://docs.expo.dev/build/eas-json/) for more information.

## tsconfig.json
`tsconfig.json` is the main configuration file for TypeScript, it can be used to adjust various options of errors that are shown to make static typing more or less strict. You can read more about it here [tsconfig.json Docs](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html)