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