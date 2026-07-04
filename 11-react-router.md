# 11. React Router

## What is React Router?
React Router is a library used to handle navigation in React applications. It allows you to create multiple pages or views in a single-page application without refreshing the browser.

It is commonly used for:
- navigating between pages
- creating routes like Home, About, Contact
- handling dynamic URLs
- building multi-page-style React apps

---

## Installing Router
To use React Router in a React project, install the package:

```bash
npm install react-router-dom
```

### Example
```jsx
import { BrowserRouter } from 'react-router-dom';
```

---

## BrowserRouter
`BrowserRouter` is the router component that enables routing in your app.

It uses the browser history API so navigation works smoothly.

### Example
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

### Explanation
- Wrap your application with `BrowserRouter`.
- This enables routing for the whole app.

---

## Routes
`Routes` is a container that holds all your route definitions.

It renders the first matching route.

### Example
```jsx
import { Routes, Route } from 'react-router-dom';

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </Routes>
  );
}
```

---

## Route
`Route` is used to define a path and the component that should be shown when that path matches.

### Example
```jsx
<Route path="/contact" element={<Contact />} />
```

### Explanation
- `path` is the URL path.
- `element` is the React component to render.

---

## Link
`Link` is used to navigate between pages without reloading the browser.

### Example
```jsx
import { Link } from 'react-router-dom';

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/contact">Contact</Link>
    </nav>
  );
}
```

### Explanation
- `to` specifies the destination path.
- It renders an anchor tag under the hood.

---

## NavLink
`NavLink` works like `Link`, but it can style the active route automatically.

### Example
```jsx
import { NavLink } from 'react-router-dom';

<NavLink to="/" className={({ isActive }) => isActive ? 'active' : ''}>
  Home
</NavLink>
```

### Explanation
- `NavLink` is useful for navigation menus.
- It adds an active class to the current page.

---

## useNavigate
`useNavigate` lets you programmatically navigate to another page.

### Example
```jsx
import { useNavigate } from 'react-router-dom';

function LoginButton() {
  const navigate = useNavigate();

  return <button onClick={() => navigate('/dashboard')}>Go to Dashboard</button>;
}
```

### Explanation
- Useful when navigation happens after an action such as login, form submission, or button click.

---

## useParams
`useParams` is used to access dynamic values from the URL.

### Example
```jsx
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { id } = useParams();

  return <h2>User ID: {id}</h2>;
}
```

### Route definition
```jsx
<Route path="/user/:id" element={<UserProfile />} />
```

### Explanation
- `:id` creates a dynamic parameter.
- `useParams()` reads that value.

---

## Nested Routes
Nested routes are routes inside other routes. They are useful for pages with sections or subpages.

### Example
```jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

### Explanation
- Parent route shows a layout.
- Child routes render inside it.

### Example with `Outlet`
```jsx
import { Outlet } from 'react-router-dom';

function Dashboard() {
  return (
    <div>
      <h2>Dashboard</h2>
      <Outlet />
    </div>
  );
}
```

---

## 404 Page
A 404 page is shown when the URL does not match any defined route.

### Example
```jsx
<Route path="*" element={<NotFound />} />
```

### Explanation
- `*` matches any unknown path.
- This helps users see a friendly error page.

---

## More Examples for Students

### Example 1: Simple navigation
```jsx
import { Link } from 'react-router-dom';

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

### Example 2: Dynamic route
```jsx
<Route path="/product/:id" element={<ProductDetails />} />
```

### Example 3: Protected navigation with `useNavigate`
```jsx
function Login() {
  const navigate = useNavigate();

  return <button onClick={() => navigate('/home')}>Login</button>;
}
```

---

## Exercises

### 1. Multi-page Website
Create a basic website with Home, About, and Contact pages.

```jsx
import { Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/contact">Contact</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </div>
  );
}
```

### 2. Blog
Create a blog app with a home page and article detail page.

```jsx
import { Routes, Route, Link, useParams } from 'react-router-dom';

function Blog() {
  return (
    <div>
      <Link to="/post/1">Post 1</Link>
      <Routes>
        <Route path="/" element={<PostList />} />
        <Route path="/post/:id" element={<PostDetails />} />
      </Routes>
    </div>
  );
}

function PostDetails() {
  const { id } = useParams();
  return <h2>Post ID: {id}</h2>;
}
```

### 3. Student Portal
Create a student portal with Home, Courses, and Profile pages.

```jsx
import { Routes, Route, Link } from 'react-router-dom';

function StudentPortal() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/courses">Courses</Link>
        <Link to="/profile">Profile</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/courses" element={<Courses />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </div>
  );
}
```

---

## Summary
React Router helps create navigation in React applications. It provides tools like `BrowserRouter`, `Routes`, `Route`, `Link`, `NavLink`, `useNavigate`, `useParams`, nested routes, and 404 handling. These features make it easy to build multi-page experiences inside React apps.
