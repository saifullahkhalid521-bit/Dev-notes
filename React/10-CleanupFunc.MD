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


## return () => {} Syntax

Sabse pehle ye basic structure:
```jsx
 useEffect(() => {

  // Setup code

  return () => {
    // Cleanup code
  };

}, []);
```
isme 2 functions hain:

1. Setup function: useEffect ke andar wala function. Ye effect start karta hai.
2. Cleanup function: return ke andar wala function. Ye effect se create kiye resources ko clean karta hai.

### Example Code
```jsx
import { useEffect } from "react";

export function Timer() {

  useEffect(() => {

    console.log("Timer Started");

    const timer = setInterval(() => {
      console.log("Hello React!");
    }, 1000);

    return () => {
      console.log("Timer Stopped");
      clearInterval(timer);
    };

  }, []);

  return <h2>Timer Component</h2>;
}
```

**Execution flow**

1. Component Mount
   Timer Component screen par aata hai.

2. Setup Function
   Timer Started console mein print hota hai.

3. setInterval()
   Har second Hello React! print hota hai.

4. Component Unmount   
   Component screen se remove hota hai.

5. Cleanup Function   
   clearInterval(timer) timer stop kar deta hai.

Ek important rule
Cleanup function sirf component unmount hone par nahi chalta.

Agar dependencies change hoti hain, toh React:
1. Previous effect ka cleanup chalata hai.
2. New effect setup chalata hai.

### Example:
```jsx
useEffect(() => {
  console.log("Effect Started:", count);

  return () => {
    console.log("Cleanup:", count);
  };
}, [count]);
```

Agar count 0 se 1 hota hai:
Effect Started: 0
Cleanup: 0
Effect Started: 1


Note: Development Strict Mode mein React initial setup ke baad extra cleanup aur setup bhi run kar sakta hai.



Agar count ki initial value 0 hai aur dependency [count] hai, toh:
- Component mount hota hai.
- Count 0 se 1 hota hai.
- Count 1 se 2 hota hai.
- Component unmount hota hai.
Setup aur Cleanup kis order mein execute honge?


* Correct execution sequence:
Action	                       ||Console output
Component mount (count = 0)	   ||Setup: 0
Count 0 → 1	                   ||Cleanup: 0
New count = 1	                 ||Setup: 1
Count 1 → 2	                   ||Cleanup: 1
New count = 2	                 ||Setup: 2
Component unmount	             ||Cleanup: 2


## Component Unmounting 

Is part mein hum Parent aur Child components ke through practically samjhenge:

* Component mount kab hota hai?
* Component unmount kab hota hai?
* Unmount hone par cleanup kaise execute hota hai?
* Timer ko cleanup se kaise stop karte hain?

**Unmounting ka matlab hai React component ka UI se remove ho jana**

```jsx
import { useState } from "react";

function Parent() {
  const [show, setShow] = useState(true);

  return (
    <div>
      <button onClick={() => setShow(!show)}>
        Toggle Child
      </button>

      {show && <Child />}
    </div>
  );
}

function Child() {
  return <h2>Hello from Child!</h2>;
}
```
**What's happening here**
1. Initial render (show === true): Child mounts—React creates its DOM node (<h2>Hello from Child!</h2>) and runs any mount effects inside Child.

2. First click (show becomes false): Child unmounts—React removes <h2> from the DOM and runs any cleanup functions inside Child.

3. Second click (show becomes true): Child mounts fresh again—any internal useState inside Child starts over from its initial value.

#### Complete example with timer

```jsx
import { useState, useEffect } from "react";

function Parent() {
  const [show, setShow] = useState(true);

  return (
    <div>
      <button onClick={() => setShow(!show)}>
        Toggle Child
      </button>

      {show && <Child />}
    </div>
  );
}

function Child() {
  useEffect(() => {
    console.log("Child Mounted");

    const timer = setInterval(() => {
      console.log("Timer Running");
    } , 1000);

    return () => {
      console.log("Child Unmounted - Cleanup Executed");
      clearInterval(timer);
    };
  }, []);

  return <h2>Hello from Child!</h2>;
}
```

## Event Listeners & Cleanup

* React component mein Event Listeners ko kaise add aur remove karte hain.

### Event Listener kya hota hai?
* JavaScript mein addEventListener() kisi event ko listen karne ke liye use hota hai.

**Example:**
```js
window.addEventListener("resize", () => {
  console.log("Window Resized!");
});
```

* Jab browser window ka size change hoga, callback execute hoga.

Common events:
- click
- resize
- scroll
- keydown
- mousemove

### Problem without Cleanup

Imagine karo tumne React component mein window ka resize event listener add kiya.

```jsx
useEffect(() => {
  window.addEventListener("resize", () => {
    console.log("Window Resized!");
  });
}, []);
```

**Problem:** Component unmount hone ke baad bhi listener active reh sakta hai.

* Isliye humein removeEventListener() use karna padta hai.

### Cleanup with removeEventListener()

```jsx
import { useEffect } from "react";

export function ResizeTracker() {

  useEffect(() => {

    function handleResize() {
      console.log("Window Resized!");
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };

  }, []);

  return <h2>Resize Tracker Active</h2>;
}
```
 
**Execution flow**
1. Component mount hota hai.
2. addEventListener() listener attach karta hai.
3. Window resize hone par handleResize() execute hota hai.
4. Component unmount hota hai.
5. removeEventListener() listener remove karta hai.

### Import Rule

* removeEventListener() mein wahi function reference dena zaroori hai * * jo addEventListener() mein diya tha.
 
**Wrong:**
```jsx
window.addEventListener("resize", () => {
  console.log("Resize");
});

window.removeEventListener("resize", () => {
  console.log("Resize");
});
```

* Dono arrow functions alag references hain, isliye listener remove nahi hoga.
 
**Correct:**
```jsx
function handleResize() {
  console.log("Resize");
}

window.addEventListener("resize", handleResize);

window.removeEventListener("resize", handleResize);
```