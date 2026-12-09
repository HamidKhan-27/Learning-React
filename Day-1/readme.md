# React Learning Notes

## Day 1 – React Introduction & Setup

### 1. What is React?

React is a JavaScript library used to build user interfaces (UI).

- Developed by Meta.
- Component-based architecture.
- Helps create reusable UI components.
- Uses a declarative approach.

### 2. Why React?

- **Reusable Components:** Write once, use multiple times.
- **Declarative UI:** Describe what the UI should look like.
- **Efficient Updates:** React updates the UI when data changes.
- **Large Ecosystem:** Many libraries and tools are available.

### 3. React vs Vanilla JavaScript

In Vanilla JavaScript, we manually update the DOM.

```javascript
let count = 0;

document.querySelector("button").addEventListener("click", () => {
  count++;
  document.querySelector("h1").textContent = count;
});
```

In React, we use state to manage changing data.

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

### 4. Creating a React Project with Vite

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

### 5. Important Project Files

| File           | Purpose                          |
| -------------- | -------------------------------- |
| `main.jsx`     | Renders React into HTML          |
| `App.jsx`      | Main App component               |
| `index.css`    | Global styling                   |
| `App.css`      | App component styling            |
| `package.json` | Project dependencies and scripts |

### 6. What is JSX?

JSX allows us to write HTML-like syntax inside JavaScript.

```jsx
const name = "Hamid";

function App() {
  return <h1>Hello, {name}!</h1>;
}
```

**Important:** Use `{}` to write JavaScript expressions inside JSX.

### 7. Rendering Lists with map()

```jsx
const skills = ["HTML", "CSS", "JavaScript", "React"];

function App() {
  return (
    <ul>
      {skills.map((skill, index) => (
        <li key={index}>{skill}</li>
      ))}
    </ul>
  );
}
```

- `map()` creates a new array.
- React uses `key` to identify list items.

### 8. Day 1 Practical

Created a Personal Introduction App.

- Displayed personal information.
- Displayed skills using `map()`.
- Displayed learning goals using `map()`.
- Added a Contact Me button.

### 9. Revision Points

- React is a JavaScript library.
- Components are reusable UI building blocks.
- JSX combines JavaScript with HTML-like syntax.
- `useState` manages component state.
- `onClick` handles click events.
- `map()` renders lists.
- `key` helps React identify list items.

### Next Lesson

- Components in Depth
- Props
- Component Reusability
