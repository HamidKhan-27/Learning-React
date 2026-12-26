# React – Day 6

## Advanced Hooks: Complete Revision

## Topics Covered

1. Custom Hooks
2. useRef
3. useReducer
4. Rules of Hooks
5. useMemo
6. useCallback
7. React.memo()

---

## 1. Custom Hooks

### What is a Custom Hook?

A Custom Hook is a reusable function that allows us to share stateful logic between React components.

### Rules

- Custom Hook name must start with `use`.
- It can use other React Hooks.
- It can be called inside React components or other Custom Hooks.
- It is not a React component.

### Example: useCounter

```jsx
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  const increase = () => {
    setCount((prev) => prev + 1);
  };

  const decrease = () => {
    setCount((prev) => prev - 1);
  };

  return { count, increase, decrease };
}

export default useCounter;
```

### Using Custom Hook

```jsx
import useCounter from "./Hooks/useCounter";

function App() {
  const { count, increase, decrease } = useCounter();

  return (
    <>
      <h1>Count: {count}</h1>
      <button onClick={increase}>Increase</button>
      <button onClick={decrease}>Decrease</button>
    </>
  );
}

export default App;
```

**Remember:** Custom Hooks help us reuse logic, not UI.

---

## 2. useRef

### What is useRef?

`useRef` is a React Hook used for:

1. Accessing DOM elements.
2. Storing values between renders without triggering a re-render.

### Syntax

```jsx
const inputRef = useRef(null);
```

### Accessing DOM Elements

```jsx
import { useRef } from "react";

function FocusInput() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleFocus}>Focus Input</button>
    </>
  );
}

export default FocusInput;
```

### Important Points

- `useRef(null)` creates a ref object.
- `ref={inputRef}` connects the ref to an element.
- `inputRef.current` accesses the DOM element.
- `focus()` focuses the input.
- Before the element is mounted, `current` is initially `null`.

### Storing Values Without Re-render

```jsx
import { useRef } from "react";

function App() {
  const countRef = useRef(0);

  function handleClick() {
    countRef.current++;
    console.log(countRef.current);
  }

  return <button onClick={handleClick}>Click Me</button>;
}

export default App;
```

Changing `countRef.current` does not trigger a re-render.

**Remember:** Use `useState` for values that should update the UI. Use `useRef` for mutable values that do not need to trigger rendering.

---

## 3. useReducer

### What is useReducer?

`useReducer` is a React Hook used to manage state, especially when state updates involve multiple actions or more complex logic.

### Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

### Important Terms

| Term         | Meaning                              |
| ------------ | ------------------------------------ |
| state        | Current state                        |
| dispatch     | Sends an action                      |
| reducer      | Function that updates state          |
| initialState | Starting state                       |
| action       | Describes which operation to perform |

### Reducer Function

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "INCREASE":
      return state + 1;

    case "DECREASE":
      return state - 1;

    case "RESET":
      return 0;

    default:
      return state;
  }
}
```

### Complete Counter Example

```jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "ADD":
      return state + 1;

    case "SUB":
      return state - 1;

    case "RESET":
      return 0;

    default:
      return state;
  }
}

function App() {
  const [count, dispatch] = useReducer(reducer, 0);

  return (
    <>
      <h1>Count: {count}</h1>

      <button onClick={() => dispatch({ type: "ADD" })}>Increase</button>

      <button onClick={() => dispatch({ type: "SUB" })}>Decrease</button>

      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
    </>
  );
}

export default App;
```

### How It Works

1. User clicks a button.
2. `dispatch()` sends an action.
3. Reducer receives current state and action.
4. Reducer returns updated state.
5. React updates the UI.

### useState vs useReducer

| useState                   | useReducer                 |
| -------------------------- | -------------------------- |
| Simple state management    | More complex state logic   |
| Uses setter function       | Uses dispatch              |
| Direct state updates       | Actions handled by reducer |
| Simple counters and inputs | Multiple related actions   |

---

## 4. Rules of Hooks

React Hooks must follow these important rules.

### Rule 1: Only Call Hooks at the Top Level

Correct:

```jsx
function App() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

Incorrect:

```jsx
function App() {
  if (true) {
    const [count, setCount] = useState(0);
  }

  return <h1>Hello</h1>;
}
```

### Rule 2: Do Not Call Hooks Inside

- Conditions (`if`, `else`)
- Loops (`for`, `while`)
- Event handlers
- Nested functions

### Rule 3: Only Call Hooks From

- React Function Components
- Custom Hooks

**Why?**

React relies on Hooks being called in the same order on every render.

---

## 5. useMemo

### What is useMemo?

`useMemo` is a React Hook that caches the result of a calculation.

It helps avoid unnecessary recalculations when dependencies have not changed.

### Syntax

```jsx
const cachedValue = useMemo(() => {
  return calculation;
}, [dependencies]);
```

### Example: Price Calculator

```jsx
import { useState, useMemo } from "react";

function App() {
  const [price, setPrice] = useState(100);
  const [quantity, setQuantity] = useState(1);

  const calculate = useMemo(() => {
    return price * quantity;
  }, [price, quantity]);

  return (
    <>
      <h2>Price: {price}</h2>
      <h2>Quantity: {quantity}</h2>
      <h2>Total Price: {calculate}</h2>

      <button onClick={() => setPrice(price + 100)}>Increase Price</button>

      <button onClick={() => setQuantity(quantity + 1)}>
        Increase Quantity
      </button>
    </>
  );
}

export default App;
```

### Important Points

- `useMemo` returns a cached value.
- Calculation runs initially and when dependencies change.
- `[price, quantity]` means either value changing can recalculate the total.
- Use it when a calculation is expensive or caching provides a performance benefit.
- Do not use it for every simple calculation unnecessarily.

---

## 6. useCallback

### What is useCallback?

`useCallback` is a React Hook that caches a function reference between renders.

It is useful when passing functions to memoized child components.

### Syntax

```jsx
const cachedFunction = useCallback(() => {
  // Function logic
}, [dependencies]);
```

### Example

```jsx
import { useState, useCallback } from "react";

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button Clicked");
  }, []);

  return (
    <>
      <h1>Count: {count}</h1>

      <button onClick={() => setCount(count + 1)}>Increase</button>

      <button onClick={handleClick}>Click Me</button>
    </>
  );
}

export default App;
```

### Important Points

- `useCallback` caches a function reference.
- Dependencies determine when a new function is created.
- Empty dependency array `[]` keeps the cached function reference stable.
- It is useful when function identity matters, especially with memoized child components.

---

## 7. React.memo()

### What is React.memo?

`React.memo()` is a higher-order component that memoizes a component.

It can skip unnecessary re-renders when its props remain the same.

### Example: Child.jsx

```jsx
import React from "react";

function Child({ handleClick }) {
  console.log("Child Rendered");

  return <button onClick={handleClick}>Click Child</button>;
}

export default React.memo(Child);
```

### Example: App.jsx

```jsx
import { useState, useCallback } from "react";
import Child from "./Components/Child";

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child Button Clicked");
  }, []);

  return (
    <>
      <h1>Count: {count}</h1>

      <button onClick={() => setCount(count + 1)}>Increase</button>

      <Child handleClick={handleClick} />
    </>
  );
}

export default App;
```

### How They Work Together

1. Increase button updates the parent's count.
2. Parent component re-renders.
3. `useCallback` preserves the function reference.
4. `React.memo()` compares the child's props.
5. Since the function prop is unchanged, the child can skip re-rendering.

**Important:** `React.memo()` and `useCallback()` are different things. Do not confuse `React.memo(Child)` with `useMemo()`.

---

## 8. Important Differences

### useMemo vs useCallback

| useMemo                           | useCallback                      |
| --------------------------------- | -------------------------------- |
| Caches calculation result         | Caches function reference        |
| Returns a value                   | Returns a function               |
| Useful for expensive calculations | Useful for stable function props |

### useState vs useRef

| useState                  | useRef                                  |
| ------------------------- | --------------------------------------- |
| State management          | Mutable value storage                   |
| Changes trigger re-render | Changes do not trigger re-render        |
| Used for UI updates       | Used for DOM access and internal values |

### React.memo vs useMemo

| React.memo              | useMemo                       |
| ----------------------- | ----------------------------- |
| Memoizes a component    | Memoizes a calculation result |
| Used around a component | Used inside a component       |

---

## 9. Day 6 Practical Exercises Completed

- [x] Custom Hook: `useToggle`
- [x] useRef: Focus Input
- [x] useRef: Store values without re-render
- [x] useReducer: Counter with Add, Subtract and Reset
- [x] useMemo: Price and Quantity Calculator
- [x] useCallback: Stable function reference
- [x] React.memo: Prevent unnecessary child re-renders

---

## 10. Final Revision Checklist

- [x] Understand Custom Hooks and their rules.
- [x] Understand DOM access with useRef.
- [x] Understand mutable values with useRef.
- [x] Understand reducer and dispatch.
- [x] Understand Rules of Hooks.
- [x] Understand useMemo and dependencies.
- [x] Understand useCallback.
- [x] Understand React.memo().
- [x] Complete practical exercises.
- [x] Complete final quiz.

---

## Day 6 Summary

Today we learned advanced React Hooks and component memoization.

**Remember these key points:**

- Custom Hooks = Reusable logic.
- useRef = DOM access and persistent values.
- useReducer = State management through actions.
- useMemo = Cache calculation results.
- useCallback = Cache function references.
- React.memo = Memoize components.

**Next Day:** React Router DOM – Routing and Navigation.
