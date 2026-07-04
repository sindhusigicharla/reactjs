# 3. Components

## What are Components?
Components are the building blocks of a React application. A component is a reusable piece of UI that can be rendered independently and combined with other components to build a complete interface.

React applications are usually built by breaking the UI into small, manageable components.

Example:

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}
```

---

## Functional Components
Functional components are the most common type of component in modern React.

They are simple JavaScript functions that return JSX.

### Example
```jsx
function Greeting() {
  return <h1>Hello, React Developer!</h1>;
}
```

### Features of functional components
- Easy to read and write
- Support hooks for state and side effects
- Preferred in modern React development

---

## Component Naming Rules
Component names in React should follow certain conventions.

### Rules
- Component names should start with an uppercase letter.
- They should be descriptive.
- They are usually written in PascalCase.

### Good examples
```jsx
function Navbar() {}
function ProductCard() {}
function EmployeeCard() {}
```

### Wrong example
```jsx
function navbar() {}
```

Using uppercase names helps React distinguish components from regular HTML elements.

---

## Export & Import
Components can be reused across files by exporting and importing them.

### Exporting a component
```jsx
export function Greeting() {
  return <h1>Hello</h1>;
}
```

### Importing a component
```jsx
import { Greeting } from './Greeting';
```

### Default export example
```jsx
function Greeting() {
  return <h1>Hello</h1>;
}

export default Greeting;
```

```jsx
import Greeting from './Greeting';
```

Exporting and importing helps keep code organized and reusable.

---

## Reusable Components
Reusable components are one of the biggest advantages of React.

A component can be used multiple times in different places.

### Example
```jsx
function Button({ label }) {
  return <button>{label}</button>;
}
```

Usage:
```jsx
<Button label="Login" />
<Button label="Sign Up" />
```

This makes the UI more consistent and reduces duplicate code.

---

## Component Composition
Component composition means building complex UI by combining smaller components.

Instead of creating one large component, we split the UI into smaller parts and combine them.

### Example
```jsx
function Header() {
  return <h1>My Store</h1>;
}

function Content() {
  return <p>Welcome to our online shop.</p>;
}

function App() {
  return (
    <div>
      <Header />
      <Content />
    </div>
  );
}
```

This approach makes code easier to maintain.

---

## Exercises

### 1. Navbar
Create a simple navbar component with links.

```jsx
function Navbar() {
  return (
    <nav>
      <h2>MyWebsite</h2>
      <ul>
        <li>Home</li>
        <li>About</li>
        <li>Contact</li>
      </ul>
    </nav>
  );
}
```

### 2. Footer
Create a footer component with some text.

```jsx
function Footer() {
  return (
    <footer>
      <p>© 2026 MyWebsite. All rights reserved.</p>
    </footer>
  );
}
```

### 3. Product Card
Create a reusable product card component.

```jsx
function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: ₹{price}</p>
    </div>
  );
}
```

### 4. Employee Card
Create an employee card component.

```jsx
function EmployeeCard({ name, role, email }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>{role}</p>
      <p>{email}</p>
    </div>
  );
}
```

---

## Summary
Components are the foundation of React applications. By using functional components, following naming conventions, exporting and importing them properly, and composing smaller components together, you can build clean and maintainable user interfaces.
