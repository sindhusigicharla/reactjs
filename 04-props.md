# 4. Props

## What are Props?
Props stand for properties. They are a way to pass data from one component to another in React.

Props make components reusable because the same component can display different data depending on the values passed to it.

### Example
```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

Usage:
```jsx
<Greeting name="Asha" />
<Greeting name="Ravi" />
```

### Explanation
- The parent component passes data to the child component.
- The child component receives that data through props.
- Props are read-only, which means a child component cannot change them directly.

---

## Passing Data
Props are passed from parent to child using attributes.

### Example
```jsx
function WelcomeMessage() {
  return <Greeting name="Sneha" age="21" />;
}

function Greeting(props) {
  return (
    <div>
      <h2>Hello {props.name}</h2>
      <p>Age: {props.age}</p>
    </div>
  );
}
```

### Important points
- Data is passed as attributes in JSX.
- The receiving component accesses it using `props.attributeName`.
- You can pass strings, numbers, booleans, arrays, objects, and even functions.

### Example with multiple props
```jsx
function StudentCard(props) {
  return (
    <div>
      <h3>{props.name}</h3>
      <p>{props.course}</p>
      <p>{props.grade}</p>
    </div>
  );
}

function App() {
  return <StudentCard name="Anjali" course="React" grade="A" />;
}
```

---

## Default Props
Sometimes a component may receive no value for a prop. In that case, we can define default props.

### Example
```jsx
function Button(props) {
  return <button>{props.label}</button>;
}

Button.defaultProps = {
  label: 'Click Me'
};
```

Usage:
```jsx
<Button />
```

If no `label` is passed, the default value `Click Me` will be used.

### Modern React example
You can also use default parameter values in functional components:

```jsx
function Button({ label = 'Click Me' }) {
  return <button>{label}</button>;
}
```

This is cleaner and more commonly used.

---

## Children Props
Children props allow you to pass content between the opening and closing tags of a component.

### Example
```jsx
function Card(props) {
  return (
    <div className="card">
      <h3>{props.title}</h3>
      <p>{props.children}</p>
    </div>
  );
}
```

Usage:
```jsx
<Card title="Welcome">
  This is the content inside the card.
</Card>
```

### Explanation
- `props.children` represents whatever is placed inside the component tags.
- This is useful for creating reusable wrapper components.

### Another example
```jsx
function Alert(props) {
  return <div className="alert">{props.children}</div>;
}
```

```jsx
<Alert>
  Please fill in the form correctly.
</Alert>
```

---

## Destructuring Props
Destructuring makes code cleaner and easier to read.

Instead of writing `props.name` every time, we can extract the values directly.

### Without destructuring
```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

### With destructuring
```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

### Example with multiple props
```jsx
function StudentCard({ name, course, grade }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>{course}</p>
      <p>{grade}</p>
    </div>
  );
}
```

### Benefits of destructuring
- Cleaner code
- Easier to read
- Less repetition

---

## More Examples for Students

### Example 1: Passing a string
```jsx
function Message(props) {
  return <p>{props.text}</p>;
}

<Message text="Good morning" />
```

### Example 2: Passing a number
```jsx
function AgeBox(props) {
  return <p>Age: {props.age}</p>;
}

<AgeBox age={18} />
```

### Example 3: Passing a boolean
```jsx
function Status(props) {
  return <p>{props.isActive ? 'Active' : 'Inactive'}</p>;
}

<Status isActive={true} />
```

### Example 4: Passing an object
```jsx
function UserInfo(props) {
  return (
    <div>
      <h3>{props.user.name}</h3>
      <p>{props.user.email}</p>
    </div>
  );
}

<UserInfo user={{ name: 'Meera', email: 'meera@example.com' }} />
```

### Example 5: Passing a function
```jsx
function ActionButton(props) {
  return <button onClick={props.onClick}>Click Me</button>;
}

<ActionButton onClick={() => alert('Button clicked')} />
```

---

## Exercises

### 1. Movie Card
Create a reusable movie card component that receives title, genre, and rating.

```jsx
function MovieCard({ title, genre, rating }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <p>Genre: {genre}</p>
      <p>Rating: {rating}/10</p>
    </div>
  );
}
```

### 2. User Profile
Create a user profile component with name, profession, and location.

```jsx
function UserProfile({ name, profession, location }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>{profession}</p>
      <p>{location}</p>
    </div>
  );
}
```

### 3. Book Card
Create a book card component with title, author, price, and description.

```jsx
function BookCard({ title, author, price, description }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <p>Author: {author}</p>
      <p>Price: ₹{price}</p>
      <p>{description}</p>
    </div>
  );
}
```

### 4. Extra Practice: Student Card
Create a student card that receives name, course, and grade.

```jsx
function StudentCard({ name, course, grade }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Course: {course}</p>
      <p>Grade: {grade}</p>
    </div>
  );
}
```

---

## Summary
Props are one of the most important concepts in React. They allow data to flow from parent components to child components, making components reusable and flexible. Understanding props is essential for building dynamic React applications.
