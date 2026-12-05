* map 
* condition

# React Lists & `.map()` - Detailed Notes

## 1. `.map()` Kya Hai aur Kyun Use Karein?
React mein jab humare paas ek array of data hota hai (jaise 10 users ya 50 products), toh hum har item ke liye manually component ya HTML tag nahi likhte. Hum JavaScript ke `.map()` method ka use karte hain.
`.map()` ek array ko loop karta hai (jaise `for` loop) aur har item ko ek naye React Element (JSX) mein convert kar deta hai. Phir React un sabhi elements ko screen par render kar deta hai.

## 2. `.map()` ka Basic Syntax (JavaScript vs React)

**Normal JavaScript:**
```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map((num) => {
  return num * 2;
});

React JSX ke andar:
JSX mein JavaScript chalane ke liye curly braces {} use hote hain.

``jsx
const fruits = ["Apple", "Banana", "Mango"];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li>{fruit}</li>
      ))}
    </ul>
  );
}
```

## 3. () Parentheses vs {} Curly Braces (Important!)
.map() ke andar arrow function () => use karte waqt humein pata hona chahiye ki kab () lena hai aur kab {}.

Rule 1: Direct JSX Return (Use Parentheses ())
Agar tumhe direct JSX return karna hai, toh () use karo. Ye professional aur clean tarika hai. Isme return keyword likhne ki zaroorat nahi padti.

```jsx
{users.map((user) => (
  <div>{user.name}</div>
))}
```

Rule 2: Logic likhna ho toh (Use Curly Braces {} + return)
Agar tumhe JSX return karne se pehle kuch JavaScript calculations ya logic likhna hai, toh {} use karo aur fir explicitly return likho.

```jsx
{users.map((user) => {
  const upperName = user.name.toUpperCase(); // Logic
  return <div>{upperName}</div>;             // Return JSX
})}
```

## 4. key Prop Ka Funda (Sabse Zaroori Rule)

Jab bhi .map() se list render karte hain, toh har element ko ek key prop dena compulsory hota hai. Agar nahi doge, toh console mein warning aayegi.
Key kya karti hai? React ko ye batati hai ki list mein kaunsa item add hua, delete hua ya change hua. Isse React ki performance fast rehti hai.

Best Practice (Database ID use karo):

```jsx
{users.map((user) => (
  <div key={user.id}>{user.name}</div>
))}
Beginner Practice (index use karna):


{users.map((user, index) => (
  <div key={index}>{user.name}</div>
))}
```
Note: index ka use tabhi karo jab tumhare paas unique ID na ho. Real projects mein hamesha id use hoti hai. Agar list sort ya delete hoti hai, toh index use karne se UI mein bugs aa sakte hain.


## 5. Object ka Array Render Karna
Agar data ek object ke andar hai, toh hum directly object ko render nahi kar sakte (React error dega), balki uski properties ko render karte hain.

```jsx
const products = [
  { id: 1, title: "Laptop", price: 50000 },
  { id: 2, title: "Mobile", price: 25000 }
];

function ProductList() {
  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.title}</h3>
          <p>Price: {product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

## 6. Alag File Se Component Import Karke .map() Chalana
Jab hum list render karte hain, toh hum aam taur par ek reusable component banate hain aur usko .map() ke andar call karte hain.

Step 1: Child Component File (Card.jsx)

```jsx
export function Card({ data }) {
  return (
    <div style={{ border: "1px solid white", padding: "10px" }}>
      <h3>{data.title}</h3>
      <p>Price: {data.price}</p>
    </div>
  );
}
Step 2: Parent File (App.jsx)


import { Card } from "./Card";

const products = [
  { id: 1, title: "Laptop", price: 50000 },
  { id: 2, title: "Mobile", price: 25000 }
];

export default function App() {
  return (
    <div>
      {products.map((product) => (
        <Card key={product.id} data={product} />
      ))}
    </div>
  );
}
```
Yahan data={product} pass kiya gaya hai, jisse Card component ke andar poora object chala jata hai.

## 7. Multiple Props Pass Karna .map() Ke Andar
Tum ek saath multiple props bhi bhej sakte ho.

```jsx
const users = [
  { id: 1, name: "Saif", role: "Dev" },
  { id: 2, name: "Robot", role: "AI" }
];

// Parent ke andar
{users.map((user) => (
  <UserCard key={user.id} name={user.name} role={user.role} />
))}
```
## 8. Common Mistakes (Inse Bacho)
Capital Letter Error: Variables (arrays) ka naam hamesha small letter se shuru karo (e.g., users, products). Capital letters sirf React Components ke liye hote hain (e.g., UserCard). Agar variable ka naam capital hoga, toh React usko component samajh lega.

Return Missing: Agar .map() ke andar {} use kar rahe ho, toh return likhna mat bhoolo. Warna screen blank (white) aayegi.

Object Directly Render Karna: <div>{user}</div> mat likho (yahan user ek object hai). <div>{user.name}</div> likho.

Missing key: .map() ke andar bane sabse pehle parent element (jaise <div> ya <Card>) par hamesha key do.


# Conditional Rendering (&& aur Ternary)

React mein humein aksar UI mein cheezein condition ke basis par dikhani ya chhupani hoti hain. Jaise: agar user logged in hai toh "Logout" dikhao, warna "Login" dikhao. Agar data load ho raha hai toh "Loading..." dikhao, warna data dikhao.

Iske liye React mein hum JavaScript ke 2 main tarike use karte hain:

## Ternary Operator (? :)
Jab humein "Agar aisa hai toh ye dikhao, warna wo dikhao" (If-else) karna ho.

```jsx
JavaScript Syntax: condition ? true_value : false_value

React mein use:
export function LoginStatus({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <h1>Welcome Back!</h1> : <h1>Please Login</h1>}
    </div>
  );
}
```
Kaise kaam kar raha hai: Agar isLoggedIn true hai, toh <h1>Welcome Back!</h1> render hoga, warna <h1>Please Login</h1>.


## Logical AND (&&)
Jab humein "Agar aisa hai toh ye dikhao, warna kuch mat dikhao" (If condition) karna ho.

```jsx
JavaScript Syntax: condition && value

React mein use:
export function Inbox({ unreadMessages }) {
  return (
    <div>
      <h1>My Inbox</h1>
      {unreadMessages.length > 0 && <p>You have {unreadMessages.length} new messages!</p>}
    </div>
  );
}
```
Kaise kaam kar raha hai: Agar unreadMessages.length > 0 sach hai, tabhi <p> render hoga. Agar array khali hai (0), toh React false ko ignore kar deta hai aur <p> screen par nahi aata.

## ⚠️ Ek Bahut Badi Galti (Common Mistake)
React mein numbers ke sath && use karte waqt dhyan rakhna.

```jsx
// ❌ GALAT (Agar 0 hoga toh screen par "0" print ho jayega)
{messageCount && <p>You have messages</p>} 

// ✅ SAHI (0 ko bypass karne ke liye condition likho)
{messageCount > 0 && <p>You have messages</p>}
```

* Nester ternary examper and condition logic 
```jsx
export function Weather({ temperature }) {
  return (
    <div>
      {temperature >= 30 ? 
      (<h2>It's Hot! 🥵</h2>) 
      : temperature <= 15 ? 
      (<h2>It's Cold! 🥶</h2>) 
      : (<h2>Weather is Pleasant! 😊</h2>)}
    </div>
  );
}

{isOpen && (
  count > 0 
    ? <h3>You have {count} new messages</h3> 
    : <h3>No new messages</h3>
)}

```