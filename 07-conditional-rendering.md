# 7. Conditional Rendering

## What is Conditional Rendering?
Conditional rendering means showing different UI content depending on certain conditions.

In React, you often need to display one thing when a condition is true and another thing when it is false.

Example:
```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }

  return <h1>Please log in.</h1>;
}
```

This is one of the most common patterns in React applications.

---

## if/else
The simplest way to render conditionally is using JavaScript `if/else` inside a component.

### Example
```jsx
function Message({ isAdmin }) {
  if (isAdmin) {
    return <h2>Welcome Admin</h2>;
  } else {
    return <h2>Welcome User</h2>;
  }
}
```

### When to use it
- When the logic is long or more complex
- When you need multiple branches
- When conditions are easier to read with full statements

### Example with multiple conditions
```jsx
function Status({ role }) {
  if (role === 'admin') {
    return <p>Admin Panel</p>;
  } else if (role === 'editor') {
    return <p>Editor Panel</p>;
  } else {
    return <p>Viewer Panel</p>;
  }
}
```

---

## Ternary Operator
The ternary operator is a compact way to write simple conditional rendering.

### Syntax
```jsx
condition ? trueValue : falseValue
```

### Example
```jsx
function Greeting({ isLoggedIn }) {
  return <h1>{isLoggedIn ? 'Welcome back!' : 'Please log in.'}</h1>;
}
```

### Why use it
- Short and clean
- Best for simple true/false decisions
- Very common in JSX

### Another example
```jsx
function Badge({ isActive }) {
  return <span>{isActive ? 'Active' : 'Inactive'}</span>;
}
```

---

## Logical &&
The logical `&&` operator is useful when you want to render something only if a condition is true.

### Example
```jsx
function Notification({ message }) {
  return <div>{message && <p>{message}</p>}</div>;
}
```

### Explanation
- If `message` is truthy, the paragraph is rendered.
- If `message` is empty or false, nothing is shown.

### Example with a button
```jsx
function ShowButton({ isVisible }) {
  return <div>{isVisible && <button>Click Me</button>}</div>;
}
```

### Important note
This is best used for simple conditional rendering where you want to show content only when the condition is true.

---

## Switch
A `switch` statement is useful when there are multiple possible values and you want to render different output for each.

### Example
```jsx
function Status({ role }) {
  switch (role) {
    case 'admin':
      return <p>Admin Dashboard</p>;
    case 'editor':
      return <p>Editor Dashboard</p>;
    case 'viewer':
      return <p>Viewer Dashboard</p>;
    default:
      return <p>Unknown Role</p>;
  }
}
```

### When to use it
- When there are several possible cases
- When the logic is more structured than a simple ternary
- When the condition is based on a value like role, status, or category

---

## More Examples for Students

### Example 1: Show a message based on age
```jsx
function AgeCheck({ age }) {
  return <p>{age >= 18 ? 'Adult' : 'Minor'}</p>;
}
```

### Example 2: Show a button only when logged in
```jsx
function Profile({ isLoggedIn }) {
  return <div>{isLoggedIn && <button>Logout</button>}</div>;
}
```

### Example 3: Render based on status
```jsx
function OrderStatus({ status }) {
  switch (status) {
    case 'pending':
      return <p>Your order is pending.</p>;
    case 'shipped':
      return <p>Your order has been shipped.</p>;
    case 'delivered':
      return <p>Your order was delivered.</p>;
    default:
      return <p>Unknown status.</p>;
  }
}
```

---

## Exercises

### 1. Login/Logout
Create a component that shows Login when the user is logged out and Logout when logged in.

```jsx
import { useState } from 'react';

function LoginLogout() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  return (
    <div>
      {isLoggedIn ? <h2>Welcome back!</h2> : <h2>Please log in.</h2>}
      <button onClick={() => setIsLoggedIn(!isLoggedIn)}>
        {isLoggedIn ? 'Logout' : 'Login'}
      </button>
    </div>
  );
}
```

### 2. Theme Switcher
Create a theme switcher that changes the text based on the selected theme.

```jsx
import { useState } from 'react';

function ThemeSwitcher() {
  const [theme, setTheme] = useState('light');

  return (
    <div>
      <button onClick={() => setTheme('light')}>Light</button>
      <button onClick={() => setTheme('dark')}>Dark</button>

      {theme === 'dark' ? <h2>Dark Theme</h2> : <h2>Light Theme</h2>}
    </div>
  );
}
```

### 3. Student Result
Show whether a student passed or failed based on their marks.

```jsx
function StudentResult({ marks }) {
  return <h2>{marks >= 40 ? 'Passed' : 'Failed'}</h2>;
}
```

### 4. Extra Practice: Product Availability
Show “In Stock” or “Out of Stock” based on a boolean value.

```jsx
function ProductAvailability({ inStock }) {
  return <p>{inStock ? 'In Stock' : 'Out of Stock'}</p>;
}
```

---

## Summary
Conditional rendering is a key part of React development. It helps you display different content based on user actions, data values, or application state. The most common approaches are `if/else`, the ternary operator, `&&`, and `switch`.
