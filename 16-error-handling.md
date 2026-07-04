# 16. Error Handling

## What is Error Handling in React?
Error handling is the process of managing problems that happen while a React app is running.

Errors can happen because of:
- invalid user input
- failed API requests
- broken components
- unexpected runtime issues

Good error handling makes the app more reliable and improves the user experience.

---

## Error Boundaries
Error boundaries are React components that catch JavaScript errors in their child component tree.

They help prevent the whole app from crashing when one part fails.

### Example
```jsx
import React from 'react';

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.log(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }

    return this.props.children;
  }
}
```

### Usage
```jsx
<ErrorBoundary>
  <BrokenComponent />
</ErrorBoundary>
```

### Explanation
- If a child component throws an error, the boundary catches it.
- A fallback UI can be shown instead of crashing the entire app.

---

## Try/Catch
`try/catch` is a JavaScript technique used to handle exceptions in code.

### Example
```jsx
function divide(a, b) {
  try {
    if (b === 0) {
      throw new Error('Division by zero is not allowed');
    }
    return a / b;
  } catch (error) {
    console.log(error.message);
    return 'Error occurred';
  }
}
```

### In React
You can use `try/catch` inside event handlers or async functions.

```jsx
const handleSubmit = async () => {
  try {
    await fetchData();
  } catch (error) {
    console.log('Failed to fetch data');
  }
};
```

### Explanation
- `try` contains the code that may fail.
- `catch` handles the error safely.

---

## API Errors
API errors happen when a request to a server fails.

Common reasons include:
- network issue
- invalid URL
- server error
- unauthorized access

### Example with fetch
```jsx
fetch('https://example.com/api')
  .then((response) => {
    if (!response.ok) {
      throw new Error('Request failed');
    }
    return response.json();
  })
  .catch((error) => {
    console.log(error.message);
  });
```

### Example with axios
```jsx
axios.get('https://example.com/api')
  .catch((error) => {
    console.log(error.message);
  });
```

### Best practice
Always handle API errors so the app does not break unexpectedly.

---

## Fallback UI
Fallback UI is the UI shown when something goes wrong.

It can be:
- a friendly error message
- a retry button
- a placeholder component

### Example
```jsx
function ErrorFallback() {
  return <h2>Something went wrong. Please try again.</h2>;
}
```

### In an error boundary
```jsx
if (this.state.hasError) {
  return <ErrorFallback />;
}
```

### Explanation
Fallback UI helps users understand that an issue happened without crashing the page.

---

## More Examples for Students

### Example 1: Handling form submission error
```jsx
function Form() {
  const handleSubmit = (e) => {
    e.preventDefault();

    try {
      // form logic
    } catch (error) {
      alert('Something went wrong');
    }
  };

  return <button onClick={handleSubmit}>Submit</button>;
}
```

### Example 2: API fetch with error state
```jsx
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState('');

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => {
        if (!res.ok) {
          throw new Error('Failed to load users');
        }
        return res.json();
      })
      .then((data) => setUsers(data))
      .catch((err) => setError(err.message));
  }, []);

  if (error) {
    return <p>{error}</p>;
  }

  return <div>{users.length} users loaded</div>;
}
```

---

## Summary
Error handling in React is important for building stable applications. You can use error boundaries to catch component failures, `try/catch` for runtime issues, and proper API error handling to show fallback UI and friendly messages to users.
