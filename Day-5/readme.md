# React – Day 5

## Effects and Data Fetching

### 1. What is useEffect?

`useEffect` React ka built-in Hook hai.

Iska use component mein side effects perform karne ke liye hota hai.

**Side Effects Examples:**

- API se data fetch karna.
- Document title change karna.
- Timer set karna.
- Event listeners add karna.

Syntax:

```jsx
useEffect(() => {
  // Side effect code
}, []);
```

### 2. Component Lifecycle

React components ke 3 important lifecycle concepts hain:

| Term    | Meaning                                  |
| ------- | ---------------------------------------- |
| Mount   | Component pehli baar screen par aata hai |
| Update  | State ya props change hote hain          |
| Unmount | Component screen se remove hota hai      |

### 3. Dependency Array

Dependency array decide karti hai ke effect kab run hoga.

**Empty Array `[]`**

```jsx
useEffect(() => {
  console.log("Component Mounted");
}, []);
```

Effect mount ke baad run hota hai.

**With Dependency `[count]`**

```jsx
useEffect(() => {
  console.log("Count Changed");
}, [count]);
```

Effect mount par aur `count` change hone par run hota hai.

**Without Dependency Array**

```jsx
useEffect(() => {
  console.log("Every Render");
});
```

Effect har render ke baad run hota hai.

### 4. useEffect with useState

```jsx
import { useState, useEffect } from "react";

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Count:", count);
  }, [count]);

  return (
    <>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </>
  );
}

export default App;
```

Jab count change hota hai, component re-render hota hai aur effect dobara run hota hai.

### 5. Cleanup Function

Cleanup function effect ke setup se banaye gaye resources ko clean karta hai.

Examples:

- Timer stop karna.
- Event listener remove karna.
- Subscription cancel karna.

Syntax:

```jsx
useEffect(() => {
  // Setup

  return () => {
    // Cleanup
  };
}, []);
```

**Timer Example:**

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Hello React!");
  }, 1000);

  return () => {
    clearInterval(timer);
  };
}, []);
```

`clearInterval()` timer stop karta hai.

Cleanup function unmount hone par aur dependencies change hone se pehle execute hota hai.

### 6. Conditional Rendering with useEffect

```jsx
import { useEffect, useState } from "react";

function App() {
  const [show, setShow] = useState(true);

  return (
    <>
      <button onClick={() => setShow(false)}>Stop Timer</button>

      {show && <Timer />}
    </>
  );
}

function Timer() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log("Hello React!");
    }, 1000);

    return () => {
      clearInterval(timer);
      console.log("Timer Stopped!");
    };
  }, []);

  return <h2>Timer Running...</h2>;
}

export default App;
```

`show && <Timer />` ka matlab:

- `show` true ho to Timer render hoga.
- `show` false ho to Timer unmount hoga.
- Unmount hone par cleanup function timer stop karega.

### 7. What is API?

API (Application Programming Interface) ek way hai jiske through applications doosre systems ya servers se communicate karti hain.

Example: React application server se users ka data receive kar sakti hai.

### 8. Fetch API

JavaScript ka built-in `fetch()` method server se data request karne ke liye use hota hai.

```jsx
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.log(error));
```

Important methods:

| Method            | Purpose                                                 |
| ----------------- | ------------------------------------------------------- |
| `fetch()`         | API request send karta hai                              |
| `response.json()` | Response body ko JavaScript data mein convert karta hai |
| `.then()`         | Promise ka successful result handle karta hai           |
| `.catch()`        | Rejected Promise handle karta hai                       |

### 9. Fetch API with useEffect

```jsx
import { useEffect, useState } from "react";

function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => response.json())
      .then((data) => setUsers(data))
      .catch((error) => console.log(error));
  }, []);

  return (
    <>
      <h1>Users List</h1>

      {users.map((user) => (
        <h3 key={user.id}>{user.name}</h3>
      ))}
    </>
  );
}

export default App;
```

**Working Flow:**

1. Component mount hota hai.
2. useEffect run hota hai.
3. API request send hoti hai.
4. Server data return karta hai.
5. `setUsers(data)` state update karta hai.
6. React re-render karta hai.
7. Users screen par show hote hain.

### 10. Loading and Error States

API fetching ke waqt 3 situations hoti hain:

- Loading: Data abhi fetch ho raha hai.
- Success: Data successfully receive ho gaya.
- Error: Request fail ho gayi.

```jsx
const [loading, setLoading] = useState(true);
const [error, setError] = useState("");
```

Loading condition:

```jsx
if (loading) {
  return <h2>Loading...</h2>;
}
```

Error condition:

```jsx
if (error) {
  return <h2>{error}</h2>;
}
```

Users display:

```jsx
return (
  <>
    {users.map((user) => (
      <h3 key={user.id}>{user.name}</h3>
    ))}
  </>
);
```

### 11. Async/Await

`async/await` asynchronous JavaScript code ko readable banata hai.

```jsx
async function getUsers() {
  const response = await fetch(url);
  const data = await response.json();

  console.log(data);
}
```

- `async`: Function ko asynchronous banata hai.
- `await`: Promise settle hone tak async function ki execution pause karta hai.
- `try/catch`: Errors handle karte hain.

**Important:** useEffect callback ko directly async nahi banate, kyunki React effect callback se Promise return nahi karna chahiye.

Correct approach:

```jsx
useEffect(() => {
  async function getUsers() {
    // API request
  }

  getUsers();
}, []);
```

### 12. Try, Catch and Finally

| Block     | Purpose                               |
| --------- | ------------------------------------- |
| `try`     | Code execute karta hai                |
| `catch`   | Error handle karta hai                |
| `finally` | Dono situations mein execute hota hai |

Example:

```jsx
try {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Failed to fetch data");
  }

  const data = await response.json();
  setUsers(data);
} catch (error) {
  setError(error.message);
} finally {
  setLoading(false);
}
```

`response.ok` HTTP response status check karta hai. `fetch()` automatically 404 ya 500 status par reject nahi hota.

### 13. Complete API Fetching Practical

```jsx
import { useEffect, useState } from "react";

function App() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function getUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
        );

        if (!response.ok) {
          throw new Error("Failed to get Data");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    getUsers();
  }, []);

  if (loading) return <h2>Loading...</h2>;
  if (error) return <h2>{error}</h2>;

  return (
    <>
      <h1>Users List</h1>

      {users.map((user) => (
        <h4 key={user.id}>{user.name}</h4>
      ))}
    </>
  );
}

export default App;
```

**API URL:**

`https://jsonplaceholder.typicode.com/users`

Is API se 10 users receive hote hain.

### 14. Important Key Points

- `useEffect` side effects handle karta hai.
- `[]` effect ko mount ke baad run karta hai.
- `[count]` effect ko mount aur count change par run karta hai.
- No dependency array ka matlab har render ke baad effect run hoga.
- Cleanup function resources clean karta hai.
- `fetch()` API request send karta hai.
- `response.json()` response ko JavaScript data mein convert karta hai.
- `async/await` asynchronous code ko readable banata hai.
- `try/catch/finally` errors aur loading manage karne mein help karte hain.
- `.map()` arrays ka data render karta hai.

---
