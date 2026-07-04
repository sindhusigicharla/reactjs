# 10. Styling

## What is Styling in React?
Styling is how we make React applications look attractive and user-friendly. React allows many different ways to style components, depending on the project and preference.

Common styling methods in React include:
- CSS
- CSS Modules
- Inline CSS
- Bootstrap
- Tailwind CSS

---

## CSS
Traditional CSS is the most basic way to style React components.

### Example
```css
/* styles.css */
.card {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

```jsx
import './styles.css';

function Card() {
  return <div className="card">Hello</div>;
}
```

### Explanation
- CSS files can be imported into React components.
- Class names are applied using `className`.
- This is simple and widely used.

### Advantages
- Easy to understand
- Works well for small and medium projects
- Good for beginners

---

## CSS Modules
CSS Modules let you write CSS that is scoped to a specific component.

### Example
```css
/* Card.module.css */
.card {
  background-color: lightblue;
  padding: 20px;
}
```

```jsx
import styles from './Card.module.css';

function Card() {
  return <div className={styles.card}>Hello</div>;
}
```

### Explanation
- CSS Modules prevent class name conflicts.
- Styles are scoped to the component.
- This is useful in larger applications.

### Advantages
- No global CSS conflicts
- Better organization
- Great for team projects

---

## Inline CSS
Inline CSS is applied directly inside JSX using the `style` attribute.

### Example
```jsx
function Box() {
  return (
    <div style={{ backgroundColor: 'lightgreen', padding: '20px' }}>
      Inline Styling
    </div>
  );
}
```

### Explanation
- Styles are written as JavaScript objects.
- Property names are written in camelCase.
- This is useful for small changes and dynamic styling.

### Example with variables
```jsx
function Button() {
  const buttonStyle = {
    backgroundColor: 'blue',
    color: 'white',
    padding: '10px 15px',
    border: 'none',
    borderRadius: '5px'
  };

  return <button style={buttonStyle}>Click Me</button>;
}
```

### Advantages
- Quick and easy
- Useful for dynamic styles
- Great for small UI changes

---

## Bootstrap
Bootstrap is a popular CSS framework that provides ready-made components and layout classes.

### Example
```jsx
import 'bootstrap/dist/css/bootstrap.min.css';

function Navbar() {
  return (
    <nav className="navbar navbar-expand-lg navbar-light bg-light">
      <div className="container">
        <a className="navbar-brand" href="#">MyApp</a>
      </div>
    </nav>
  );
}
```

### Explanation
- Bootstrap provides classes like `container`, `row`, `col`, `btn`, `card`, and `navbar`.
- It helps you build responsive pages quickly.
- It is very common in web development.

### Advantages
- Fast development
- Responsive design built-in
- Wide range of UI components

---

## Tailwind CSS
Tailwind CSS is a utility-first CSS framework. Instead of writing custom CSS classes, you use small utility classes directly in JSX.

### Example
```jsx
function Card() {
  return (
    <div className="bg-white p-6 rounded-lg shadow-md">
      <h2 className="text-xl font-bold">Hello</h2>
      <p className="text-gray-600">Welcome to Tailwind</p>
    </div>
  );
}
```

### Explanation
- Tailwind uses utility classes like `bg-white`, `p-6`, `rounded-lg`, and `shadow-md`.
- It is very popular for modern React apps.
- It allows rapid UI development without writing custom CSS.

### Advantages
- Very fast styling
- Highly customizable
- Great for modern UI projects

---

## More Examples for Students

### Example 1: Card with CSS
```jsx
function ProductCard() {
  return <div className="card">Product Card</div>;
}
```

### Example 2: Card with inline style
```jsx
function ProductCard() {
  return (
    <div style={{ padding: '20px', backgroundColor: 'lightyellow', borderRadius: '8px' }}>
      Product Card
    </div>
  );
}
```

### Example 3: Card with Tailwind
```jsx
function ProductCard() {
  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h3 className="text-lg font-semibold">Product</h3>
      <p className="text-gray-500">Great product</p>
    </div>
  );
}
```

---

## Exercises

### 1. Responsive Cards
Create a responsive card layout using CSS or Tailwind.

```jsx
function ResponsiveCards() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div className="bg-white p-4 rounded shadow">Card 1</div>
      <div className="bg-white p-4 rounded shadow">Card 2</div>
      <div className="bg-white p-4 rounded shadow">Card 3</div>
    </div>
  );
}
```

### 2. Pricing Section
Create a pricing section with three cards: Basic, Pro, and Enterprise.

```jsx
function PricingSection() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div className="border p-6 rounded-lg">
        <h3>Basic</h3>
        <p>$10/month</p>
      </div>
      <div className="border p-6 rounded-lg">
        <h3>Pro</h3>
        <p>$25/month</p>
      </div>
      <div className="border p-6 rounded-lg">
        <h3>Enterprise</h3>
        <p>$50/month</p>
      </div>
    </div>
  );
}
```

### 3. Dashboard UI
Create a simple dashboard layout with a sidebar and content area.

```jsx
function DashboardUI() {
  return (
    <div className="flex min-h-screen">
      <aside className="w-64 bg-gray-800 text-white p-4">Sidebar</aside>
      <main className="flex-1 p-6 bg-gray-100">Main Content</main>
    </div>
  );
}
```

---

## Summary
Styling in React can be done in many ways. CSS is the traditional method, CSS Modules help avoid conflicts, inline CSS is good for quick changes, and Bootstrap or Tailwind are powerful frameworks for building modern, responsive interfaces faster.
