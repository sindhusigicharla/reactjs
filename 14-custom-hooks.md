# 14. Custom Hooks

## What are Custom Hooks?
Custom hooks are JavaScript functions that start with the word `use` and contain reusable logic for React components.

They allow you to extract component logic into a separate function so it can be reused across multiple components.

### Why use custom hooks?
- To avoid duplicating code
- To keep components clean
- To share logic between components
- To make React code easier to maintain

---

## Why Custom Hooks?
In React, many components may need the same logic, such as:
- fetching data
- managing local storage
- handling toggles
- listening to window resize

Instead of writing the same code again and again, you can place that logic in a custom hook.

### Example of duplicate logic
```jsx
function ComponentA() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((res) => res.json())
      .then((result) => setData(result));
  }, []);

  return <div>{data ? 'Loaded' : 'Loading...'}</div>;
}

function ComponentB() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((res) => res.json())
      .then((result) => setData(result));
  }, []);

  return <div>{data ? 'Loaded' : 'Loading...'}</div>;
}
```

This logic can be moved into a custom hook.

---

## Creating Hooks
A custom hook is just a function that uses other hooks.

### Rule
Custom hooks must start with `use`.

### Example
```jsx
import { useEffect, useState } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((result) => {
        setData(result);
        setLoading(false);
      });
  }, [url]);

  return { data, loading };
}
```

### Usage
```jsx
function Posts() {
  const { data, loading } = useFetch('https://jsonplaceholder.typicode.com/posts');

  if (loading) return <p>Loading...</p>;

  return <div>{data ? data.length : 0} posts loaded</div>;
}
```

### Explanation
- The hook handles the logic.
- The component simply uses the returned values.

---

## Reusability
The main benefit of custom hooks is reusability.

You can use the same hook in many components.

### Example
```jsx
function ProductList() {
  const { data, loading } = useFetch('https://fakestoreapi.com/products');
  return <div>{loading ? 'Loading...' : 'Products loaded'}</div>;
}
```

```jsx
function UserList() {
  const { data, loading } = useFetch('https://jsonplaceholder.typicode.com/users');
  return <div>{loading ? 'Loading...' : 'Users loaded'}</div>;
}
```

### Benefits
- less duplication
- cleaner components
- more maintainable code

---

## More Examples for Students

### Example 1: useLocalStorage
```jsx
import { useState } from 'react';

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  const updateValue = (newValue) => {
    setValue(newValue);
    localStorage.setItem(key, JSON.stringify(newValue));
  };

  return [value, updateValue];
}
```

### Example 2: useToggle
```jsx
import { useState } from 'react';

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => setValue((prev) => !prev);

  return [value, toggle];
}
```

---

## Exercises

### 1. useFetch
Create a custom hook to fetch data from an API.

```jsx
import { useEffect, useState } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((result) => {
        setData(result);
        setLoading(false);
      });
  }, [url]);

  return { data, loading };
}
```

### 2. useLocalStorage
Create a custom hook to read and write data from local storage.

```jsx
import { useState } from 'react';

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  const updateValue = (newValue) => {
    setValue(newValue);
    localStorage.setItem(key, JSON.stringify(newValue));
  };

  return [value, updateValue];
}
```

### 3. useToggle
Create a custom hook that toggles between true and false.

```jsx
import { useState } from 'react';

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => setValue((prev) => !prev);

  return [value, toggle];
}
```

---

## Summary
Custom hooks help you reuse logic across components and keep your code organized. They are especially useful for common patterns like fetching data, reading local storage, and toggling states. The main idea is simple: move repeated logic into a hook and use it wherever needed.
