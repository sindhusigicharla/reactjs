# 18. Redux Toolkit

## What is Redux Toolkit?
Redux Toolkit is the official, recommended way to write Redux logic in React applications.

Redux is used for managing global state in larger applications. It helps keep the state predictable and centralized.

Redux Toolkit makes Redux easier to use by reducing boilerplate code.

### Why use Redux Toolkit?
- simpler configuration
- less repetitive code
- built-in tools for state management
- easier debugging
- better structure for medium and large apps

---

## Why Redux?
React components can manage local state using `useState`, but when many components need access to the same data, it becomes difficult to pass props everywhere.

Redux solves this by keeping the application state in one central store.

### Common use cases
- authentication state
- cart state
- user profile data
- theme settings
- app-wide settings

---

## Core Concepts of Redux
Redux works with a few main concepts:

### 1. Store
The store holds the global state of the application.

### 2. Actions
Actions describe what happened in the app.

### 3. Reducers
Reducers decide how the state changes in response to an action.

### 4. Dispatch
Dispatch sends actions to the store.

### 5. Selector
Selectors read data from the store.

---

## Installing Redux Toolkit
Install Redux Toolkit and React Redux:

```bash
npm install @reduxjs/toolkit react-redux
```

---

## Creating a Store
A Redux store is created using `configureStore`.

### Example
```jsx
import { configureStore } from '@reduxjs/toolkit';

export const store = configureStore({
  reducer: {}
});
```

### Explanation
- `configureStore` creates the store.
- The `reducer` object contains all reducers.

---

## Provider
The `Provider` component makes the Redux store available to all components in the app.

### Example
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import { store } from './store';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

---

## Slices
A slice is a collection of Redux logic for a single feature.

It includes:
- initial state
- reducers
- actions

### Example
```jsx
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

### Explanation
- `createSlice` creates the reducer and actions together.
- It reduces boilerplate code.

---

## Using the Reducer
You add the slice reducer to the store.

### Example
```jsx
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});
```

---

## Dispatching Actions
Use `useDispatch` to send actions to the Redux store.

### Example
```jsx
import { useDispatch, useSelector } from 'react-redux';
import { increment, decrement } from './counterSlice';

function Counter() {
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.value);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

### Explanation
- `useDispatch()` gives access to dispatch.
- `useSelector()` reads data from the store.

---

## Selectors
Selectors are functions used to read specific state values.

### Example
```jsx
const selectCount = (state) => state.counter.value;
```

They make your code cleaner and easier to maintain.

---

## Immutability in Redux Toolkit
Redux Toolkit uses Immer internally, so you can write state updates in a mutable-like way.

### Example
```jsx
reducers: {
  increment: (state) => {
    state.value += 1;
  }
}
```

Even though it looks like mutation, Redux Toolkit handles it safely.

---

## Async Logic with createAsyncThunk
`createAsyncThunk` is used for async operations such as fetching data from an API.

### Example
```jsx
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const fetchUsers = createAsyncThunk('users/fetchUsers', async () => {
  const response = await fetch('https://jsonplaceholder.typicode.com/users');
  return response.json();
});

const usersSlice = createSlice({
  name: 'users',
  initialState: { data: [], loading: false, error: null },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});

export default usersSlice.reducer;
```

### Explanation
- `createAsyncThunk` handles pending, fulfilled, and rejected states.
- This is useful for API calls.

---

## Redux Toolkit Folder Structure
A common structure looks like this:

```text
src/
  app/
    store.js
  features/
    counter/
      counterSlice.js
    users/
      usersSlice.js
```

### Explanation
- `app/store.js` contains the main store.
- Each feature has its own slice file.

---

## Example: Counter App
```jsx
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    }
  }
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

### Store
```jsx
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});
```

### Component
```jsx
import { useDispatch, useSelector } from 'react-redux';
import { increment, decrement } from './counterSlice';

function Counter() {
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.value);

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

---

## Advantages of Redux Toolkit
- less boilerplate than traditional Redux
- easier to understand
- built-in support for async operations
- use of Immer for simpler state updates
- good for large-scale projects

---

## When to Use Redux Toolkit
Use Redux Toolkit when:
- many components need shared state
- state becomes complex
- app needs predictable state updates
- data should be managed centrally

It may be overkill for small applications that only need local component state.

---

## Summary
Redux Toolkit is the modern way to use Redux in React applications. It simplifies store setup, reducers, actions, and async logic. It is ideal for managing global state in larger and more complex React projects.
