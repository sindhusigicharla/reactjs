# 5. State

## What is State?
State is data that changes over time in a React component. It helps a component remember information and update the UI when that information changes.

Examples of state:
- A counter value
- Whether a button is clicked or not
- User input in a form
- A list of items in a shopping cart

State is important because it makes React applications dynamic and interactive.

### Example
```jsx
function Counter() {
  let count = 0;

  return (
    <div>
      <p>Count: {count}</p>
      <button>Increase</button>
    </div>
  );
}
```

In this example, `count` is not real state yet. If the value changes, the UI will not automatically update. That is why React provides `useState`.

---

## useState Hook
`useState` is a React Hook used to add state to functional components.

### Syntax
```jsx
import { useState } from 'react';

const [state, setState] = useState(initialValue);
```

### Explanation
- `state` stores the current value
- `setState` updates the value
- `useState(initialValue)` sets the starting value

### Example
```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

### Why useState is important
When state changes, React re-renders the component so the UI stays updated.

---

## Updating State
State changes are made using the setter function returned by `useState`.

### Example
```jsx
const [count, setCount] = useState(0);

setCount(5);
```

### Increment example
```jsx
<button onClick={() => setCount(count + 1)}>+</button>
```

### Decrement example
```jsx
<button onClick={() => setCount(count - 1)}>-</button>
```

### Important note
State updates are asynchronous in React. If you need the newest value, it is often better to use a functional update.

### Functional update example
```jsx
setCount(prevCount => prevCount + 1);
```

This is especially useful when updates depend on the previous value.

---

## Multiple States
A component can have more than one state variable.

### Example
```jsx
import { useState } from 'react';

function Profile() {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={age} onChange={(e) => setAge(e.target.value)} />
    </div>
  );
}
```

### Why use multiple states?
- Keeps state organized
- Makes it easier to manage each piece of data separately
- Useful when different inputs are independent

---

## Objects in State
You can store objects in state when a component needs to manage related data together.

### Example
```jsx
import { useState } from 'react';

function UserForm() {
  const [user, setUser] = useState({ name: '', email: '' });

  return (
    <div>
      <input
        value={user.name}
        onChange={(e) => setUser({ ...user, name: e.target.value })}
      />
      <input
        value={user.email}
        onChange={(e) => setUser({ ...user, email: e.target.value })}
      />
    </div>
  );
}
```

### Important point
When updating an object, do not mutate the object directly. Instead, create a new object using the spread operator `...`.

### Why?
React uses reference comparison. A new object tells React that state changed.

---

## Arrays in State
Arrays are useful for storing lists such as tasks, products, comments, or cart items.

### Example
```jsx
import { useState } from 'react';

function TodoList() {
  const [todos, setTodos] = useState(['Study React', 'Practice JSX']);

  return (
    <div>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>{todo}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Adding an item
```jsx
setTodos([...todos, 'Write notes']);
```

### Removing an item
```jsx
setTodos(todos.filter((_, index) => index !== 0));
```

### Important point
Like objects, arrays should be updated immutably.

---

## More Examples for Students

### Example 1: Text input state
```jsx
import { useState } from 'react';

function NameInput() {
  const [name, setName] = useState('');

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <p>Hello, {name}</p>
    </div>
  );
}
```

### Example 2: Toggle visibility
```jsx
import { useState } from 'react';

function ToggleText() {
  const [visible, setVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setVisible(!visible)}>Toggle</button>
      {visible && <p>Now you can see me!</p>}
    </div>
  );
}
```

### Example 3: Rating state
```jsx
import { useState } from 'react';

function Rating() {
  const [rating, setRating] = useState(0);

  return (
    <div>
      <p>Rating: {rating}</p>
      <button onClick={() => setRating(rating + 1)}>+</button>
    </div>
  );
}
```

---

## Exercises

### 1. Counter
Create a counter that increases and decreases.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increase</button>
      <button onClick={() => setCount(count - 1)}>Decrease</button>
    </div>
  );
}
```

### 2. Like Button
Create a button that toggles between liked and not liked.

```jsx
import { useState } from 'react';

function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? '💖 Liked' : '🤍 Like'}
    </button>
  );
}
```

### 3. Toggle Password
Create a password input that can show or hide the password.

```jsx
import { useState } from 'react';

function TogglePassword() {
  const [password, setPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);

  return (
    <div>
      <input
        type={showPassword ? 'text' : 'password'}
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button onClick={() => setShowPassword(!showPassword)}>
        {showPassword ? 'Hide' : 'Show'}
      </button>
    </div>
  );
}
```

### 4. Shopping Cart Quantity
Create a shopping cart quantity component where users can increase or decrease item quantity.

```jsx
import { useState } from 'react';

function ShoppingCart() {
  const [quantity, setQuantity] = useState(1);

  return (
    <div>
      <h3>Item Quantity: {quantity}</h3>
      <button onClick={() => setQuantity(quantity + 1)}>+</button>
      <button onClick={() => setQuantity(quantity - 1)} disabled={quantity === 0}>-</button>
    </div>
  );
}
```

### 5. Extra Practice: Task List
Create a simple task list that adds tasks using state.

```jsx
import { useState } from 'react';

function TaskList() {
  const [tasks, setTasks] = useState(['Learn React']);
  const [input, setInput] = useState('');

  const addTask = () => {
    if (input.trim() !== '') {
      setTasks([...tasks, input]);
      setInput('');
    }
  };

  return (
    <div>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={addTask}>Add Task</button>
      <ul>
        {tasks.map((task, index) => (
          <li key={index}>{task}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Summary
State is one of the core concepts in React. It allows components to store and update dynamic data. With `useState`, you can manage counters, forms, toggles, lists, and much more. Learning how to update state correctly is essential for building interactive React applications.
