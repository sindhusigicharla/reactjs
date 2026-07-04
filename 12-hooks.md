# 12. Hooks

## What are Hooks?
Hooks are special functions in React that let functional components use React features such as state, lifecycle behavior, references, and performance optimizations.

Before hooks, class components were mainly used for state and lifecycle methods. Hooks made functional components more powerful and easier to use.

### Why hooks are important
- Write simpler functional components
- Reuse logic with custom hooks
- Keep code more readable
- Avoid class component complexity

---

## useState

### Basics
`useState` lets a functional component manage state.

### Syntax
```jsx
import { useState } from 'react';

const [value, setValue] = useState(initialValue);
```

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

### Explanation
- `count` stores the current state value.
- `setCount` updates that value.
- When the state changes, React re-renders the component.

### More examples
```jsx
function NameInput() {
  const [name, setName] = useState('');

  return (
    <input value={name} onChange={(e) => setName(e.target.value)} />
  );
}
```

---

## Updating Objects with useState
When state contains an object, update it immutably by creating a new object.

### Example
```jsx
import { useState } from 'react';

function UserProfile() {
  const [user, setUser] = useState({ name: 'Asha', age: 20 });

  const updateName = () => {
    setUser({ ...user, name: 'Ravi' });
  };

  return (
    <div>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <button onClick={updateName}>Change Name</button>
    </div>
  );
}
```

### Why this matters
React needs a new object reference to know that the state changed.

---

## Updating Arrays with useState
Arrays are commonly used for lists such as tasks, products, and comments.

### Example: adding an item
```jsx
import { useState } from 'react';

function TodoList() {
  const [todos, setTodos] = useState(['Study React']);

  const addTodo = () => {
    setTodos([...todos, 'Practice Hooks']);
  };

  return (
    <div>
      <button onClick={addTodo}>Add Task</button>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>{todo}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Example: removing an item
```jsx
const removeFirst = () => {
  setTodos(todos.filter((_, index) => index !== 0));
};
```

### Important note
Always create a new array rather than mutating the existing one directly.

---

## useEffect

### Lifecycle
`useEffect` is used to perform side effects in functional components.

Side effects include:
- fetching data
- updating the document title
- setting timers
- subscribing to events

### Basic syntax
```jsx
import { useEffect } from 'react';

useEffect(() => {
  console.log('Component rendered');
}, []);
```

### Explanation
- The first argument is a function that runs after render.
- The second argument is the dependency array.

### Example: update title
```jsx
import { useEffect, useState } from 'react';

function TitleExample() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>Count {count}</button>;
}
```

---

## Dependency Array
The dependency array tells React when to re-run the effect.

### Cases
- `[]` → runs once after the first render
- `[count]` → runs when `count` changes
- `[name, age]` → runs when either changes
- no array → runs after every render

### Example
```jsx
useEffect(() => {
  console.log('Runs when name changes');
}, [name]);
```

---

## Cleanup Function
A cleanup function is used to remove resources created by an effect.

### Example
```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log('Tick');
  }, 1000);

  return () => clearInterval(timer);
}, []);
```

### Why cleanup matters
It prevents memory leaks and stops old effects from running.

---

## API Calls with useEffect
You can fetch data from an API inside `useEffect`.

### Example
```jsx
import { useEffect, useState } from 'react';

function UsersList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => res.json())
      .then((data) => setUsers(data));
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Explanation
- The effect runs after the component first renders.
- The data is fetched and stored in state.
- The UI updates when the data arrives.

---

## useRef

### Basics
`useRef` creates a mutable reference that does not trigger re-render when updated.

### Common uses
- focus input
- store previous value
- timer ID
- DOM element access

### Example: Focus input
```jsx
import { useRef } from 'react';

function FocusInput() {
  const inputRef = useRef(null);

  const handleClick = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <input ref={inputRef} />
      <button onClick={handleClick}>Focus Input</button>
    </div>
  );
}
```

### Example: Timer
```jsx
import { useRef, useEffect } from 'react';

function TimerExample() {
  const intervalRef = useRef(null);

  useEffect(() => {
    intervalRef.current = setInterval(() => {
      console.log('Timer running');
    }, 1000);

    return () => clearInterval(intervalRef.current);
  }, []);

  return <div>Timer started</div>;
}
```

---

## useMemo
`useMemo` is used to memoize a computed value so it is not recalculated unnecessarily.

### Syntax
```jsx
const value = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

### Example
```jsx
import { useMemo, useState } from 'react';

function ExpensiveCalculation() {
  const [count, setCount] = useState(0);
  const [value, setValue] = useState(10);

  const squaredValue = useMemo(() => {
    console.log('Calculating...');
    return value * value;
  }, [value]);

  return (
    <div>
      <p>Squared Value: {squaredValue}</p>
      <button onClick={() => setCount(count + 1)}>Re-render</button>
      <button onClick={() => setValue(value + 1)}>Increase Value</button>
    </div>
  );
}
```

### Why use it
It helps avoid recalculating expensive values when unrelated state changes.

---

## useCallback
`useCallback` memoizes a function so it does not get recreated on every render.

### Syntax
```jsx
const handleClick = useCallback(() => {
  console.log('Clicked');
}, []);
```

### Example
```jsx
import { useCallback, useState } from 'react';

function Parent() {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount((c) => c + 1);
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <Child onClick={increment} />
    </div>
  );
}

function Child({ onClick }) {
  return <button onClick={onClick}>Increase</button>;
}
```

### Why use it
It helps prevent unnecessary re-renders of child components when function props stay the same.

---

## More Examples for Students

### Example 1: Toggle dark mode
```jsx
import { useState } from 'react';

function DarkModeToggle() {
  const [darkMode, setDarkMode] = useState(false);

  return (
    <div style={{ background: darkMode ? 'black' : 'white', color: darkMode ? 'white' : 'black' }}>
      <button onClick={() => setDarkMode(!darkMode)}>
        {darkMode ? 'Light Mode' : 'Dark Mode'}
      </button>
    </div>
  );
}
```

### Example 2: Search filter with useMemo
```jsx
import { useMemo, useState } from 'react';

function SearchFilter() {
  const [query, setQuery] = useState('');
  const items = ['Apple', 'Banana', 'Mango', 'Orange'];

  const filteredItems = useMemo(() => {
    return items.filter((item) => item.toLowerCase().includes(query.toLowerCase()));
  }, [query]);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {filteredItems.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Exercises

### 1. Stopwatch
Create a stopwatch that starts, stops, and resets.

```jsx
import { useEffect, useState } from 'react';

function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;

    const timer = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(timer);
  }, [running]);

  return (
    <div>
      <h2>Seconds: {seconds}</h2>
      <button onClick={() => setRunning(true)}>Start</button>
      <button onClick={() => setRunning(false)}>Stop</button>
      <button onClick={() => setSeconds(0)}>Reset</button>
    </div>
  );
}
```

### 2. Search Filter
Create a search bar that filters a list of items.

```jsx
import { useMemo, useState } from 'react';

function SearchFilterExample() {
  const [query, setQuery] = useState('');
  const items = ['React', 'Vue', 'Angular', 'Svelte'];

  const filteredItems = useMemo(() => {
    return items.filter((item) => item.toLowerCase().includes(query.toLowerCase()));
  }, [query]);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {filteredItems.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

### 3. API Fetch
Fetch data from an API and show it in a list.

```jsx
import { useEffect, useState } from 'react';

function ApiFetchExample() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((res) => res.json())
      .then((data) => setPosts(data));
  }, []);

  return (
    <ul>
      {posts.slice(0, 5).map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### 4. Dark Mode with useState and useEffect
Create a dark mode toggle that also updates the document title and background.

```jsx
import { useEffect, useState } from 'react';

function DarkModeExample() {
  const [darkMode, setDarkMode] = useState(false);

  useEffect(() => {
    document.body.style.backgroundColor = darkMode ? '#111' : '#fff';
    document.body.style.color = darkMode ? '#fff' : '#111';
    document.title = darkMode ? 'Dark Mode' : 'Light Mode';
  }, [darkMode]);

  return (
    <button onClick={() => setDarkMode(!darkMode)}>
      {darkMode ? 'Switch to Light Mode' : 'Switch to Dark Mode'}
    </button>
  );
}
```

---

## Summary
Hooks make React functional components powerful and flexible. `useState` manages state, `useEffect` handles side effects, `useRef` stores references, `useMemo` improves performance, and `useCallback` prevents unnecessary re-renders. Learning hooks is essential for building modern React applications.
