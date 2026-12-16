# Side Effect 

## Side Effect hota kya hai?

1. Sabse pehle: Side Effect hota kya hai?
Imagine karo tum ek calculator bana rahe ho.
```jsx
User ne enter kiya:
const a = 10;
const b = 20;

const result = a + b;


Output:
30
```

Calculator ne kya kiya?
- Do numbers liye.
- Unhe add kiya.
- Result return kar diya.
Bas! Is process mein kisi external cheez ko change nahi kiya.

Lekin ab imagine karo tum chahte ho ki:
* Browser ka title change ho.
* Server se users ka data aaye.
* LocalStorage mein data save ho.
* Har 1 second mein timer update ho.
* Kisi external event ko listen kiya jaye.

 Ab tumhara component sirf calculation nahi kar raha. Woh apne bahar ki kisi cheez ke saath interact kar raha hai.

 **Yahi Side Effect hai!**

Simple definition:

* A Side Effect is an operation that interacts with or changes something outside the normal React rendering process.

* Matlab React component ke normal rendering ke alawa koi external activity perform karna.

## Real-life examples of Side Effects

1. Changing document title
Browser tab ka title change karna.
document.title = "My App";

2. Fetching API data
Server se users, products ya posts ka data lena.
fetch("https://example.com/api");

3. LocalStorage
Browser mein data save karna.
localStorage.setItem("name", "Saif");

4. Timer
Har second kuch execute karna.
setInterval(() => {
  console.log("Hello");
}, 1000);

5. Event Listeners
Browser events ko listen karna.
window.addEventListener(
  "resize",
  handleResize
);

## React Rendering vs Side Effects

* React component basically UI banane ka kaam karta hai.

Example:
```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```
Yahan kya ho raha hai?
1. Component execute hota hai.
2. React count ki value read karta hai.
3. JSX return hota hai.
4. React screen par UI update karta hai.
Is process ko Rendering kehte hain.

**Ab ek difference samjho**
Rendering	Side Effect
UI calculate karna	External activity perform karna
JSX return karna	API fetch karna
State read karna	LocalStorage update karna
UI display karna	Document title change karna

## React component ke andar directly Side Effects kyun nahi karne chahiye?

Ab ek example dekho.

Suppose tumne ye code likha:

```jsx
function Counter() {

  const [count, setCount] = useState(0);

  document.title = `Count: ${count}`;

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

Ye code kaam karega!

Lekin React mein ye recommended approach nahi hai.

**Problem kya hai?**

React component render hone par uske andar ka code execute hota hai.

Jab bhi component re-render hoga, ye line dobara execute hogi:
document.title = `Count: ${count}`;


Matlab humne ek external activity ko rendering ke andar perform kar diya.

React chahta hai ki rendering predictable aur pure rahe.

Isliye side effects ko rendering se separate rakhte hain.


## Pure Function vs Side Effect

Ye JavaScript ka bhi important concept hai.
```jsx
Pure function:
function add(a, b) {
  return a + b;
}
```

Same input doge toh hamesha same output milega.

Ye kisi external value ko change nahi karta.

**Impure function:**
```jsx
let total = 0;

function addToTotal(value) {
  total += value;
}
```

Ye bahar ke total variable ko modify kar raha hai.

Isliye ye function side effect produce karta hai.

React components ko ideally pure functions ki tarah behave karna chahiye.

Matlab:
* Same props aur state → same JSX.
* Rendering ke waqt external changes nahi.
* Rendering ke waqt unnecessary external operations nahi.

## React mein Side Effects handle kaise karte hain?

useEffect Hook
Important

useEffect React ka hook hai jo tumhe component render hone ke baad external systems ke saath synchronize karne deta hai.

**Example:**

* API data fetch karna.
* Browser title update karna.
* Event listeners manage karna.
* Timers manage karna.

#### basic structure
```jsx
useEffect(() => {

  // Side effect code goes here

}, []);
```

## important difference: Event Handler vs useEffect

* Imagine karo user ne button click kiya aur tumhe LocalStorage mein data save karna hai.
```jsx
function handleSave() {
  localStorage.setItem("name", "Saif");
}
```
Yahan handleSave event handler hai.

User ke action ke response mein kaam ho raha hai.

Lekin agar tum chahte ho ki component kisi external system ke saath automatically synchronize ho, toh useEffect useful hai.

**Example:** count change hone par browser title update karna.
```jsx
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```
### Yaad rakhna:
* User ke action ke response mein kaam → Event Handler.
* Component ko external system ke saath synchronize karna → useEffect.

1. Side Effect means external interaction.
2. React rendering should ideally be pure.
3. Side Effects ko rendering ke andar directly perform nahi karna chahiye.
4. useEffect external systems ke saath synchronization manage karta hai.


------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# useEffect kya hai?

* useEffect React ka ek built-in Hook hai jo humein functional components ke andar side effects perform karne deta hai

* useEffect React ko batata hai ki rendering complete hone ke baad koi external kaam kab perform karna hai.

For example:
- API se data fetch karna.
- Document ka title change karna.
- Timer set karna.
- Browser ke events ko listen karna.
- Local storage ke saath interact karna.

### useEffect ka syntax
```jsx
import { useEffect } from "react";

useEffect(() => {
  // Side effect code
}, []);
```

Ismein 3 important parts hain:
Part	          |Meaning
useEffect	      |React Hook
() => {}	      |Effect function
[]	            |Dependency array

* Ab inhe individually samajhte hain.

1. Effect function
```jsx
useEffect(() => {
  console.log("Hello React!");
});
```
Yahan arrow function hamara Effect Function hai.
React is function ko rendering ke baad execute karta hai.


2. Dependency array

Ye bahut important hai.

* Dependency array decide karti hai ki effect function kab execute hoga.

Iske 3 important cases hain:

```jsx
Case 1: Dependency array nahi hai
useEffect(() => {
  console.log("Component rendered");
});
```

Every render
- Component initially render hoga → Effect execute.
- State update hogi → Component re-render hoga → Effect execute.
- Har subsequent render ke baad execute hoga.

```jsx
Case 2: Empty dependency array []
useEffect(() => {
  console.log("Component mounted");
}, []);
```
 
**Mount only**
1. Component initially render hoga → Effect execute.
2. State update hogi → Component re-render hoga → Effect dobara execute nahi hoga.
**Note**Development Strict Mode mein React initial effect ko extra time run kar sakta hai. Production mein normal mount par ek baar chalega.

```jsx
Case 3: Dependency array with values
useEffect(() => {
  console.log("Count changed");
}, [count]);
```
 
**React checks dependencies after rendering. If a dependency changes, the effect runs again.**

* When dependency changes
1. Initial render ke baad execute hoga.
2. Jab count change hoga, effect dobara execute hoga.
3. Agar koi doosri state change hui, lekin count same raha, toh effect execute nahi

## Ek practical example
Ab ek Counter component banate hain:

```jsx
import { useState, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```

* Is code mein kya ho raha hai?
1. Initially count = 0 hai.
2. Component render hota hai.
3. useEffect execute hota hai.
4. Browser tab ka title Count: 0 ho jata hai.
5. Button click karne par count increase hota hai.
6. Component re-render hota hai.
7. count change hone ki wajah se effect dobara execute hota hai.
8. Browser tab ka title update ho jata hai.

**Important**: useEffect ka effect function React ke commit ke baad run hota hai. Development mein Strict Mode enabled hone par initial effect extra time bhi run ho sakta hai. Isliye [] ko literally guaranteed once-only mat samajhna.