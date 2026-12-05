# Form Handling

## Topics
1. what is Form handling
2. Understanding the important syntax 
3. What are Controlled Components
4. Handling Multiple Form Inputs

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


## Handling Multiple Form Inputs
Imagine you have three input fields:
- Name
- Email
- Age
Do we need three different state variables?

Yes, we can use three different states:
```jsx
const [name, setName] = useState("");
const [email, setEmail] = useState("");
const [age, setAge] = useState("");

<input
  type="text"
  value={name}
  onChange={(e) => setName(e.target.value)}
/>

<input
  type="email"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>

<input
  type="number"
  value={age}
  onChange={(e) => setAge(e.target.value)}
/>
```
Notice that we're using the same syntax for every input.
Only the state variable and setter function change.


### Another approach: Store all form data in one object
When forms become bigger, we can keep all the form values inside one state object.
```jsx
const [formData, setFormData] = useState({
  name: "",
  email: "",
  age: ""
});

// Now how do we update individual fields?
// We use the spread operator:

onChange={(e) =>
  setFormData({
    ...formData,
    name: e.target.value
  })
}

// ...formData copies the existing properties.

// name: e.target.value updates the name property.

// setFormData() stores the new object in state.


// For example, if the previous object was:
{
  name: "",
  email: "test@gmail.com",
  age: "22"
}


// After entering Saifullah in the name field:
{
  name: "Saifullah",
  email: "test@gmail.com",
  age: "22"
}


// The other fields remain unchanged.
// A better reusable approach
// Instead of writing separate update logic for every field, we can use the input's name attribute.
```

### A better reusable approach

* Instead of writing separate update logic for every field, we can use the input's name attribute.
```jsx
function handleChange(e) {
  const { name, value } = e.target;

  setFormData(prevData => ({
    ...prevData,
    [name]: value
  }));
}

// Then use the same function for all inputs:

<input
  type="text"
  name="name"
  value={formData.name}
  onChange={handleChange}
/>

<input
  type="email"
  name="email"
  value={formData.email}
  onChange={handleChange}
/>

<input
  type="number"
  name="age"
  value={formData.age}
  onChange={handleChange}
/>

// Important syntax:
[name]: value
```

This is called a computed property name.

It means JavaScript will use the value stored in the name variable as the object's property name.

For example, if name contains "email", JavaScript updates the email property.

This pattern is very useful in real React forms.