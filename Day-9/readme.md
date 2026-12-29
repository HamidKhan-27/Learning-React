# Day 9 – Redux Fundamentals & Redux Toolkit

## 1. What is Redux?

Redux is a state management library used to manage shared application data in a centralized place.

Instead of passing data through multiple components using props, Redux allows components to access shared state directly from a central Store.

### Why do we need Redux?

Imagine an application with:

- Navbar
- Dashboard
- Profile
- Settings
- Notifications

If multiple components need the same user information, passing props through every component can become difficult.

Redux solves this problem by providing centralized state management.

## 2. Redux vs Context API

| Context API                   | Redux                                  |
| ----------------------------- | -------------------------------------- |
| Built into React              | Separate library                       |
| Uses createContext            | Uses Redux Store                       |
| Uses useContext               | Uses useSelector                       |
| Good for simpler shared state | Useful for complex state management    |
| No additional installation    | Requires Redux Toolkit and React Redux |

**Remember:** Every React application does not need Redux. Use it when centralized state management provides a real benefit.

## 3. Redux Core Concepts

Redux has five important concepts:

### 1. Store

The Store is the central container that holds the application's Redux state.

### 2. State

State is the actual data stored inside Redux.

Example:

```js
{
  counter: {
    count: 0;
  }
}
```

### 3. Action

An Action describes what kind of change should happen.

Examples:

- increment
- decrement
- reset

### 4. Reducer

A Reducer determines how the state should change based on the current state and dispatched action.

### 5. Dispatch

Dispatch sends an action to the Redux Store.

Example:

```js
dispatch(increment());
```

## 4. Redux Data Flow

The basic Redux data flow:

1. User clicks a button.
2. Component dispatches an action.
3. Reducer processes the action.
4. Store updates the state.
5. useSelector reads the updated state.
6. React component re-renders.

```text
User Interaction
       ↓
     Dispatch
       ↓
      Action
       ↓
     Reducer
       ↓
    Redux Store
       ↓
   useSelector
       ↓
 Component Re-render
```

## 5. What is Redux Toolkit?

Redux Toolkit (RTK) is the official recommended way to write Redux logic.

It reduces boilerplate code and makes Redux easier to use.

Important Redux Toolkit functions:

| Function           | Purpose                                   |
| ------------------ | ----------------------------------------- |
| configureStore()   | Creates the Redux Store                   |
| createSlice()      | Creates a slice with reducers and actions |
| useSelector()      | Reads data from Redux Store               |
| useDispatch()      | Dispatches Redux actions                  |
| createAsyncThunk() | Handles asynchronous operations           |

## 6. Install Redux Toolkit

Inside your React project, run:

```bash
npm install @reduxjs/toolkit react-redux
```

- `@reduxjs/toolkit` provides Redux Toolkit.
- `react-redux` connects Redux with React components.

## 7. Project Folder Structure

Our Redux practice project uses this structure:

```text
src/
│
├── redux/
│   ├── store.js
│   └── counterSlice.js
│
├── App.jsx
├── main.jsx
└── index.css
```

## 8. Create Redux Store

File: `src/redux/store.js`

```js
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

### Explanation

- `configureStore()` creates the Redux Store.
- `reducer` registers reducers.
- `counter` is the key used to access counter state.
- `counterReducer` handles counter-related updates.

Our state structure becomes:

```js
{
  counter: {
    count: 0;
  }
}
```

Therefore, we access the count using:

```js
state.counter.count;
```

## 9. What is createSlice()?

`createSlice()` creates a Redux slice containing:

- Slice name
- Initial state
- Reducers
- Automatically generated actions

File: `src/redux/counterSlice.js`

```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  initialState: {
    count: 0,
  },

  reducers: {
    increment: (state) => {
      state.count += 1;
    },

    decrement: (state) => {
      state.count -= 1;
    },

    reset: (state) => {
      state.count = 0;
    },
  },
});

export const { increment, decrement, reset } = counterSlice.actions;

export default counterSlice.reducer;
```

### Understanding the properties

**name:** Identifies the slice.

**initialState:** Defines the starting state.

**reducers:** Contains functions that describe state updates.

**actions:** Automatically generated action creators.

**reducer:** The reducer function registered in the Store.

## 10. Understanding Immer

You might notice that we directly modify state:

```js
increment: (state) => {
  state.count += 1;
};
```

Normally, Redux requires immutable state updates.

Redux Toolkit uses a library called Immer internally.

Immer allows us to write code that looks like direct mutation while producing safe immutable state updates.

## 11. Connect Redux with React

File: `src/main.jsx`

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";

import App from "./App.jsx";
import { store } from "./redux/store";

import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>,
);
```

### What is Provider?

Provider makes the Redux Store available to the React component tree.

The `store` prop connects our Store with React Redux.

Components inside Provider can use `useSelector()` and `useDispatch()`.

## 12. useSelector()

`useSelector()` reads data from the Redux Store.

Syntax:

```js
const value = useSelector((state) => state.someValue);
```

Our example:

```js
const count = useSelector((state) => state.counter.count);
```

Here:

- `state` represents the complete Redux state.
- `counter` is our registered reducer key.
- `count` is the value inside counter state.

## 13. useDispatch()

`useDispatch()` returns the dispatch function.

We use it to send actions to Redux.

Example:

```js
const dispatch = useDispatch();

dispatch(increment());
dispatch(decrement());
dispatch(reset());
```

## 14. Complete Redux Counter Application

File: `src/App.jsx`

```jsx
import { useSelector, useDispatch } from "react-redux";

import { increment, decrement, reset } from "./redux/counterSlice";

function App() {
  const count = useSelector((state) => state.counter.count);

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Redux Counter</h1>

      <h2>Count: {count}</h2>

      <button onClick={() => dispatch(increment())}>Increase</button>

      <button onClick={() => dispatch(decrement())}>Decrease</button>

      <button onClick={() => dispatch(reset())}>Reset</button>
    </div>
  );
}

export default App;
```

## 15. What is Payload?

Payload is additional data passed with an action.

For example, instead of increasing the counter by one, we might want to increase it by five or ten.

### Reducer with Payload

Inside `counterSlice.js`:

```js
incrementByAmount: (state, action) => {
  state.count += action.payload;
},

decrementByAmount: (state, action) => {
  state.count -= action.payload;
},
```

Export the actions:

```js
export const {
  increment,
  decrement,
  reset,
  incrementByAmount,
  decrementByAmount,
} = counterSlice.actions;
```

### Dispatch with Payload

```js
dispatch(incrementByAmount(10));

dispatch(decrementByAmount(5));
```

If the current count is 20:

- Increment by 10 = 30
- Decrement by 5 = 25

The value passed to the action creator becomes `action.payload` inside the reducer.

## 16. Dynamic Payload with useState()

We can use React's `useState()` to store the amount entered by the user.

```jsx
import { useState } from "react";

const [amount, setAmount] = useState(1);
```

Controlled input:

```jsx
<input
  type="number"
  value={amount}
  min="1"
  step="1"
  onChange={(event) => setAmount(Number(event.target.value))}
/>
```

Dynamic handlers:

```jsx
function handleIncrease() {
  dispatch(incrementByAmount(amount));
}

function handleDecrease() {
  dispatch(decrementByAmount(amount));
}
```

Buttons:

```jsx
<button onClick={handleIncrease}>
  Increase By Amount
</button>

<button onClick={handleDecrease}>
  Decrease By Amount
</button>
```

### Why use both useState and Redux?

They have different responsibilities:

**useState:**

- Stores the temporary input amount.
- Manages local component state.

**Redux:**

- Stores the shared counter value.
- Makes the counter available throughout the application.

## 17. Input Validation

We should validate the amount before dispatching an action.

Example:

```jsx
function isValidAmount() {
  return Number.isInteger(amount) && amount > 0;
}

function handleIncrease() {
  if (!isValidAmount()) {
    alert("Please enter a positive whole number");
    return;
  }

  dispatch(incrementByAmount(amount));
}

function handleDecrease() {
  if (!isValidAmount()) {
    alert("Please enter a positive whole number");
    return;
  }

  dispatch(decrementByAmount(amount));
}
```

### Understanding the validation

`Number.isInteger(amount)` checks whether the value is a whole number.

`amount > 0` checks whether the value is greater than zero.

`return` stops the function when validation fails.

This is front-end validation for our practice application.

## 18. Redux DevTools

Redux DevTools helps developers inspect Redux state and actions.

It can help us:

- View current Redux state.
- Inspect dispatched actions.
- Track state changes.
- Debug Redux applications.

Redux Toolkit's `configureStore()` includes Redux DevTools integration by default when the environment supports it.

## 19. Important Redux Terminology

| Term        | Meaning                                  |
| ----------- | ---------------------------------------- |
| Store       | Central container for Redux state        |
| State       | Application data                         |
| Action      | Describes an operation                   |
| Reducer     | Calculates state updates                 |
| Dispatch    | Sends an action                          |
| Payload     | Additional data sent with an action      |
| Slice       | Feature-specific Redux logic             |
| Provider    | Makes Store available to React           |
| useSelector | Reads Redux state                        |
| useDispatch | Sends Redux actions                      |
| Immer       | Enables safe mutation-style reducer code |

## 20. Day 9 Key Takeaways

After completing Day 9, we learned:

- What Redux is and why we use it.
- Difference between Redux and Context API.
- Redux Store, State, Actions, Reducers and Dispatch.
- Redux data flow.
- Redux Toolkit and its advantages.
- How to install Redux Toolkit.
- How to create a Store using `configureStore()`.
- How to create slices using `createSlice()`.
- How to connect Redux with React using Provider.
- How to read state using `useSelector()`.
- How to dispatch actions using `useDispatch()`.
- How to pass data using payload.
- How to combine React `useState()` with Redux.
- How to validate user input before dispatching actions.

## 21. Practice Questions

1. What is the purpose of Redux?
2. What is the difference between Store and State?
3. What does `configureStore()` do?
4. Why do we use `createSlice()`?
5. What is the purpose of Provider?
6. What does `useSelector()` return?
7. What does `useDispatch()` return?
8. What is payload?
9. Why does Redux Toolkit use Immer?
10. Why might we use React `useState()` alongside Redux?

---
