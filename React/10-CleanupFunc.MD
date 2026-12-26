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