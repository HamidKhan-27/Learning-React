# Day 10 – Advanced Redux Toolkit & Async Thunk

## 1. Multiple Redux Slices

Real-world applications mein multiple features hote hain, jaise:

- Counter
- User
- Products
- Cart
- Authentication

Har feature ki separate Redux slice ho sakti hai.

Example folder structure:

```text
src/
├── redux/
│   ├── store.js
│   ├── counterSlice.js
│   ├── userSlice.js
│   └── usersSlice.js
├── App.jsx
└── main.jsx
```

## 2. Multiple Reducers in One Store

File: `src/redux/store.js`

```js
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "./counterSlice";
import userReducer from "./userSlice";
import usersReducer from "./usersSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
    user: userReducer,
    users: usersReducer,
  },
});
```

Each reducer manages its own slice of the global Redux state.

State structure:

```js
{
  counter: {
    count: 0
  },
  user: {
    name: "",
    email: ""
  },
  users: {
    users: [],
    loading: false,
    error: null
  }
}
```

Accessing state:

```js
state.counter.count
state.user.name
state.users.users
```

## 3. Using Multiple Slices in React

`useSelector()` reads data from Redux:

```jsx
const count = useSelector(
  (state) => state.counter.count
);

const user = useSelector(
  (state) => state.user
);
```

`useDispatch()` dispatches actions:

```jsx
const dispatch = useDispatch();

dispatch(increment());

dispatch(
  setUser({
    name: "Hamid",
    email: "hamid@example.com",
  })
);

dispatch(clearUser());
```

## 4. Redux DevTools

Redux DevTools is a browser extension used to inspect and debug Redux applications.

Important features:

- Inspect dispatched actions.
- View current Redux state.
- Compare state changes.
- Inspect action payloads.
- Debug asynchronous operations.

Redux Toolkit's `configureStore()` enables Redux DevTools integration by default in supported development environments.

## 5. What is createAsyncThunk()?

`createAsyncThunk()` is a Redux Toolkit function used to handle asynchronous operations, such as API requests.

Import:

```js
import { createAsyncThunk } from "@reduxjs/toolkit";
```

Syntax:

```js
export const fetchUsers = createAsyncThunk(
  "users/fetchUsers",
  async () => {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    return await response.json();
  }
);
```

### Explanation

- `fetchUsers`: Async action creator.
- `"users/fetchUsers"`: Unique action type prefix.
- `fetch()`: Sends API request.
- `response.ok`: Checks HTTP response status.
- `response.json()`: Converts response into JavaScript data.
- `return`: Sends fetched data as fulfilled payload.

## 6. Three Async States

`createAsyncThunk()` automatically generates three action types.

| Action | Meaning |
|---|---|
| pending | Request is in progress |
| fulfilled | Request completed successfully |
| rejected | Request failed |

Examples:

```js
fetchUsers.pending
fetchUsers.fulfilled
fetchUsers.rejected
```

## 7. What is extraReducers?

`extraReducers` handles actions generated outside the slice's normal reducers, including `createAsyncThunk()` actions.

Example:

```js
extraReducers: (builder) => {
  builder
    .addCase(fetchUsers.pending, (state) => {
      state.loading = true;
      state.error = null;
    })

    .addCase(fetchUsers.fulfilled, (state, action) => {
      state.loading = false;
      state.users = action.payload;
    })

    .addCase(fetchUsers.rejected, (state, action) => {
      state.loading = false;
      state.error = action.error.message;
    });
}
```

## 8. Complete Users Slice

File: `src/redux/usersSlice.js`

```js
import {
  createSlice,
  createAsyncThunk,
} from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk(
  "users/fetchUsers",
  async () => {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    return await response.json();
  }
);

const initialState = {
  users: [],
  loading: false,
  error: null,
};

const usersSlice = createSlice({
  name: "users",
  initialState,
  reducers: {},

  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })

      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })

      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});

export default usersSlice.reducer;
```

## 9. Fetching API Data in React

Import:

```jsx
import { useEffect } from "react";
import { useSelector, useDispatch } from "react-redux";
import { fetchUsers } from "./redux/usersSlice";
```

Access Redux state:

```jsx
const users = useSelector(
  (state) => state.users.users
);

const loading = useSelector(
  (state) => state.users.loading
);

const error = useSelector(
  (state) => state.users.error
);
```

Dispatch API request:

```jsx
const dispatch = useDispatch();

useEffect(() => {
  dispatch(fetchUsers());
}, [dispatch]);
```

## 10. Displaying Users

```jsx
<h1>Users App</h1>

{loading && <p>Loading users...</p>}

{error && <p>Error: {error}</p>}

{!loading && !error && (
  <div>
    {users.map((user) => (
      <div key={user.id}>
        <h3>{user.name}</h3>
        <p>{user.email}</p>
        <p>{user.phone}</p>
      </div>
    ))}
  </div>
)}
```

## 11. API Error Handling

When an API request fails, `fetchUsers.rejected` is triggered.

The rejected reducer updates:

```js
state.loading = false;
state.error = action.error.message;
```

Example error:

```text
Failed to fetch users
```

Important: `fetch()` does not automatically reject for HTTP error statuses such as 404. That's why we check `response.ok` and throw an error.

## 12. Redux Data Flow

```text
React Component
      |
      v
dispatch(fetchUsers())
      |
      v
createAsyncThunk
      |
      v
API Request
      |
      v
pending
      |
      v
API Response
      |
      +------ Success ------> fulfilled
      |                         |
      |                         v
      |                    Store Updated
      |
      +------ Failure ------> rejected
                                |
                                v
                           Error Updated
```

## 13. Day 10 Key Takeaways

After completing Day 10, we learned:

- Multiple Redux slices.
- Multiple reducers in one Store.
- How to access different slices using `useSelector()`.
- How to dispatch actions from multiple slices.
- Redux DevTools installation and debugging.
- `createAsyncThunk()`.
- Pending, fulfilled and rejected states.
- `extraReducers`.
- API fetching with Redux.
- Loading, success and error handling.
- Displaying API data in React.
- Testing failed API requests.

---