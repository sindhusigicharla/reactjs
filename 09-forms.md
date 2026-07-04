# 9. Forms

## What are Forms in React?
Forms are used to collect user input such as names, emails, passwords, opinions, and preferences.

In React, forms are built using form elements like input, textarea, select, checkbox, and radio buttons.

React provides two main ways to handle form data:
- Controlled Components
- Uncontrolled Components

---

## Controlled Components
A controlled component is a form element whose value is controlled by React state.

### Example
```jsx
import { useState } from 'react';

function NameForm() {
  const [name, setName] = useState('');

  return (
    <form>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <p>Your name is: {name}</p>
    </form>
  );
}
```

### Explanation
- The input value comes from the `name` state.
- Every time the user types, the state updates.
- React fully controls the input value.

### Advantages
- Easy to validate
- Easy to reset
- Good for dynamic forms

---

## Uncontrolled Components
An uncontrolled component stores its value in the DOM instead of React state.

### Example
```jsx
function NameForm() {
  const inputRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" ref={inputRef} />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Explanation
- The form element is not directly controlled by React state.
- We use `ref` to access the value when needed.

### Advantages
- Simpler for basic forms
- Useful for integrating with non-React code

---

## Multiple Inputs
When a form has many fields, we can manage multiple inputs using one state object.

### Example
```jsx
import { useState } from 'react';

function SignupForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: ''
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  return (
    <form>
      <input name="name" value={formData.name} onChange={handleChange} />
      <input name="email" value={formData.email} onChange={handleChange} />
      <input name="password" value={formData.password} onChange={handleChange} />
    </form>
  );
}
```

### Explanation
- One state object stores all form values.
- Each input uses the same `handleChange` function.
- The `name` attribute helps identify which field changed.

---

## Validation
Validation ensures that form data is correct before submission.

### Example
```jsx
import { useState } from 'react';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();

    if (!email.includes('@')) {
      setError('Please enter a valid email');
    } else {
      setError('');
      alert('Form submitted');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      {error && <p style={{ color: 'red' }}>{error}</p>}
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Types of validation
- Required field validation
- Email validation
- Password length validation
- Custom rules

---

## Radio Buttons
Radio buttons allow users to select one option out of many.

### Example
```jsx
import { useState } from 'react';

function GenderForm() {
  const [gender, setGender] = useState('');

  return (
    <form>
      <label>
        <input
          type="radio"
          value="male"
          checked={gender === 'male'}
          onChange={(e) => setGender(e.target.value)}
        />
        Male
      </label>

      <label>
        <input
          type="radio"
          value="female"
          checked={gender === 'female'}
          onChange={(e) => setGender(e.target.value)}
        />
        Female
      </label>

      <p>Selected: {gender}</p>
    </form>
  );
}
```

### Explanation
- Only one radio option can be selected at a time.
- `checked` is used to determine whether the option is selected.

---

## Checkbox
Checkboxes allow users to select one or more options.

### Example
```jsx
import { useState } from 'react';

function HobbyForm() {
  const [isStudent, setIsStudent] = useState(false);

  return (
    <form>
      <label>
        <input
          type="checkbox"
          checked={isStudent}
          onChange={(e) => setIsStudent(e.target.checked)}
        />
        I am a student
      </label>

      <p>{isStudent ? 'Student selected' : 'Not selected'}</p>
    </form>
  );
}
```

### Explanation
- `checked` holds the current boolean state.
- `e.target.checked` gives the checkbox state.

---

## Select
A select box allows the user to choose one option from a dropdown list.

### Example
```jsx
import { useState } from 'react';

function CourseForm() {
  const [course, setCourse] = useState('React');

  return (
    <form>
      <select value={course} onChange={(e) => setCourse(e.target.value)}>
        <option value="React">React</option>
        <option value="JavaScript">JavaScript</option>
        <option value="Node">Node</option>
      </select>

      <p>Selected course: {course}</p>
    </form>
  );
}
```

### Explanation
- `value` controls the selected option.
- `onChange` updates the selected value.

---

## More Examples for Students

### Example 1: Text area input
```jsx
import { useState } from 'react';

function FeedbackForm() {
  const [message, setMessage] = useState('');

  return (
    <textarea value={message} onChange={(e) => setMessage(e.target.value)} />
  );
}
```

### Example 2: Form with multiple checkboxes
```jsx
import { useState } from 'react';

function SkillsForm() {
  const [skills, setSkills] = useState([]);

  const handleChange = (e) => {
    const value = e.target.value;
    if (e.target.checked) {
      setSkills([...skills, value]);
    } else {
      setSkills(skills.filter((item) => item !== value));
    }
  };

  return (
    <form>
      <label><input type="checkbox" value="React" onChange={handleChange} /> React</label>
      <label><input type="checkbox" value="Node" onChange={handleChange} /> Node</label>
      <p>Selected: {skills.join(', ')}</p>
    </form>
  );
}
```

---

## Exercises

### 1. Registration Form
Create a registration form with name, email, password, and submit button.

```jsx
import { useState } from 'react';

function RegistrationForm() {
  const [formData, setFormData] = useState({ name: '', email: '', password: '' });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    alert('Registration Submitted');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" placeholder="Name" value={formData.name} onChange={handleChange} />
      <input name="email" placeholder="Email" value={formData.email} onChange={handleChange} />
      <input name="password" placeholder="Password" type="password" value={formData.password} onChange={handleChange} />
      <button type="submit">Register</button>
    </form>
  );
}
```

### 2. Feedback Form
Create a feedback form with a text area and submit button.

```jsx
import { useState } from 'react';

function FeedbackForm() {
  const [feedback, setFeedback] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    alert('Feedback Submitted');
  };

  return (
    <form onSubmit={handleSubmit}>
      <textarea value={feedback} onChange={(e) => setFeedback(e.target.value)} />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### 3. Login Page
Create a login page with email and password fields.

```jsx
import { useState } from 'react';

function LoginPage() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    alert('Login Successful');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} />
      <input type="password" placeholder="Password" value={password} onChange={(e) => setPassword(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
}
```

---

## Summary
Forms are a key part of React applications. Controlled components are the most common approach because they keep form data in React state. You can use forms for text inputs, validation, radio buttons, checkboxes, and select dropdowns.
