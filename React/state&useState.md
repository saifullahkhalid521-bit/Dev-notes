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

