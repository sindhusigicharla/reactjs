# 2. JSX and Rendering

## What is JSX?
JSX stands for JavaScript XML. It is a syntax extension for JavaScript that allows you to write HTML-like code inside JavaScript.

React uses JSX to describe what the UI should look like. It makes it easier to write and understand component structure.

Example:

```jsx
const element = <h1>Hello, React!</h1>;
```

Although it looks like HTML, JSX is actually transformed into JavaScript by tools like Babel before being executed in the browser.

---

## JSX Syntax
JSX syntax is very similar to HTML, but there are some important differences.

### Basic example
```jsx
function Greeting() {
  return <h1>Welcome to React</h1>;
}
```

### JSX uses camelCase for attributes
```jsx
<div className="container"></div>
<input type="text" placeholder="Enter name" />
```

### Self-closing tags
```jsx
<img src="logo.png" alt="Logo" />
```

---

## Embedding Expressions
You can embed JavaScript expressions inside JSX using curly braces {}.

### Example
```jsx
const name = "Alice";
const element = <h1>Hello, {name}</h1>;
```

### More examples
```jsx
const age = 20;
const message = <p>You are {age} years old.</p>;
```

You can also use expressions like arithmetic, function calls, or ternary operators:

```jsx
const number = 5;
const result = <p>2 + 3 = {2 + 3}</p>;
```

---

## JSX Rules
JSX follows a few rules that you should remember.

### 1. Return a single parent element
A component must return one parent element.

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>This is a paragraph.</p>
    </div>
  );
}
```

### 2. Use camelCase for attributes
```jsx
<div className="box"></div>
```

### 3. Close all tags properly
```jsx
<input />
<img />
```

### 4. Use {} for JavaScript expressions
```jsx
<p>{userName}</p>
```

### 5. Avoid using reserved words like class
In JSX, use className instead of class.

```jsx
<div className="card"></div>
```

---

## Fragments
Fragments allow you to group multiple elements without adding extra nodes to the DOM.

### Without Fragment
```jsx
function App() {
  return (
    <div>
      <h1>Title</h1>
      <p>Description</p>
    </div>
  );
}
```

### With Fragment
```jsx
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Description</p>
    </>
  );
}
```

You can also use `React.Fragment`:

```jsx
import React from 'react';

function App() {
  return (
    <React.Fragment>
      <h1>Title</h1>
      <p>Description</p>
    </React.Fragment>
  );
}
```

Fragments are useful when you do not want an extra wrapper element.

---

## Rendering Elements
In React, elements are the smallest building blocks of the UI.

### Example
```jsx
const element = <h1>Hello World</h1>;
```

To render an element into the DOM, React uses `ReactDOM.render()` in older versions, but in modern React with Vite or Create React App, the root is usually created like this:

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```

### Important idea
React updates the UI efficiently by re-rendering only the parts that change.

---

## Conditional Rendering inside JSX
You can conditionally display content inside JSX using JavaScript expressions.

### Using ternary operator
```jsx
function Greeting({ isLoggedIn }) {
  return <h1>{isLoggedIn ? 'Welcome back!' : 'Please log in.'}</h1>;
}
```

### Using logical AND
```jsx
function Notification({ message }) {
  return <div>{message && <p>{message}</p>}</div>;
}
```

### Using if statements outside JSX
```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please log in.</h1>;
}
```

Conditional rendering is very common when showing different UI based on user state or data.

---

## Exercises

### 1. Display student details
Create a component that displays the name, age, and grade of a student.

```jsx
function StudentDetails() {
  const student = {
    name: 'Riya',
    age: 20,
    grade: 'A'
  };

  return (
    <div>
      <h2>Student Details</h2>
      <p>Name: {student.name}</p>
      <p>Age: {student.age}</p>
      <p>Grade: {student.grade}</p>
    </div>
  );
}
```

### 2. Display products
Create a component that shows a list of products.

```jsx
function ProductList() {
  const products = [
    { id: 1, name: 'Laptop', price: 50000 },
    { id: 2, name: 'Phone', price: 25000 },
    { id: 3, name: 'Headphones', price: 3000 }
  ];

  return (
    <div>
      <h2>Products</h2>
      <ul>
        {products.map(product => (
          <li key={product.id}>
            {product.name} - ₹{product.price}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 3. Create profile card
Create a simple card showing a profile image, name, and bio.

```jsx
function ProfileCard() {
  return (
    <div className="card">
      <h2>John Doe</h2>
      <p>Frontend Developer</p>
      <p>I love building beautiful web interfaces.</p>
    </div>
  );
}
```

---

## Summary
JSX is a powerful feature of React that makes UI development easier. It allows developers to write HTML-like syntax inside JavaScript while keeping the code expressive and readable. Understanding JSX is important for building React components effectively.
