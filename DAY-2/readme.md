# React Learning Notes

## Day 2 – Components & Props

### 1. What are Components?

Components are reusable pieces of UI in React.

They help divide a large application into smaller, manageable parts.

**Examples:**

- Header
- Navbar
- Profile
- Skills
- Footer

**Benefits:**

- Code reusability
- Easy maintenance
- Better code organization
- Readable code

### 2. Creating Components

A React component is a JavaScript function that returns JSX.

```jsx
function Header() {
  return (
    <header>
      <h1>My React Website</h1>
    </header>
  );
}

export default Header;
```

**Important Rules:**

- Component names must start with a capital letter.
- Components return JSX.
- Use `<ComponentName />` to render a component.

### 3. Separate Component Files

We can keep components in separate files to organize our project.

**Folder Structure:**

```text
src/
│
├── Components/
│   ├── Header.jsx
│   ├── About.jsx
│   ├── Skills.jsx
│   └── Footer.jsx
│
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

**Example: Header.jsx**

```jsx
function Header() {
  return <h1>My React Website</h1>;
}

export default Header;
```

**Importing Components in App.jsx**

```jsx
import Header from "./Components/Header";
import About from "./Components/About";
import Skills from "./Components/Skills";
import Footer from "./Components/Footer";

function App() {
  return (
    <>
      <Header />
      <About />
      <Skills />
      <Footer />
    </>
  );
}

export default App;
```

### 4. What are Props?

Props stands for Properties.

Props are used to pass data from a parent component to a child component.

**Example:**

```jsx
<About name="Hamid" />
```

Here, `name` is a prop passed to the About component.

**Receiving Props:**

```jsx
function About(props) {
  return <h1>About {props.name}</h1>;
}

export default About;
```

**Output:**

```text
About Hamid
```

### 5. Passing Multiple Props

We can pass multiple props to a component.

**App.jsx**

```jsx
<About
  name="Hamid"
  course="Full Stack Development"
  description="I am learning React."
/>
```

**About.jsx**

```jsx
function About(props) {
  return (
    <>
      <h1>{props.name}</h1>
      <h3>{props.course}</h3>
      <p>{props.description}</p>
    </>
  );
}

export default About;
```

### 6. Props Destructuring

Destructuring allows us to access props directly without writing `props` repeatedly.

**Without Destructuring:**

```jsx
function About(props) {
  return <h1>{props.name}</h1>;
}
```

**With Destructuring:**

```jsx
function About({ name, course }) {
  return (
    <>
      <h1>{name}</h1>
      <p>{course}</p>
    </>
  );
}
```

Both approaches are correct.

### 7. Default Props Values

We can provide a default value if a prop is not passed.

```jsx
function Skills({ skills = [] }) {
  return (
    <ul>
      {skills.map((skill) => (
        <li key={skill}>{skill}</li>
      ))}
    </ul>
  );
}

export default Skills;
```

**Important:**

- `skills = []` provides an empty array by default.
- It prevents errors when the `skills` prop is missing.
- `map()` can safely run on the empty array.

### 8. Props with Arrays

We can pass an array as a prop.

**App.jsx**

```jsx
<Skills skills={["HTML", "CSS", "JavaScript", "React"]} />
```

**Skills.jsx**

```jsx
function Skills({ skills = [] }) {
  return (
    <section>
      <h2>My Skills</h2>

      <ul>
        {skills.map((skill) => (
          <li key={skill}>{skill}</li>
        ))}
      </ul>
    </section>
  );
}

export default Skills;
```

**Important Points:**

- Use `{}` to pass JavaScript data in JSX.
- `map()` iterates over array items.
- `key` helps React identify list items.

### 9. Props with Objects

We can also pass an object as a prop.

**App.jsx**

```jsx
<About
  user={{
    name: "Hamid",
    course: "Full Stack Development",
    city: "Karachi",
  }}
/>
```

**About.jsx**

```jsx
function About({ user }) {
  return (
    <>
      <h3>{user.name}</h3>
      <p>{user.course}</p>
      <p>{user.city}</p>
    </>
  );
}

export default About;
```

Here:

- `user` is an object prop.
- `user.name` accesses the name.
- `user.course` accesses the course.
- `user.city` accesses the city.

### 10. Nested Object Destructuring

We can also destructure properties directly from a nested object.

```jsx
function About({ user: { name, course, city } }) {
  return (
    <>
      <h3>{name}</h3>
      <p>{course}</p>
      <p>{city}</p>
    </>
  );
}

export default About;
```

This is an alternative to using `user.name`, `user.course` and `user.city`.

### 11. Important Revision Points

- Components are reusable pieces of UI.
- Component names start with capital letters.
- Components can be stored in separate files.
- `export default` exports a component.
- `import` allows us to use another component.
- Props pass data from parent to child.
- Props can contain strings, arrays and objects.
- Destructuring makes code cleaner.
- Default values can be assigned to props.
- `map()` is used to render array items.
- Each rendered list item needs a unique `key`.

### 12. Day 2 Practical Work

Created a React application using separate components:

- Header
- About
- Skills
- Footer

**Practiced:**

- Creating and importing components.
- Passing multiple props.
- Props destructuring.
- Passing arrays and objects.
- Rendering skills using `map()`.
- Using default prop values.

### 13. Quiz Result

**Score: 5/5 – All Correct!**

Successfully answered questions about:

- Component naming
- Props direction
- Default props
- Array rendering
- Object properties

---
