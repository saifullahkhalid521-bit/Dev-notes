# React State & `useState` --- Quick Learning Notes

> **Phase 2 · React · Week 10**
>
> These notes explain what state is, how `useState` works, how state
> updates the UI, and how to practise it.

## 1. What is State in React?

**State is data that a React component remembers and manages.** When
state changes, React updates the component's UI so that it reflects the
latest value.

Think of state as a component's memory.

For example, a component may need to remember:

-   The current number in a counter.
-   The list of tasks in a todo app.
-   The name typed into a form.
-   The number of products in a shopping cart.
-   Whether dark mode is enabled.

These values can change while someone uses the application, so they are
good examples of state.

### Simple counter example

Imagine a counter that starts at `0`:

1.  The user clicks **Increase**.
2.  The number changes to `1`.
3.  The user clicks **Increase** again.
4.  The number changes to `2`.

React needs a way to remember the current number and update the screen
when it changes. We use state for this.

## 2. What is `useState`?

`useState` is a **React Hook** that lets a functional component create
and manage state.

A Hook is a special React function that lets a component use React
features.

First, import it:

``` jsx
import { useState } from "react";
```

Then create a state variable:

``` jsx
const [count, setCount] = useState(0);
```

### Understand each part

  Part            Meaning
  --------------- ------------------------------------------------------
  `useState(0)`   Creates state with an initial value of `0`.
  `count`         The current state value.
  `setCount`      The function used to request an update to the state.

The names `count` and `setCount` are chosen by the developer. A common
naming pattern is `value` and `setValue`.

The value passed to `useState` is the **initial state**. React uses it
when the component is first created; it does not reset the state to that
value on every re-render.

## 3. Build a Counter App

Here is a complete basic counter component:

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Counter: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrease
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

### Understand the code step by step

**Step 1 --- Import `useState`**

``` jsx
import { useState } from "react";
```

This makes the Hook available in this file.

**Step 2 --- Create state**

``` jsx
const [count, setCount] = useState(0);
```

-   `count` holds the current number.
-   `setCount` is used to update it.
-   `0` is the initial value.

**Step 3 --- Display the state**

``` jsx
<h1>Counter: {count}</h1>
```

Curly braces `{}` let us place a JavaScript expression inside JSX. React
displays the current value of `count`.

**Step 4 --- Update the state**

``` jsx
<button onClick={() => setCount(count + 1)}>
  Increase
</button>
```

When the button is clicked, the event handler calls `setCount` with the
next value.

The arrow function is important: it makes the update happen when the
click occurs, rather than immediately while React is rendering the
component.

## 4. What is Re-rendering?

**Re-rendering means React runs a component again to work out what its
UI should look like with the latest props and state.**

For a state update, the basic flow is:

1.  The component renders with `count` equal to `0`.
2.  The user clicks **Increase**.
3.  The event handler calls `setCount(1)`.
4.  React schedules a re-render.
5.  React runs the component again with the updated state.
6.  The heading now displays `1`.

A state update does not mean the browser reloads the whole page. React
updates the UI as needed.

### State update flow

``` text
User clicks a button
        |
        v
Event handler runs
        |
        v
State setter is called
        |
        v
React schedules a re-render
        |
        v
Component runs with updated state
        |
        v
UI reflects the new value
```

## 5. Why not use a normal JavaScript variable?

Consider this component:

``` jsx
function Counter() {
  let count = 0;

  function increase() {
    count = count + 1;
  }

  return (
    <>
      <h1>{count}</h1>
      <button onClick={increase}>Increase</button>
    </>
  );
}
```

Clicking the button changes the local variable, but changing an ordinary
variable **does not tell React to re-render**. Also, when React runs the
component again, the local variable is created again and starts at `0`.

That is why a normal variable is not suitable for data that a component
needs to remember between renders and display when it changes.

With state:

``` jsx
const [count, setCount] = useState(0);
```

React remembers the state between renders, and calling `setCount`
requests an update.

**Remember:** Changing a normal variable is not the same as updating
React state.

## 6. `useState` can store different types of data

State is not limited to numbers. It can hold any kind of JavaScript
value.

``` jsx
// Number
const [age, setAge] = useState(22);

// String
const [name, setName] = useState("Saifullah");

// Boolean
const [isLoggedIn, setIsLoggedIn] = useState(false);

// Array
const [tasks, setTasks] = useState([]);

// Object
const [user, setUser] = useState({
  name: "Saifullah",
  role: "Developer"
});
```

Examples of where these might be used:

  State type   Possible use
  ------------ -------------------------------------
  Number       Counter, quantity, score
  String       Name, search text, form input
  Boolean      Menu open/closed, logged in/out
  Array        Todo tasks, products, notifications
  Object       User details, form data, settings

When updating arrays or objects in state, create a new array or object
instead of changing the existing one directly. For example:

``` jsx
setUser({
  ...user,
  role: "Full-Stack Developer"
});
```

This copies the existing properties and replaces `role` in the new
object.

## 7. Important rule: use the setter to update state

Do not directly assign a new value to the state variable.

**Incorrect:**

``` jsx
count = count + 1;
```

**Correct:**

``` jsx
setCount(count + 1);
```

The setter tells React that the state should be updated. Direct
assignment does not do that.

### Functional state updater

You can also write:

``` jsx
setCount(prevCount => prevCount + 1);
```

Here, `prevCount` is the previous state value supplied by React.

Use this form when the next state depends on the previous state. It is
especially useful when several updates may be queued together.

For example, to increase the count three times in one event:

``` jsx
setCount(prev => prev + 1);
setCount(prev => prev + 1);
setCount(prev => prev + 1);
```

This applies three updates based on the previous queued value.

By contrast, writing `setCount(count + 1)` three times in the same event
usually requests the same next value three times, because each
expression reads the same render's `count`.

## 8. Common beginner mistakes

### Mistake 1 --- Forgetting to import the Hook

``` jsx
import { useState } from "react";
```

Make sure `useState` is imported from React when using this import
style.

### Mistake 2 --- Calling the setter immediately in `onClick`

**Incorrect:**

``` jsx
<button onClick={setCount(count + 1)}>Increase</button>
```

This calls the setter while rendering.

**Correct:**

``` jsx
<button onClick={() => setCount(count + 1)}>
  Increase
</button>
```

The function runs after the click.

### Mistake 3 --- Directly changing state

Do not use `count = count + 1`. Use `setCount`.

### Mistake 4 --- Expecting state to change immediately

A setter requests a state update. The current `count` variable does not
change inside the already-running event handler. React applies the
update for a later render.

## 9. Quick revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What is state?                      Data a component remembers and
                                      manages.

  What is `useState`?                 A Hook used to add state to a
                                      functional component.

  What does `count` represent?        The current state value for that
                                      render.

  What does `setCount` do?            Requests an update to the state.

  What is the initial value?          The value passed to `useState`,
                                      such as `0`.

  What is re-rendering?               React runs the component again to
                                      calculate the updated UI.

  Why not use a normal variable?      Changing it does not trigger a
                                      React re-render, and it does not
                                      persist as component state.

  When should I use a functional      When the next state depends on the
  updater?                            previous state.
  -----------------------------------------------------------------------

### The three most important things to remember

1.  **State** is a component's memory for data that can change.
2.  **`useState`** creates state and gives you the current value plus a
    setter function.
3.  **Calling the setter** requests a re-render so the UI can show the
    updated state.


## Updater Function (Callback)
Jab tumhe state ki latest (sabse nayi) value chahiye (jaise loop mein ya multiple updates mein), toh tum setCount ke andar ek function pass karte ho:

```jsx
setCount(prevCount => prevCount + 1);
```
Yahan prevCount hamesha state ki sabse latest value hoti hai. Isse React ko pata chalta hai ki purani value ke upar naya update karna hai.

### Example
```jsx
import { useState } from "react";

export function BuggyCounter() {
  const [count, setCount] = useState(0);

  function handleTripleClick() {
    // Humne 3 baar state badhane ki koshish ki
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={handleTripleClick}>Add 3 Points</button>
    </div>
  );
}

```
### Exapmle with condition 
```jsx
export function ShoppingCart () {
  const [cartCount , setCartCount] = useState(0);
  function threePluse () {
    setCartCount(prevCart => prevCart + 1)
    setCartCount(prevCart => prevCart + 1)
    setCartCount(prevCart => prevCart + 1)
  }
  function twoMsn () {
    setCartCount (prevCart => (prevCart > 0 ? prevCart -1 : 0))
    setCartCount (prevCart => (prevCart > 0 ? prevCart -1 : 0))
  }
    return (
      <div>
        <h2>Cart item: {cartCount}</h2>
        <button onClick={threePluse}>Add 3 items</button>

        <button onClick={twoMsn} >Remove 2 items</button>
      </div>
    )
}
```