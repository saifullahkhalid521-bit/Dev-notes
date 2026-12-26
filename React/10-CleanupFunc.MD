# Cleanup Function

## Cleanup Function kya hai?

* Imagine karo tumne React component mein ek timer start kiya:

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Hello!");
  }, 1000);
}, []);
```

* Ab problem ye hai:

Agar component screen se remove ho gaya, toh timer automatically stop nahi hota. Woh background mein chalta reh sakta hai.

Isliye humein us timer ko stop karna padta hai.

Isi process ko Cleanup kehte hain.

### Simple definition

* Cleanup function ek function hai jo useEffect ke setup se create kiye gaye resources ko clean ya stop karta hai.

Examples
1. Timer stop karna.
2. Event listener remove karna.
3. Subscription unsubscribe karna.


* Agar component unmount ho jata hai aur cleanup nahi likha, toh setInterval() background mein chalta reh sakta hai.

**Isse:**
1. Unnecessary background operations hote rahenge.
2. Memory aur system resources waste ho sakte hain.
3. Repeated callbacks execute hote rahenge.


## Cleanup Function ki zarurat kyun hoti hai?

React component ke andar kuch operations background mein chalte rehte hain, jaise:
1. setInterval() – Repeated timer.
2. setTimeout() – Delayed execution.
3. addEventListener() – Event listener.
4. Subscriptions – External updates receive karna.

Agar component unmount ho jaye aur ye operations stop na hon, toh unnecessary background work ho sakta hai.

```jsx
import { useEffect } from "react";

export function Timer() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log("Timer Running...");
    }, 1000);
  }, []);

  return <h2>Timer Started</h2>;
}

// Problem:

// Agar Timer component screen se remove ho jata hai, toh interval phir bhi chalta rahega.

// With Cleanup
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Timer Running...");
  }, 1000);

  return () => {
    clearInterval(timer);
  };
}, []);
```
**Yahan:**
* setInterval() timer start karta hai.
* clearInterval(timer) timer stop karta hai.
* return () => {} cleanup function define karta hai.

------------------------------------------------------------

* Remember this lifecycle
1. Component mount hota hai.
2. Effect execute hota hai.
3. Timer start hota hai.
4. Component unmount hota hai.
5. Cleanup function timer stop karta hai.