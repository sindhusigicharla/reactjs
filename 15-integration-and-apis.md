# 15. Integration and APIs

## What is Integration in React?
Integration in React means connecting your frontend application with external data sources such as APIs.

Most modern web apps use APIs to:
- display data from a server
- submit user information
- update or delete records
- fetch weather, products, users, and much more

React applications commonly use the Fetch API or Axios to communicate with backend services.

---

## Fetch API
The Fetch API is built into modern browsers and is used to make HTTP requests.

### Example: GET request
```jsx
fetch('https://jsonplaceholder.typicode.com/posts')
  .then((response) => response.json())
  .then((data) => console.log(data));
```

### Explanation
- `fetch()` sends a request to a URL.
- `response.json()` converts the response into JSON.
- The data is then available in JavaScript.

### Example with React state
```jsx
import { useEffect, useState } from 'react';

function Posts() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((res) => res.json())
      .then((data) => setPosts(data));
  }, []);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

---

## Axios
Axios is a popular library for making HTTP requests in JavaScript and React.

### Install Axios
```bash
npm install axios
```

### Example: GET request
```jsx
import axios from 'axios';

axios.get('https://jsonplaceholder.typicode.com/posts')
  .then((response) => console.log(response.data));
```

### Explanation
- Axios is cleaner and easier to read than the native Fetch API in many cases.
- It supports request and response interceptors.
- It is widely used in React projects.

---

## GET
GET is used to retrieve data from an API.

### Fetch example
```jsx
fetch('https://jsonplaceholder.typicode.com/users')
  .then((res) => res.json())
  .then((data) => console.log(data));
```

### Axios example
```jsx
axios.get('https://jsonplaceholder.typicode.com/users')
  .then((res) => console.log(res.data));
```

### Use cases
- getting users
- getting products
- getting posts
- loading data for a page

---

## POST
POST is used to send new data to a server.

### Fetch example
```jsx
fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: 'New Post',
    body: 'Hello from React',
    userId: 1
  })
})
  .then((res) => res.json())
  .then((data) => console.log(data));
```

### Axios example
```jsx
axios.post('https://jsonplaceholder.typicode.com/posts', {
  title: 'New Post',
  body: 'Hello from React',
  userId: 1
})
  .then((res) => console.log(res.data));
```

### Use cases
- creating a new user
- adding a product
- submitting a contact form

---

## PUT
PUT is used to update an existing resource completely.

### Axios example
```jsx
axios.put('https://jsonplaceholder.typicode.com/posts/1', {
  title: 'Updated title',
  body: 'Updated body',
  userId: 1
})
  .then((res) => console.log(res.data));
```

### Explanation
- PUT replaces the existing resource with the new data.
- It is commonly used for full updates.

---

## DELETE
DELETE removes an existing resource.

### Axios example
```jsx
axios.delete('https://jsonplaceholder.typicode.com/posts/1')
  .then((res) => console.log(res.data));
```

### Explanation
- DELETE is used to remove records from a backend.
- It is commonly used in CRUD applications.

---

## Loading State
A loading state is shown while data is being fetched.

### Example
```jsx
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Why it is important
- Improves user experience
- Prevents empty content while data is loading
- Makes the app feel more professional

---

## Error Handling
Error handling helps manage failed requests gracefully.

### Example
```jsx
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState('');

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => {
        if (!res.ok) {
          throw new Error('Failed to fetch users');
        }
        return res.json();
      })
      .then((data) => setUsers(data))
      .catch((err) => setError(err.message));
  }, []);

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Best practices
- show friendly error messages
- handle network failures
- use `try/catch` with async/await if needed

---

## More Examples for Students

### Example 1: Fetch weather data
```jsx
import { useEffect, useState } from 'react';

function WeatherApp() {
  const [weather, setWeather] = useState(null);

  useEffect(() => {
    fetch('https://api.open-meteo.com/v1/forecast?latitude=12.9716&longitude=77.5946&current_weather=true')
      .then((res) => res.json())
      .then((data) => setWeather(data.current_weather));
  }, []);

  return <div>{weather ? <p>Temperature: {weather.temperature}°C</p> : <p>Loading...</p>}</div>;
}
```

### Example 2: Axios GET with loading and error
```jsx
import { useEffect, useState } from 'react';
import axios from 'axios';

function Products() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    axios.get('https://fakestoreapi.com/products')
      .then((res) => {
        setProducts(res.data);
        setLoading(false);
      })
      .catch((err) => {
        setError('Failed to load products');
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return <div>{products.length} products loaded</div>;
}
```

---

## Exercises

### 1. Weather App
Create a weather app that fetches current weather data from an API and displays it.

```jsx
import { useEffect, useState } from 'react';

function WeatherApp() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('https://api.open-meteo.com/v1/forecast?latitude=12.9716&longitude=77.5946&current_weather=true')
      .then((res) => res.json())
      .then((json) => setData(json.current_weather));
  }, []);

  return (
    <div>
      {data ? <h2>Temperature: {data.temperature}°C</h2> : <p>Loading...</p>}
    </div>
  );
}
```

### 2. Users CRUD
Create an app that can list, add, update, and delete users.

```jsx
import { useEffect, useState } from 'react';
import axios from 'axios';

function UsersCrud() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    axios.get('https://jsonplaceholder.typicode.com/users')
      .then((res) => setUsers(res.data));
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

### 3. Product Listing
Create a product list page that fetches products from an API.

```jsx
import { useEffect, useState } from 'react';
import axios from 'axios';

function ProductListing() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    axios.get('https://fakestoreapi.com/products')
      .then((res) => setProducts(res.data));
  }, []);

  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.title}</h3>
          <p>${product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## Summary
Integration in React is about connecting frontend components with backend APIs. The Fetch API and Axios are the most common tools. You will often use GET, POST, PUT, and DELETE requests, and it is important to manage loading states and errors properly for a smooth user experience.
