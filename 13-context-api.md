# 13. Context API

## What is Context API?
The Context API in React is a way to share data across components without passing props manually through every level.

This is especially useful when many components need the same data, such as:
- user authentication status
- theme (dark/light)
- language preference
- cart information

Without Context API, developers often use prop drilling, which can make code messy and hard to maintain.

---

## Why Context?
Context is used to avoid prop drilling.

### Prop drilling example
```jsx
function App() {
  return <Parent user="Asha" />;
}

function Parent({ user }) {
  return <Child user={user} />;
}

function Child({ user }) {
  return <GrandChild user={user} />;
}

function GrandChild({ user }) {
  return <h2>{user}</h2>;
}
```

### Problem
If many components need the same data, passing it through every component becomes repetitive and hard to manage.

### Solution: Context
With Context API, you can provide data once and use it anywhere in the component tree.

---

## createContext
`createContext` creates a Context object that can hold shared data.

### Example
```jsx
import { createContext } from 'react';

const ThemeContext = createContext();
```

### Explanation
- This creates a context object.
- Components can read or provide data through this context.

---

## Provider
The `Provider` component makes the data available to all child components inside the tree.

### Example
```jsx
import { createContext, useState } from 'react';

const ThemeContext = createContext();

function App() {
  const [darkMode, setDarkMode] = useState(false);

  return (
    <ThemeContext.Provider value={{ darkMode, setDarkMode }}>
      <Home />
    </ThemeContext.Provider>
  );
}
```

### Explanation
- The `value` prop contains the data to be shared.
- Any component inside the provider can access it.

---

## useContext
`useContext` allows a component to consume the context value.

### Example
```jsx
import { useContext } from 'react';

function ThemeButton() {
  const { darkMode, setDarkMode } = useContext(ThemeContext);

  return (
    <button onClick={() => setDarkMode(!darkMode)}>
      {darkMode ? 'Light Mode' : 'Dark Mode'}
    </button>
  );
}
```

### Explanation
- `useContext` reads the current context value.
- Components can use the shared data directly without prop drilling.

---

## More Examples for Students

### Example 1: Theme Switch
```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

function App() {
  const [darkMode, setDarkMode] = useState(false);

  return (
    <ThemeContext.Provider value={{ darkMode, setDarkMode }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  return <ThemeButton />;
}

function ThemeButton() {
  const { darkMode, setDarkMode } = useContext(ThemeContext);

  return (
    <button onClick={() => setDarkMode(!darkMode)}>
      {darkMode ? 'Switch to Light' : 'Switch to Dark'}
    </button>
  );
}
```

### Example 2: User Login
```jsx
import { createContext, useContext, useState } from 'react';

const UserContext = createContext();

function App() {
  const [user, setUser] = useState(null);

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const { user } = useContext(UserContext);

  return <h2>{user ? `Hello ${user}` : 'Please log in'}</h2>;
}
```

### Example 3: Language Switch
```jsx
import { createContext, useContext, useState } from 'react';

const LanguageContext = createContext();

function App() {
  const [language, setLanguage] = useState('en');

  return (
    <LanguageContext.Provider value={{ language, setLanguage }}>
      <LanguageSwitcher />
    </LanguageContext.Provider>
  );
}

function LanguageSwitcher() {
  const { language, setLanguage } = useContext(LanguageContext);

  return (
    <button onClick={() => setLanguage(language === 'en' ? 'hi' : 'en')}>
      {language === 'en' ? 'Hindi' : 'English'}
    </button>
  );
}
```

---

## Exercises

### 1. Theme Switch
Create a theme toggle using Context API.

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

function App() {
  const [darkMode, setDarkMode] = useState(false);

  return (
    <ThemeContext.Provider value={{ darkMode, setDarkMode }}>
      <ThemeButton />
    </ThemeContext.Provider>
  );
}

function ThemeButton() {
  const { darkMode, setDarkMode } = useContext(ThemeContext);

  return (
    <button onClick={() => setDarkMode(!darkMode)}>
      {darkMode ? 'Dark Mode' : 'Light Mode'}
    </button>
  );
}
```

### 2. User Login
Create a simple login state shared across components.

```jsx
import { createContext, useContext, useState } from 'react';

const UserContext = createContext();

function App() {
  const [user, setUser] = useState('Asha');

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const { user } = useContext(UserContext);
  return <h2>{user}</h2>;
}
```

### 3. Language Switch
Create a language selection feature shared across the app.

```jsx
import { createContext, useContext, useState } from 'react';

const LanguageContext = createContext();

function App() {
  const [language, setLanguage] = useState('en');

  return (
    <LanguageContext.Provider value={{ language, setLanguage }}>
      <LanguageButton />
    </LanguageContext.Provider>
  );
}

function LanguageButton() {
  const { language, setLanguage } = useContext(LanguageContext);

  return (
    <button onClick={() => setLanguage(language === 'en' ? 'hi' : 'en')}>
      {language}
    </button>
  );
}
```

---

## Summary
The Context API is used to share data across components without passing props through every level. It is helpful for features like themes, authentication, and language settings. The main parts are `createContext`, `Provider`, and `useContext`.
