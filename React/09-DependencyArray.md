# Dependency Arrays (Deep Dive)

## Dependency array actually karti kya hai?

* Dependency array React ko batati hai ki effect ko dobara kab execute karna hai.

```jsx
useEffect(() => {
  console.log("Count changed:", count);
}, [count]);
```

Yahan React count ki previous value aur new value compare karta hai.

- Same value → Effect dobara execute nahi hoga.

- Different value → Effect dobara execute hoga.

React dependencies ko Object.is() ke through compare karta hai.

## Understanding with practical examples

1. Example Same value update
```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Effect executed");
  }, [count]);

  return (
    <button onClick={() => setCount(0)}>
      Set Zero
    </button>
  );
}
```
* Question: Agar count already 0 hai aur hum button click karte hain, toh kya effect dobara execute hoga?

* Answer: Nahi, kyunki state ki value change nahi hui.

2. Multiple dependencies
```jsx
useEffect(() => {
  console.log(name, age);
}, [name, age]);
```

Suppose:
- Name = Saif
- Age = 22
Ab agar sirf age change hokar 23 hoti hai, toh effect execute hoga.

Agar sirf name change hota hai, tab bhi effect execute hoga.

Important: Array mein di gayi kisi bhi dependency ke change hone par effect dobara


## Common mistakes

1. Mistake — Dependency bhool jaana
```jsx
useEffect(() => {
  console.log(count);
}, []);

Yahan count effect ke andar use ho raha hai, lekin dependency array empty hai.

Iska result: effect initial render ke baad hi chalega aur baad ke renders mein updated count nahi dekhega.

Correct approach:
useEffect(() => {
  console.log(count);
}, [count]);
```

2. Mistake - Unnecessary dependencies

```jsx
useEffect(() => {
  console.log("Hello");
}, [count, name, age]);
```

Agar effect ko kisi state ki zarurat hi nahi hai, toh unnecessary dependencies add karne ka fayda nahi.

Dependencies woh reactive values honi chahiye jo effect ke andar use hoti hain.


3. Mistake — Dependency array ko condition samajhna

```jsx
useEffect(() => {
  if (count > 5) {
    console.log("Count is greater than 5");
  }
}, [count]);
```

Yahan effect har baar count change hone par execute hoga, sirf jab count 5 se greater ho tab nahi.

Condition aur dependency array dono alag cheezein hain.

## Object.is() in JavaScript & React

### 1. What is Object.is()?

`Object.is()` is a JavaScript method used to compare two values and determine whether they are the same.

**Syntax:**

```js
Object.is(value1, value2);
```

It returns:
- `true` – If both values are the same according to Object.is comparison.
- `false` – If both values are different.

## 2. Basic Examples

```js
console.log(Object.is(10, 10));           // true
console.log(Object.is("Hello", "Hello")); // true
console.log(Object.is(true, true));       // true

console.log(Object.is(10, 20));           // false
console.log(Object.is("Hello", "World")); // false
```

### 3. Rules of Object.is()

#### Rule 1: Primitive Values

Primitive values are compared by value.

```js
Object.is(100, 100);       // true
Object.is("Saif", "Saif"); // true
Object.is(false, true);    // false
```

#### Rule 2: Objects and Arrays

Objects and arrays are compared by reference, not by their contents.

```js
Object.is({}, {}); // false
Object.is([], []); // false
```

Why?

Because every new object or array creates a different reference.

#### Rule 3: Same Reference

If two variables point to the same object, the result is true.

```js
const user = { name: "Saif" };
const newUser = user;

console.log(Object.is(user, newUser)); // true
```

Both variables point to the same object in memory.

#### Rule 4: Same Data, Different Reference

Even if two objects contain the same data, their references can be different.

```js
const user1 = { name: "Saif" };
const user2 = { name: "Saif" };

console.log(Object.is(user1, user2)); // false
```

### 4. Object.is() in React

React uses `Object.is()` comparison when checking state updates and Effect dependencies.

#### Example: Primitive State

```jsx
const [count, setCount] = useState(10);

useEffect(() => {
  console.log("Count changed:", count);
}, [count]);
```

| State Update | Object.is() | Effect |
|---|---|---|
| Initial value: 10 | — | Runs |
| 10 → 20 | false | Runs |
| 20 → 20 | true | Doesn't run again |
| 20 → 30 | false | Runs |

#### Example: Object State

```jsx
const [user, setUser] = useState({
  name: "Saif"
});

useEffect(() => {
  console.log("User changed:", user);
}, [user]);
```

**Same Reference:**

```jsx
const newUser = user;
setUser(newUser);
```

- Same object reference.
- `Object.is(user, newUser)` returns true.
- React can skip the state update.
- Effect doesn't run again.

**New Reference:**

```jsx
const newUser = { name: "Saif" };
setUser(newUser);
```

- Different object reference.
- `Object.is(user, newUser)` returns false.
- React accepts the state update.
- Effect runs again after the render commits.

### 5. Important React Rules

1. React compares Effect dependencies using `Object.is()`.
2. Primitive values are compared by value.
3. Objects and arrays are compared by reference.
4. Same dependency value means the Effect doesn't run again because of that dependency.
5. A new object reference can trigger an Effect even when its contents are identical.
6. Never directly mutate React state objects or arrays.
7. Use a new object or array when updating state.

### 6. Quick Revision

| Comparison | Result |
|---|---|
| `Object.is(10, 10)` | true |
| `Object.is("Hello", "Hello")` | true |
| `Object.is([], [])` | false |
| `Object.is({}, {})` | false |
| `const a = {}; const b = a; Object.is(a, b)` | true |

### Golden Rule

**Same primitive value = true.**

**Same object reference = true.**

**Different object references = false, even if the data is identical.**

---

**Topic:** JavaScript Fundamentals + React useEffect  
**Week:** 11 – Side Effects and Data Fetching


**Object.is()**
#### Example
```jsx
import { useState, useEffect } from "react";

export function UserTracker() {
  const [user, setUser] = useState({
    name: "Saif"
  });

  useEffect(() => {
    console.log("User object changed:", user);
  }, [user]);

  function sameReference() {
    const newUser = user;

    console.log(Object.is(user, newUser)); // true
    setUser(newUser);
  }

  function newReference() {
    const newUser = { name: "Saif" };

    console.log(Object.is(user, newUser)); // false
    setUser(newUser);
  }

  return (
    <div>
      <h2>{user.name}</h2>

      <button onClick={sameReference}>
        Same Reference
      </button>

      <button onClick={newReference}>
        New Reference
      </button>
    </div>
  );
}
```