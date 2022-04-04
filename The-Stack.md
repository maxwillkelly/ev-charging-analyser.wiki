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
[React Navigation](https://reactnavigation.org/) is a tool for routing and navigation within a React Native application. It is used to create on-screen elements such as headers and footers e.g. application bar on pages. 

## React Query
[React Query](https://react-query.tanstack.com/) is a data-fetching library for React 

## Formik
[Formik](https://formik.org/) is a tool for React for managing forms.

## Zustand
[Zustand](https://github.com/pmndrs/zustand) is a hooks-based state-management solution for React. 