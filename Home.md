Welcome to the learn-redux-toolkit wiki!

## Key Components

```sh
npm install @reduxjs/toolkit react-redux
```
This consists of 4 libraries:
- ***redux*** : core library, state management
- ***immer*** : allows to mutate state
- ***redux-thunk*** : handles async actions
- ***reselect*** : simplifies reducer functions

Another additional library that is important is ***react-redux*** as this allows react app to connect to reduct

## Basics

#### Store
- Entire state of the application similar to context api
- The steps are to create store.js

### Base structure
```js
// import the library
import { configureStore } from '@reduxjs/toolkit';
export const store = configureStore({
 ...
 reducer: {},
});
```
