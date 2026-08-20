# 20. useReducer Hook

## What is useReducer?
`useReducer` is a React Hook used to manage state with more complex update logic.

It is useful when:
- State contains multiple related values
- Many actions can change the same state
- The next state depends on the previous state
- State updates need to be organized in one place

For simple state, `useState` is usually easier. For complex state, `useReducer` can make updates more predictable and easier to maintain.

---

## useReducer Syntax
```jsx
import { useReducer } from 'react';

const [state, dispatch] = useReducer(reducer, initialState);
```

### Explanation
- `state` stores the current state.
- `dispatch` sends an action describing what happened.
- `reducer` calculates the next state.
- `initialState` provides the starting state.

A reducer receives the current state and an action, then returns a new state.

```jsx
function reducer(state, action) {
  // Return the next state based on action.type.
}
```

---

## Reducers and Actions
An action is an object that describes a state change. Most actions have a `type` property and may also contain a `payload`.

```jsx
const incrementAction = { type: 'increment' };
const addTodoAction = {
  type: 'add',
  payload: { id: 1, text: 'Learn reducers' }
};
```

The `dispatch` function sends an action to the reducer.

```jsx
dispatch({ type: 'increment' });
dispatch({ type: 'add', payload: newTodo });
```

### Common action types
- `increment`
- `decrement`
- `add`
- `remove`
- `update`
- `reset`

---

## Basic Counter Example
```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return initialState;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>Increase</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>Decrease</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

### How it works
1. A button calls `dispatch` with an action.
2. React sends the action and current state to the reducer.
3. The reducer returns the next state.
4. React re-renders the component with the new state.

---

## Managing Complex State
A reducer is helpful when several values belong to the same state object.

```jsx
const initialState = {
  name: '',
  email: '',
  isSubmitting: false,
  error: null
};

function reducer(state, action) {
  switch (action.type) {
    case 'fieldChanged':
      return {
        ...state,
        [action.field]: action.value,
        error: null
      };
    case 'submitStarted':
      return { ...state, isSubmitting: true, error: null };
    case 'submitFailed':
      return { ...state, isSubmitting: false, error: action.message };
    default:
      return state;
  }
}
```

The component can dispatch different actions without placing every state update inside event handlers.

```jsx
dispatch({
  type: 'fieldChanged',
  field: 'name',
  value: event.target.value
});
```

---

## Todo List Example
This example uses actions to add, toggle, and remove todos.

```jsx
import { useReducer } from 'react';

const initialState = [
  { id: 1, text: 'Learn React', completed: false }
];

function todoReducer(todos, action) {
  switch (action.type) {
    case 'added':
      return [
        ...todos,
        {
          id: action.id,
          text: action.text,
          completed: false
        }
      ];
    case 'toggled':
      return todos.map((todo) =>
        todo.id === action.id
          ? { ...todo, completed: !todo.completed }
          : todo
      );
    case 'deleted':
      return todos.filter((todo) => todo.id !== action.id);
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function TodoApp() {
  const [todos, dispatch] = useReducer(todoReducer, initialState);

  const addTodo = () => {
    dispatch({
      type: 'added',
      id: Date.now(),
      text: 'Practice useReducer'
    });
  };

  return (
    <div>
      <button onClick={addTodo}>Add Todo</button>
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <span>
              {todo.completed ? 'Done: ' : ''}
              {todo.text}
            </span>
            <button onClick={() => dispatch({ type: 'toggled', id: todo.id })}>
              Toggle
            </button>
            <button onClick={() => dispatch({ type: 'deleted', id: todo.id })}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Immutability in Reducers
Reducers must not mutate the existing state directly. Always return a new object or array.

### Incorrect
```jsx
state.count += 1;
return state;
```

### Correct
```jsx
return {
  ...state,
  count: state.count + 1
};
```

### Array update example
```jsx
return state.map((item) =>
  item.id === action.id ? { ...item, completed: true } : item
);
```

Immutable updates help React detect changes and keep state updates predictable.

---

## useReducer with Lazy Initialization
The third argument can initialize state when the initial state needs processing.

```jsx
function createInitialState(initialCount) {
  return { count: initialCount * 2 };
}

const [state, dispatch] = useReducer(
  reducer,
  5,
  createInitialState
);
```

`createInitialState` runs during initialization instead of on every render.

---

## useState vs useReducer
| useState | useReducer |
| --- | --- |
| Best for simple state | Best for complex state logic |
| Updates happen with setter functions | Updates happen by dispatching actions |
| Logic can be spread across handlers | Update logic is centralized in a reducer |
| Easy for one or two values | Useful for related values and many transitions |

### Use `useState` when
- The state is simple.
- There are only a few update cases.
- The update logic is easy to understand.

### Use `useReducer` when
- State has multiple related fields.
- Many actions update the same state.
- You want to test state transitions independently.
- Components need clear, named actions.

---

## Important Rules
- Call `useReducer` only at the top level of a component or custom Hook.
- Do not call hooks inside loops, conditions, or nested functions.
- A reducer should be a pure function.
- Do not perform API calls or other side effects inside a reducer.
- Return the current state for unsupported actions or throw an error during development.
- Use descriptive action types such as `todoAdded` or `requestFailed`.
- Do not mutate state directly.

---

## Summary
- `useReducer` manages state through a reducer and dispatched actions.
- The reducer receives the current state and returns the next state.
- It is useful for complex state and multiple related updates.
- Actions make state changes clear and predictable.
- Reducers must return new state without mutating the old state.
