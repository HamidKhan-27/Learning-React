# React – Day 4

## React in Depth: Composition, Reusability & Virtual DOM

### 1. Component Composition

Component Composition ka matlab hai multiple small components ko combine karke ek complete UI banana.

Example:

```jsx
function Header() {
  return <h1>My Website</h1>;
}

function About() {
  return <p>Welcome to my website!</p>;
}

function Footer() {
  return <p>Copyright 2026</p>;
}

function App() {
  return (
    <>
      <Header />
      <About />
      <Footer />
    </>
  );
}

export default App;
```

**Benefits:**

- Code organized rehta hai.
- Components reusable hote hain.
- Code maintain karna easy hota hai.

### 2. Component Reusability

Reusability ka matlab hai ek component ko multiple places par use karna.

Example:

```jsx
function UserCard({ name, role, city }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>{role}</p>
      <p>{city}</p>
    </div>
  );
}

function App() {
  return (
    <>
      <UserCard name="Hamid" role="Frontend Developer" city="Karachi" />

      <UserCard name="Ali" role="Backend Developer" city="Lahore" />

      <UserCard name="Ahmed" role="UI Designer" city="Islamabad" />
    </>
  );
}

export default App;
```

**Benefits:**

- Code duplication kam hoti hai.
- Development fast hoti hai.
- Code reusable aur maintainable hota hai.

### 3. Children Props

`children` React ka special prop hai.

Ye component ke opening aur closing tags ke darmiyan likha hua content receive karta hai.

Example:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function App() {
  return (
    <Card>
      <h2>Welcome</h2>
      <p>Learning React is fun!</p>
    </Card>
  );
}
```

**Output:** Card ke andar Welcome heading aur paragraph show honge.

### 4. DOM (Document Object Model)

DOM HTML document ka tree-like structure hota hai.

Browser HTML ko DOM mein convert karta hai.

Example:

```html
<div>
  <h1>Hello</h1>
  <p>Welcome</p>
</div>
```

DOM mein `div` parent aur `h1`, `p` uske child elements hain.

### 5. Virtual DOM

Virtual DOM real DOM ki lightweight JavaScript representation hoti hai.

React UI ki representation maintain karta hai aur changes ko efficiently manage karta hai.

**Benefits:**

- Unnecessary DOM updates avoid karne mein help karta hai.
- UI updates efficient banata hai.

### 6. Rendering

Rendering ka matlab component function execute hona aur React elements ka description generate hona hai.

Example:

```jsx
function App() {
  return <h1>Hello React!</h1>;
}
```

Jab component render hota hai, React UI ka description generate karta hai.

### 7. Reconciliation

Reconciliation React ka process hai jisme previous aur new UI representation compare ki jati hain.

React identify karta hai ke UI mein kya change hua hai.

Example:

```jsx
const [count, setCount] = useState(0);
```

Agar count `0` se `1` hota hai, React new UI ko previous UI se compare karta hai.

### 8. Commit Phase

Commit phase mein React required changes real DOM par apply karta hai.

Example:

- Previous UI: Count = 0
- New UI: Count = 1
- React required DOM update apply karta hai.

### 9. React Update Flow

1. State ya Props change hote hain.
2. Component re-render hota hai.
3. React new UI representation generate karta hai.
4. Reconciliation previous aur new UI compare karti hai.
5. Commit phase required DOM changes apply karti hai.

### 10. Important Differences

| Concept        | Meaning                                   |
| -------------- | ----------------------------------------- |
| DOM            | Browser ka HTML tree                      |
| Virtual DOM    | UI ki lightweight representation          |
| Rendering      | Component execute hona                    |
| Reconciliation | Previous aur new UI compare karna         |
| Commit         | Required changes real DOM par apply karna |

### 11. Day 4 Key Points

- Composition means combining components.
- Reusability means using components multiple times.
- Props parent se child component mein data pass karte hain.
- `children` prop component ke andar ka content receive karta hai.
- Virtual DOM UI representation hai.
- Reconciliation UI changes identify karti hai.
- Commit phase DOM updates apply karti hai.

---
