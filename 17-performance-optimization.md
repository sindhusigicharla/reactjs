# 17. Performance Optimization

## What is Performance Optimization in React?
Performance optimization is the process of making React applications faster, smoother, and more efficient.

React apps can become slow when:
- too many components re-render
- expensive calculations run repeatedly
- large bundles are loaded at once
- unnecessary data is fetched or processed

Optimizing performance helps improve user experience and app responsiveness.

---

## React.memo
`React.memo` is used to prevent a functional component from re-rendering when its props have not changed.

### Example
```jsx
import React from 'react';

const Child = React.memo(function Child({ count }) {
  console.log('Child rendered');
  return <h2>Count: {count}</h2>;
});
```

### Explanation
- If the `count` prop stays the same, the component does not re-render.
- This helps reduce unnecessary renders.

### When to use it
- For components that receive stable props
- For large or expensive child components

### Example with parent component
```jsx
function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('Asha');

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Increase</button>
      <button onClick={() => setName('Ravi')}>Change Name</button>
      <Child count={count} />
    </div>
  );
}
```

In this case, `Child` will not re-render when only `name` changes because it is wrapped in `React.memo`.

---

## useMemo
`useMemo` is used to memoize a computed value so it is not recalculated on every render.

### Example
```jsx
import { useMemo, useState } from 'react';

function ExpensiveComponent() {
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

### Explanation
- The calculation runs only when `value` changes.
- It avoids unnecessary repeated work.

### Best use cases
- expensive calculations
- filtering large lists
- derived data from props or state

---

## useCallback
`useCallback` is used to memoize functions so they are not recreated on every render.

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

### Explanation
- The `increment` function stays the same between renders.
- This helps avoid unnecessary re-renders of child components that depend on the function prop.

### Best use cases
- callback props passed to memoized child components
- event handlers in large apps

---

## Lazy Loading
Lazy loading means loading a component or resource only when it is needed.

This reduces the initial load time of the app.

### Example
```jsx
import { lazy, Suspense } from 'react';

const ProfilePage = lazy(() => import('./ProfilePage'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <ProfilePage />
    </Suspense>
  );
}
```

### Explanation
- The `ProfilePage` component is loaded only when it is needed.
- The fallback UI is shown until it finishes loading.

### Benefits
- faster initial page load
- better performance for large apps

---

## Code Splitting
Code splitting means breaking your application into smaller bundles so the browser loads only what is necessary.

This is often done with dynamic imports and React lazy loading.

### Example
```jsx
const Dashboard = React.lazy(() => import('./Dashboard'));
```

### Explanation
- Instead of loading the entire app at once, the app loads parts only when required.
- This improves startup speed and reduces initial bundle size.

### Benefits
- smaller initial bundle
- improved loading performance
- better scalability for large applications

---

## More Examples for Students

### Example 1: Memoizing filtered list
```jsx
import { useMemo, useState } from 'react';

function SearchList() {
  const [query, setQuery] = useState('');
  const items = ['Apple', 'Banana', 'Mango', 'Orange'];

  const filteredItems = useMemo(() => {
    return items.filter((item) => item.toLowerCase().includes(query.toLowerCase()));
  }, [query]);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {filteredItems.map((item) => <li key={item}>{item}</li>)}
      </ul>
    </div>
  );
}
```

### Example 2: Memoized button component
```jsx
import React, { useCallback, useState } from 'react';

const Button = React.memo(function Button({ onClick }) {
  return <button onClick={onClick}>Click</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    setCount((c) => c + 1);
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <Button onClick={handleClick} />
    </div>
  );
}
```

---

## Summary
Performance optimization in React helps make applications faster and smoother. The main techniques include `React.memo` to avoid unnecessary renders, `useMemo` to memoize expensive values, `useCallback` to memoize functions, and lazy loading/code splitting to reduce initial load time.
