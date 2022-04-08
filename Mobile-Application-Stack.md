## JavaScript
Everything in this stack is built on [JavaScript](https://www.javascript.com/).

## TypeScript
Everything in this project is written in [TypeScript](https://www.typescriptlang.org/). TypeScript is a strongly typed language and compiler that extends JavaScript. 

## React Native
The mobile application is written using [React Native](https://reactnative.dev/). React Native is a JavaScript framework that allows you to create cross-platform mobile applications while still having access to native features and UI components. React Native is designed similarly to [React](https://reactjs.org/) which is a library for building User Interfaces in JavaScript. 

### Differences with React
You can write most functional React code in a React Native project but will need to write in a different markup language. React uses JSX which builds JavaScript features on standard HTML, while React Native builds upon its own components.

For example, this is a basic example of JSX in React:
```
<div className="example-class">
  <p>Hello World!</p>
</div>
``` 

This translates to this in React Native:
```
<View style={styles.example}>
  <Text>Hello World!</Text>
</View>
```

## Expo
There are two main CLIs to create and manage React Native applications: The [React Native CLI](https://reactnative.dev/docs/environment-setup) is best used for current mobile developers that need to build native modules (written in Java, Kotlin or Swift) for added performance. However, a React Native project is managed easier using Expo. [Expo](https://expo.dev/) is a suite of utilities for React Native: that provides many useful features such as a full build and deployment tool and it is a lot easier to get set up with compared to React Native CLI.

## React Navigation
[React Navigation](https://reactnavigation.org/) is a tool for routing and navigation within a React Native application. It is used to create on-screen elements such as headers and footers e.g. application bar on pages. Most of the content for React Navigation can be found under `/navigation` and some TypeScript types can be found under `/types.tsx`.

## React Native Paper
[React Native Paper](https://callstack.github.io/react-native-paper/) is a collection of React Native components that are designed to follow Google's Material UI design guidelines. React Native Paper is only used for inputs on the Login and Register screens found under `/screens/LoginScreen.tsx` and `/screens/RegisterScreen.tsx`. Most of the application's design is not written using any UI library.

## React Query
[React Query](https://react-query.tanstack.com/) is a data-fetching library for React. We use it to connect to the API to query and mutate data. Under the hood, we use axios to fetch the data from the API, which can be found under the `/api` directory and types for the variables and the response can be found under `/api/dtos`. We then use react-query in each of the screens to deal with the manage the state of the component and the success and error responses.

## Formik
[Formik](https://formik.org/) is a tool for React for managing forms. It is used to manage items such as validation for the Login and Register forms found under `/screens/LoginScreen.tsx` and `/screens/RegisterScreen.tsx`.

## Zustand
[Zustand](https://github.com/pmndrs/zustand) is a hooks-based state-management solution for React. It's not used very much in this application but is used to store information such as Login credentials. The Zustand stores and their types can be found under `/stores`.