# React – Day 8

## Context API & State Management

### 1. What is Prop Drilling?

Prop Drilling happens when data is passed from a parent component to deeply nested child components through props.

Example:

```text
App
 └── Dashboard
      └── Profile
           └── User
```

If only User needs the data, Dashboard and Profile still have to forward the props.

**Problem:** Passing props through many components makes code harder to maintain.

### 2. What is Context API?

Context API is a React feature that allows us to share data between multiple components without manually passing props through every intermediate component.

Common use cases:

- User authentication
- Light / Dark theme
- Language settings
- Shared application preferences

### 3. createContext()

`createContext()` creates a Context object.

**UserContext.jsx**

```jsx
import { createContext } from "react";

const UserContext = createContext();

export default UserContext;
```

Important points:

- `createContext()` creates a Context.
- `UserContext` stores the Context reference.
- We export it to use in other components.

### 4. Provider

Provider makes Context data available to its child components.

Syntax:

```jsx
<UserContext.Provider value={user}>
  <Dashboard />
</UserContext.Provider>
```

- `UserContext.Provider` provides the data.
- `value` contains the shared data.
- Child components can access this data through Context.

### 5. useContext()

`useContext()` is a React Hook used to access data from Context.

Syntax:

```jsx
import { useContext } from "react";
import UserContext from "../context/UserContext";

const user = useContext(UserContext);
```

It returns the current value of the specified Context.

### 6. Complete Context API Example

**App.jsx**

```jsx
import UserContext from "./components/context/UserContext";
import Dashboard from "./components/Dashboard";

function App() {
  const user = "Hamid";

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}

export default App;
```

**Dashboard.jsx**

```jsx
import Profile from "./Profile";

function Dashboard() {
  return <Profile />;
}

export default Dashboard;
```

**Profile.jsx**

```jsx
import User from "./User";

function Profile() {
  return <User />;
}

export default Profile;
```

**User.jsx**

```jsx
import { useContext } from "react";
import UserContext from "./context/UserContext";

function User() {
  const user = useContext(UserContext);

  return <h1>Welcome, {user}</h1>;
}

export default User;
```

Output:

```text
Welcome, Hamid
```

Notice that Dashboard and Profile do not need to receive or forward user props.

### 7. Context API with useState()

Context can share dynamic state and functions, not just static values.

Example: Light / Dark Theme Switcher.

**App.jsx**

```jsx
import { useState } from "react";
import UserContext from "./components/context/UserContext";
import Dashboard from "./components/Dashboard";

function App() {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme((previousTheme) => (previousTheme === "light" ? "dark" : "light"));
  }

  return (
    <UserContext.Provider value={{ theme, toggleTheme }}>
      <Dashboard />
    </UserContext.Provider>
  );
}

export default App;
```

**User.jsx**

```jsx
import { useContext } from "react";
import UserContext from "./context/UserContext";

function User() {
  const { theme, toggleTheme } = useContext(UserContext);

  return (
    <div
      style={{
        backgroundColor: theme === "light" ? "white" : "#222",
        color: theme === "light" ? "black" : "white",
        padding: "30px",
      }}
    >
      <h1>Current Theme: {theme}</h1>

      <button onClick={toggleTheme}>Change Theme</button>
    </div>
  );
}

export default User;
```

**How it works:**

1. `useState()` stores the current theme.
2. `toggleTheme()` changes the theme.
3. Provider shares the theme and toggle function.
4. `useContext()` accesses both values.
5. Clicking the button changes the theme.

### 8. Props vs Context API

| Props                           | Context API                          |
| ------------------------------- | ------------------------------------ |
| Parent-to-child data passing    | Shared data across nested components |
| Passed manually                 | Accessed through Context             |
| Useful for direct relationships | Useful for widely shared data        |
| Can cause prop drilling         | Avoids unnecessary prop forwarding   |

### 9. When to Use Context API?

Use Context API when multiple components need access to shared data.

Examples:

- Authentication
- Theme management
- Language preferences
- Global application settings

For simple parent-to-child communication, normal props are often sufficient.

### 10. Important Concepts Revision

| Function / Concept | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| createContext()    | Creates Context                                  |
| Provider           | Provides shared data                             |
| value              | Contains Context data                            |
| useContext()       | Reads Context data                               |
| useState()         | Manages changing state                           |
| Prop Drilling      | Forwarding props through intermediate components |

### 11. Common Mistakes

1. Forgetting to wrap components inside the Provider.
2. Importing the wrong Context file.
3. Using incorrect relative import paths.
4. Passing the wrong value to Provider.
5. Forgetting that `useContext()` must be called inside a React component or custom Hook.

**File naming reminder:** Keep folder and file casing consistent. For example, `components` and `Components` must not be mixed in import paths.

### 12. Practice Exercises

1. Create a UserContext.
2. Share a username using Provider.
3. Access the username inside a deeply nested component.
4. Build a Light / Dark Theme Switcher.
5. Share both state and update function through Context.

---
