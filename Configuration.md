## Introduction
Thankfully, there's not much to configure in the mobile application but there are a few files to pay attention to

## app.json
`app.json` is the main configuration file for an expo project. Fortunately, you shouldn't have to change too much about it apart from two main items.

### Google Maps API Key
The API Key for Google Maps is essential as the application incorporates Google Maps natively. You can generate a key for free [Get Google Maps API Key](https://developers.google.com/maps/documentation/embed/get-api-key).

## app.config.js
### API Test URL
The variable `API_TEST_URL` is the variable that holds the API URL that is used when the application is not being deployed and running in development mode.

## tsconfig.json
`tsconfig.json` is the main configuration file for TypeScript, it can be used to adjust various options of errors that are shown to make static typing more or less strict. You can read more about it here [tsconfig.json Docs](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html)