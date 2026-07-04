# 6. Event Handling

## What is Event Handling?
Event handling in React means responding to user actions such as clicking a button, typing in an input field, submitting a form, or moving the mouse.

React lets you attach event handlers to elements using JSX syntax. These handlers are written as functions and are triggered when the user interacts with the UI.

### Example
```jsx
function Button() {
  function handleClick() {
    alert('Button clicked');
  }

  return <button onClick={handleClick}>Click Me</button>;
}
```

In this example, clicking the button runs the `handleClick` function.

---

## onClick
`onClick` is used when a user clicks an element such as a button, link, or div.

### Basic example
```jsx
function ClickButton() {
  const handleClick = () => {
    console.log('Button clicked');
  };

  return <button onClick={handleClick}>Click Me</button>;
}
```

### Example with state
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
- `onClick` listens for a click event.
- The function assigned to it runs when the element is clicked.
- It is commonly used for buttons and interactive elements.

---

## onChange
`onChange` is used when the value of an input element changes, such as typing in a textbox or selecting an option.

### Text input example
```jsx
import { useState } from 'react';

function NameInput() {
  const [name, setName] = useState('');

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <p>Hello, {name}</p>
    </div>
  );
}
```

### Explanation
- `e` is the event object.
- `e.target.value` gives the current value typed by the user.
- `onChange` is commonly used in forms and controlled inputs.

---

## onSubmit
`onSubmit` is used with forms. It runs when the form is submitted.

### Example
```jsx
import { useState } from 'react';

function LoginForm() {
  const [name, setName] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Hello, ${name}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Explanation
- `e.preventDefault()` stops the page from refreshing.
- This is very important in React forms.
- `onSubmit` is used to process user input when the form is submitted.

---

## Keyboard Events
Keyboard events are triggered when the user presses or releases keys on the keyboard.

### Common keyboard events
- `onKeyDown`
- `onKeyUp`
- `onKeyPress` (older usage)

### Example
```jsx
function KeyPressExample() {
  const handleKeyDown = (e) => {
    console.log('Key pressed:', e.key);
  };

  return <input onKeyDown={handleKeyDown} />;
}
```

### Explanation
- `e.key` gives the specific key that was pressed.
- Keyboard events are useful for search bars, shortcuts, and form validation.

### Example with Enter key
```jsx
function SearchBox() {
  const handleKeyDown = (e) => {
    if (e.key === 'Enter') {
      alert('Search submitted');
    }
  };

  return <input placeholder="Search" onKeyDown={handleKeyDown} />;
}
```

---

## Mouse Events
Mouse events happen when the user interacts with the mouse.

### Common mouse events
- `onMouseEnter`
- `onMouseLeave`
- `onMouseOver`
- `onMouseOut`
- `onDoubleClick`

### Example
```jsx
function HoverBox() {
  return (
    <div
      onMouseEnter={() => console.log('Mouse entered')}
      onMouseLeave={() => console.log('Mouse left')}
      style={{ width: '200px', height: '100px', border: '1px solid black' }}
    >
      Hover over me
    </div>
  );
}
```

### Explanation
- Mouse events are useful for tooltips, hover effects, and interactive UI components.

---

## More Examples for Students

### Example 1: Button click with alert
```jsx
function ShowAlert() {
  return <button onClick={() => alert('Hello!')}>Show Alert</button>;
}
```

### Example 2: Input change with live text
```jsx
import { useState } from 'react';

function LiveText() {
  const [text, setText] = useState('');

  return (
    <div>
      <input onChange={(e) => setText(e.target.value)} />
      <p>You typed: {text}</p>
    </div>
  );
}
```

### Example 3: Form submission with preventDefault
```jsx
function ContactForm() {
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted');
  };

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Send</button>
    </form>
  );
}
```

---

## Exercises

### 1. Button Click Counter
Create a button that increases a counter every time it is clicked.

```jsx
import { useState } from 'react';

function ButtonClickCounter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Clicks: {count}</p>
      <button onClick={() => setCount(count + 1)}>Click Me</button>
    </div>
  );
}
```

### 2. Login Form
Create a login form with username and password fields and a submit button.

```jsx
import { useState } from 'react';

function LoginForm() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Username: ${username}\nPassword: ${password}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Username"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />
      <input
        type="password"
        placeholder="Password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

### 3. Color Changer
Create a button that changes the background color when clicked.

```jsx
import { useState } from 'react';

function ColorChanger() {
  const [color, setColor] = useState('white');

  return (
    <div style={{ backgroundColor: color, padding: '20px' }}>
      <button onClick={() => setColor('lightblue')}>Blue</button>
      <button onClick={() => setColor('lightgreen')}>Green</button>
      <button onClick={() => setColor('lightcoral')}>Red</button>
    </div>
  );
}
```

---

## Summary
Event handling is how React responds to user actions. Common events like `onClick`, `onChange`, `onSubmit`, keyboard events, and mouse events help make applications interactive and user-friendly. Understanding these events is an essential part of React development.
