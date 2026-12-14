# React – Day 3

## State, useState, Events & Conditional Rendering

### 1. What is State?

State is data that belongs to a React component and can change over time.

Examples:

- Counter value
- User name
- Login status
- Form input values
- Shopping cart items

When state changes, React re-renders the component and updates the UI.

### 2. What is useState?

`useState` is a built-in React Hook used to create and manage state in functional components.

**Syntax:**

```jsx
const [state, setState] = useState(initialValue);
```

- `state`: Current state value.
- `setState`: Function used to update state.
- `initialValue`: Starting value.

### 3. Simple useState Example

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>Increase</button>
    </>
  );
}

export default App;
```

### 4. Updating State

Use the setter function to update state.

```jsx
setCount(count + 1);
setCount(count - 1);
setCount(0);
```

When the next state depends on the previous state, use the functional update form:

```jsx
setCount((previousCount) => previousCount + 1);
```

**Important:** Never directly modify state.

```jsx
// Wrong
count = count + 1;

// Correct
setCount(count + 1);
```

### 5. Event Handling in React

Events allow React components to respond to user actions.

Common React events:

| Event    | Purpose            |
| -------- | ------------------ |
| onClick  | Button click       |
| onChange | Input value change |
| onSubmit | Form submission    |

**onClick Example:**

```jsx
<button onClick={() => alert("Hello!")}>Click Me</button>
```

**onChange Example:**

```jsx
<input type="text" onChange={(event) => console.log(event.target.value)} />
```

**onSubmit Example:**

```jsx
function handleSubmit(event) {
  event.preventDefault();
  alert("Form Submitted!");
}

<form onSubmit={handleSubmit}>
  <button type="submit">Submit</button>
</form>;
```

### 6. Event Object

React event handlers receive an event object.

```jsx
function handleChange(event) {
  console.log(event.target.value);
}
```

- `event`: Contains event information.
- `event.target`: Element that triggered the event.
- `event.target.value`: Current input value.

### 7. event.preventDefault()

`preventDefault()` stops the browser's default behavior.

Example:

```jsx
function handleSubmit(event) {
  event.preventDefault();
  console.log("Form submitted");
}
```

It is commonly used to prevent a form submission from reloading the page.

### 8. Controlled Components

A controlled input is an input whose value is controlled by React state.

```jsx
import { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <>
      <input
        type="text"
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Enter your name"
      />

      <h2>Hello, {name || "Guest"}!</h2>
    </>
  );
}

export default App;
```

**Important:**

- `value={name}` connects input with state.
- `onChange` updates state.
- React controls the input value.

### 9. Form Handling with Multiple States

```jsx
import { useState } from "react";

function App() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    alert(`Name: ${name}\nEmail: ${email}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Enter your name"
      />

      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Enter your email"
      />

      <button type="submit">Submit</button>
    </form>
  );
}

export default App;
```

### 10. Conditional Rendering

Conditional Rendering means displaying different UI based on a condition.

React commonly uses:

1. Ternary Operator
2. Logical AND Operator

### 11. Ternary Operator (? :)

Used when we want to display different elements for true and false conditions.

**Syntax:**

```jsx
condition ? expressionIfTrue : expressionIfFalse;
```

**Example:**

```jsx
function App() {
  const isLogin = true;

  return <h3>{isLogin ? "Welcome Back!" : "Please Login First!"}</h3>;
}

export default App;
```

- If true: Welcome Back!
- If false: Please Login First!

### 12. Logical AND (&&)

Used when we want to display an element only if a condition is true.

**Example:**

```jsx
function App() {
  const isAdmin = true;

  return <>{isAdmin && <h3>Admin Dashboard</h3>}</>;
}

export default App;
```

- If true: Admin Dashboard appears.
- If false: Nothing appears.

### 13. Ternary vs Logical AND

| Operator | Use                                     |
| -------- | --------------------------------------- |
| `? :`    | Display different UI for true and false |
| `&&`     | Display UI only when condition is true  |

### 14. Important React Rules

1. Import hooks before using them.
2. Call hooks at the top level of components.
3. Never call hooks inside loops or conditions.
4. Never directly modify state.
5. Use setter functions to update state.
6. State updates trigger re-rendering.
7. Use functions for React event handlers.
8. Use `event.preventDefault()` when you need to stop default form submission.
9. Use `value` and `onChange` together for controlled inputs.

### 15. Practical Exercises Completed

**Exercise 1: Counter App**

- Initial count: 0
- Increase button
- Decrease button
- Reset button

**Exercise 2: Live Name Display**

- Create name state.
- Use input with `onChange`.
- Display the name live.
- Show Guest when input is empty.

**Exercise 3: Login Form**

- Name and email states.
- Two input fields.
- Handle form submission.
- Use `preventDefault()`.

**Exercise 4: Login Status**

- Create `isLogin` variable.
- Use ternary operator.
- Display Welcome Back or Please Login First.

**Exercise 5: Admin Dashboard**

- Create `isAdmin` variable.
- Use logical AND.
- Display Admin Dashboard only when true.


### Day 3 Summary

Today we learned how to manage changing data using `useState`, handle user events, build controlled forms, and display UI conditionally.
