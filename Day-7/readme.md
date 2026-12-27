# React – Day 7

## React Router DOM

### 1. What is React Router DOM?

React Router DOM is a library used to navigate between different pages in a React application without reloading the entire page.

Install:

```bash
npm install react-router-dom
```

### 2. BrowserRouter

`BrowserRouter` wraps the application and enables routing.

**main.jsx**

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);
```

### 3. Routes and Route

- `Routes` groups all route definitions.
- `Route` defines a URL path and its component.

**App.jsx**

```jsx
import { Routes, Route } from "react-router-dom";
import Home from "./Components/RouteHome";
import About from "./Components/RouteAbout";
import Contact from "./Components/RouteContact";

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
      <Route path="/contact" element={<Contact />} />
    </Routes>
  );
}

export default App;
```

### 4. Link

`Link` navigates between pages without refreshing the browser.

```jsx
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/contact">Contact</Link>
    </nav>
  );
}

export default Navbar;
```

**Remember:** Link uses the `to` prop, not `path`.

### 5. NavLink

`NavLink` works like Link but also identifies the currently active route.

```jsx
import { NavLink } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <NavLink to="/">Home</NavLink>
      <NavLink to="/about">About</NavLink>
    </nav>
  );
}

export default Navbar;
```

CSS:

```css
nav a.active {
  color: blue;
  font-weight: bold;
}
```

### 6. Dynamic Routing

Dynamic routes allow us to create routes with changing values.

Example:

```jsx
<Route path="/users/:id" element={<UserDetails />} />
```

Here, `:id` is a dynamic parameter.

### 7. useParams()

`useParams()` reads dynamic parameters from the URL.

**UserDetails.jsx**

```jsx
import { useParams } from "react-router-dom";

function UserDetails() {
  const { id } = useParams();

  return (
    <>
      <h1>User Details</h1>
      <h2>User ID: {id}</h2>
    </>
  );
}

export default UserDetails;
```

Example URLs:

- `/users/10` → User ID: 10
- `/users/25` → User ID: 25

**Remember:** `useParams()` returns URL parameters as strings.

### 8. useNavigate()

`useNavigate()` allows programmatic navigation.

```jsx
import { useNavigate } from "react-router-dom";

function Home() {
  const navigate = useNavigate();

  function goToAbout() {
    navigate("/about");
  }

  return (
    <>
      <h1>Home Page</h1>
      <button onClick={goToAbout}>Go To About</button>
    </>
  );
}

export default Home;
```

Other examples:

```jsx
navigate("/dashboard"); // Go to dashboard
navigate(-1); // Previous page
navigate(1); // Next page
```

**Link vs useNavigate:**

- `Link` is used directly in JSX.
- `useNavigate` is used when navigation should happen programmatically, such as after login.

### 9. Nested Routes

Nested routes allow us to create child pages inside a parent route.

**App.jsx**

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    <Route path="profile" element={<Profile />} />
    <Route path="settings" element={<Setting />} />
  </Route>
</Routes>
```

URLs:

- `/dashboard`
- `/dashboard/profile`
- `/dashboard/settings`

### 10. Outlet

`Outlet` is a placeholder where the matched child route component renders.

**Dashboard.jsx**

```jsx
import { Outlet } from "react-router-dom";

function Dashboard() {
  return (
    <>
      <h1>Dashboard</h1>
      <p>Welcome to Dashboard</p>

      <Outlet />
    </>
  );
}

export default Dashboard;
```

**Important:** Without `Outlet`, the parent component renders, but its child route content will not appear inside it.

### 11. Index Route

An index route is the default child page of a parent route.

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    <Route index element={<DashboardHome />} />
    <Route path="profile" element={<Profile />} />
    <Route path="settings" element={<Setting />} />
  </Route>
</Routes>
```

When the user visits `/dashboard`, `DashboardHome` renders inside the Dashboard's `Outlet`.

### 12. 404 Not Found Route

A wildcard route (`*`) handles URLs that do not match any defined route.

```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

**NotFound.jsx**

```jsx
function NotFound() {
  return <h1>404 - Page Not Found!</h1>;
}

export default NotFound;
```

### Quick Revision

| Concept       | Purpose                      |
| ------------- | ---------------------------- |
| BrowserRouter | Enables routing              |
| Routes        | Groups routes                |
| Route         | Defines a URL and component  |
| Link          | Navigates between pages      |
| NavLink       | Navigation with active state |
| useParams     | Reads URL parameters         |
| useNavigate   | Programmatic navigation      |
| Nested Routes | Creates child routes         |
| Outlet        | Displays child route content |
| Index Route   | Default child route          |
| `*`           | Handles unknown URLs         |

### Practice Exercises

1. Create Home, About and Contact pages.
2. Create a Navbar using NavLink.
3. Add a dynamic `/users/:id` route.
4. Display the user ID using useParams.
5. Add a button that navigates to About using useNavigate.
6. Create a Dashboard with Profile and Settings child routes.
7. Use Outlet to display child components.
8. Add an index route for DashboardHome.
9. Create a 404 Not Found page.
