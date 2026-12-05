# Form Handling

* Some HTML form tags
```HTML
HTML Element	Purpose
<form>	Form container
<label>	Input ka name/description
<input>	User se data lena
<textarea>	Multiple-line text
<select>	Dropdown selection
<option>	Dropdown ka option
<button>	Action perform karna
```

## Why do we use State in Form Handling?
State component ka memory system hai.

User name input mein Saifullah type karta hai.

React ko ye value remember karni hai, taaki hum:
- Screen par display kar sakein.
- Input ko update kar sakein.
- Submit hone par data access kar sakein.
- Validation perform kar sakein.
Iske liye hum useState use karenge.

```jsx
import { useState } from "react";

function MyForm() {

  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />

      <h2>Your Name: {name}</h2>
    </div>
  );
}
```

## Understanding the important syntax

This is one of the most important lines in React Form Handling:
```jsx
<input
  type="text"
  value={name}
  onChange={(e) => setName(e.target.value)}
/>

C. onChange
onChange={(e) => setName(e.target.value)}
onChange is an event handler that runs when the user changes the input.

Syntax	        Meaning
onChange	      Detects changes in the input
e	              Event object
e.target	      The input element that triggered the event
e.target.value	The current value inside that input
setName()	      Updates React state

some common inputs 
<input type="text" />
<input type="email" />
<input type="password" />
<input type="number" />
<input type="date" />
<input type="checkbox" />
```

## What are Controlled Components?
* A Controlled Component is a form input whose value is controlled by React State. In simple words:
React State decides what value should appear inside the input.
```jsx
const [name, setName] = useState("");

<input
  type="text"
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```
In a real React component, this is exactly what happens through value and onChange.

Remember: Controlled Component = Input + State + onChange.