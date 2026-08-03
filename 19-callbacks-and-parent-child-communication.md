# 19. Callbacks and Parent-Child Communication

## What are Callback Props?
Callback props are functions passed from a parent component to a child component.

They let the child notify the parent when something happens, such as a button click, form submission, or data change.

This is one of the most common ways React components communicate.

---

## Parent to Child Communication
Parent to child communication happens by passing data through props.

### Example
```jsx
function Child({ message }) {
  return <h2>{message}</h2>;
}

function Parent() {
  return <Child message="Hello from parent" />;
}
```

### Explanation
- The parent sends data down to the child.
- The child receives it through props.
- This flow is one-way: parent to child.

---

## Child to Parent Communication
React does not send data upward automatically.

To communicate from child to parent, the parent passes a function as a prop, and the child calls that function.

### Example
```jsx
function Child({ onSendMessage }) {
  return <button onClick={() => onSendMessage('Message from child')}>Send</button>;
}

function Parent() {
  const handleMessage = (text) => {
    alert(text);
  };

  return <Child onSendMessage={handleMessage} />;
}
```

### How it works
- The parent defines a function.
- The parent passes that function to the child.
- The child calls the function when an event happens.
- The parent receives the data and can update state.

---

## Why Callback Props Are Useful
Callback props help when:

- A child component needs to update the parent state.
- A child component triggers an action in the parent.
- You want to keep components reusable and separated.

Examples include:

- Form inputs
- Like buttons
- Todo item delete buttons
- Modal close buttons

---

## Example Project: Todo List
This small project shows how a child component sends data to a parent component.

### Project Idea
- The parent stores the todo list in state.
- The child input form sends a new todo to the parent.
- The child todo item can also notify the parent when it should be deleted.

### Folder Structure
```txt
src/
  App.jsx
  components/
    TodoForm.jsx
    TodoList.jsx
    TodoItem.jsx
```

---

## App Component
```jsx
import { useState } from 'react';
import TodoForm from './components/TodoForm';
import TodoList from './components/TodoList';

function App() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn props' },
    { id: 2, text: 'Learn callbacks' }
  ]);

  const addTodo = (text) => {
    const newTodo = {
      id: Date.now(),
      text
    };

    setTodos([...todos, newTodo]);
  };

  const deleteTodo = (id) => {
    setTodos(todos.filter((todo) => todo.id !== id));
  };

  return (
    <div>
      <h1>Todo App</h1>
      <TodoForm onAddTodo={addTodo} />
      <TodoList todos={todos} onDeleteTodo={deleteTodo} />
    </div>
  );
}

export default App;
```

---

## TodoForm Component
```jsx
import { useState } from 'react';

function TodoForm({ onAddTodo }) {
  const [text, setText] = useState('');

  const handleSubmit = (event) => {
    event.preventDefault();

    if (!text.trim()) return;

    onAddTodo(text);
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a todo"
      />
      <button type="submit">Add Todo</button>
    </form>
  );
}

export default TodoForm;
```

### What this shows
- The form is a child component.
- It does not own the todo list.
- It sends the new todo text to the parent using `onAddTodo`.

---

## TodoList Component
```jsx
import TodoItem from './TodoItem';

function TodoList({ todos, onDeleteTodo }) {
  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onDeleteTodo={onDeleteTodo}
        />
      ))}
    </ul>
  );
}

export default TodoList;
```

---

## TodoItem Component
```jsx
function TodoItem({ todo, onDeleteTodo }) {
  return (
    <li>
      {todo.text}
      <button onClick={() => onDeleteTodo(todo.id)}>Delete</button>
    </li>
  );
}

export default TodoItem;
```

### Explanation
- The item shows todo data passed from the parent.
- When Delete is clicked, the child calls the callback prop.
- The parent updates the list state.

---

## Data Flow Summary
Think of React communication like this:

### Parent to Child
- Pass data with props.
- Pass functions as callback props.

### Child to Parent
- Child calls the function received from props.
- Parent handles the update.

This keeps the logic predictable and easy to maintain.

---

## Common Use Cases
Callback props are commonly used for:

- Handling form submit events
- Opening or closing modals
- Updating counters
- Deleting items from a list
- Sending selected values back to a parent

---

## Best Practices
- Keep state in the nearest common parent.
- Pass only the data and functions that the child needs.
- Use clear prop names like `onSave`, `onDelete`, or `onSubmit`.
- Keep child components reusable and focused on UI.

---

## Practice Exercise
Create a small app with:

- A parent component that stores a list of notes.
- A child form that adds a new note.
- A child note item that removes itself using a callback prop.

---

## Summary
Parent-to-child communication in React happens through props.
Child-to-parent communication happens by passing callback functions from the parent to the child.

This pattern is simple, reusable, and essential for building real React applications.