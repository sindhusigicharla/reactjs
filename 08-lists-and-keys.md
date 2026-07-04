# 8. Lists and Keys

## What are Lists in React?
Lists are used when you want to display multiple similar items such as products, users, tasks, or employees.

In React, lists are commonly rendered using JavaScript's `map()` method.

### Example
```jsx
const fruits = ['Apple', 'Banana', 'Mango'];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li>{fruit}</li>
      ))}
    </ul>
  );
}
```

This displays a list of fruits on the screen.

---

## map()
`map()` is used to transform each item in an array into JSX.

### Syntax
```jsx
array.map((item, index) => {
  return <element>{item}</element>;
});
```

### Example
```jsx
const students = ['Asha', 'Ravi', 'Meera'];

function StudentList() {
  return (
    <ul>
      {students.map((student) => (
        <li key={student}>{student}</li>
      ))}
    </ul>
  );
}
```

### Explanation
- `map()` loops through each array item.
- It returns a new JSX element for each item.
- This is the main technique for rendering lists in React.

---

## Rendering Lists
Rendering lists means showing an array of data as a sequence of UI elements.

### Example with objects
```jsx
const employees = [
  { id: 1, name: 'Asha', role: 'Developer' },
  { id: 2, name: 'Ravi', role: 'Designer' },
  { id: 3, name: 'Nisha', role: 'Tester' }
];

function EmployeeList() {
  return (
    <ul>
      {employees.map((employee) => (
        <li key={employee.id}>
          {employee.name} - {employee.role}
        </li>
      ))}
    </ul>
  );
}
```

### Why this is useful
- Helps display data from arrays easily
- Keeps code short and clean
- Makes UI dynamic

---

## Keys
Keys help React identify which items have changed, been added, or removed.

### Why keys are important
React uses keys to efficiently update lists.

Without keys, React may render incorrectly or perform slower updates.

### Example
```jsx
const items = ['One', 'Two', 'Three'];

<ul>
  {items.map((item, index) => (
    <li key={index}>{item}</li>
  ))}
</ul>
```

### Better approach
Use a unique value such as `id` when possible.

```jsx
const products = [
  { id: 1, name: 'Phone' },
  { id: 2, name: 'Laptop' }
];

<ul>
  {products.map((product) => (
    <li key={product.id}>{product.name}</li>
  ))}
</ul>
```

### Rules for keys
- Keys should be unique among siblings.
- They should be stable.
- Avoid using index as the key if the list can change often.

---

## Filtering Lists
Filtering is used when you want to show only certain items from a list.

### Example
```jsx
const products = [
  { id: 1, name: 'Phone', category: 'electronics' },
  { id: 2, name: 'Book', category: 'education' },
  { id: 3, name: 'Laptop', category: 'electronics' }
];

function ElectronicsProducts() {
  const filteredProducts = products.filter((product) => product.category === 'electronics');

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

### Explanation
- `filter()` returns only the items that match the condition.
- `map()` then renders the filtered results.

This is very useful for search results, categories, or status-based lists.

---

## More Examples for Students

### Example 1: Render a list of colors
```jsx
const colors = ['Red', 'Green', 'Blue'];

function ColorList() {
  return (
    <ul>
      {colors.map((color) => (
        <li key={color}>{color}</li>
      ))}
    </ul>
  );
}
```

### Example 2: Render a list of books
```jsx
const books = [
  { id: 1, title: 'React Basics' },
  { id: 2, title: 'JavaScript Guide' }
];

function BookList() {
  return (
    <ul>
      {books.map((book) => (
        <li key={book.id}>{book.title}</li>
      ))}
    </ul>
  );
}
```

### Example 3: Filter students by grade
```jsx
const students = [
  { id: 1, name: 'Nina', grade: 'A' },
  { id: 2, name: 'Sam', grade: 'B' },
  { id: 3, name: 'Tara', grade: 'A' }
];

function TopStudents() {
  const topStudents = students.filter((student) => student.grade === 'A');

  return (
    <ul>
      {topStudents.map((student) => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}
```

---

## Exercises

### 1. Employee List
Create a list that displays employee names and roles.

```jsx
const employees = [
  { id: 1, name: 'Asha', role: 'Developer' },
  { id: 2, name: 'Ravi', role: 'Designer' },
  { id: 3, name: 'Nisha', role: 'Tester' }
];

function EmployeeList() {
  return (
    <ul>
      {employees.map((employee) => (
        <li key={employee.id}>
          {employee.name} - {employee.role}
        </li>
      ))}
    </ul>
  );
}
```

### 2. Todo List
Create a simple todo list with tasks.

```jsx
const todos = ['Study React', 'Practice JSX', 'Do homework'];

function TodoList() {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>{todo}</li>
      ))}
    </ul>
  );
}
```

### 3. Product Catalog
Create a product catalog from an array of products.

```jsx
const products = [
  { id: 1, name: 'Phone', price: 20000 },
  { id: 2, name: 'Laptop', price: 50000 },
  { id: 3, name: 'Headphones', price: 3000 }
];

function ProductCatalog() {
  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.name}</h3>
          <p>Price: ₹{product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## Summary
Lists are an essential part of React applications. The `map()` method is used to render arrays of data, and `keys` help React track and update list items efficiently. Filtering lists is also a common operation when you want to show only specific data.
