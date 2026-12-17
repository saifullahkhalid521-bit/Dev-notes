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