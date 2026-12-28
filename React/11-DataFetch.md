# Fetching Data from Public APIs

## API kya hoti hai?

Maan lo tum ek Weather App bana rahe ho. Tumhare paas weather ka data nahi hai, lekin kisi external service ke paas available hai.

Tumhari React application us service se request karegi, aur service tumhe data return karegi.


### Public API kya hoti hai1?

Public API ek aisi API hoti hai jise developers available access rules ke according use kar sakte hain.

* Practice ke liye hum ye API use karenge:
 
**JSONPlaceholder**
**JSONPlaceholder – Users API**
*Is API se hume users ka data milega, jaise:
```js
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz"
}
```

### API data ko React main kaise handle karte hain?

Jab API se data aata hai, toh woh automatically React screen par display nahi hota.

Humein generally 3 steps follow karne hote hain:
1. API se data fetch karna.
2. Data ko React state mein store karna.
3. State ke data ko JSX mein display karna.

#### Example

```jsx
const user = {
  name: "Saif",
  age: 22
};

// React mein state ke through ise store karke display kar sakte hain:
const [user, setUser] = useState(null);


Aur JSX mein:
{user && <h2>{user.name}</h2>}
```

## fetch() Introduction

### fetch() kya hai?
 
* fetch() JavaScript ka built-in function hai jo kisi server ya API ko HTTP request bhejne ke liye use hota hai.

#### example
fetch("https://jsonplaceholder.typicode.com/users");

Iska matlab hai:
"Bhai server, mujhe users ka data chahiye."

### fetch() kaise work karta hai?
Step 1 – fetch()

API ko request bhejta hai

Step 2 – Server

Request process karta hai

Step 3 – Response

Server response return karta hai

### fetch() kya return karta hai?

* fetch() immediately actual user data return nahi karta. Ye ek Promise return karta hai.

Tumne JavaScript mein Promises aur async/await pehle padhe hain, toh ye concept tumhare liye familiar hona chahiye.

```js
const result = fetch("https://jsonplaceholder.typicode.com/users");

console.log(result);
```
Console mein tumhe Promise milega, actual users ka data nahi.

**Kyun?**

Kyunki server se data aane mein time lagta hai. JavaScript request bhej kar baaki code execute kar sakti hai; response baad mein aata hai.


### Promise ko handle kaise karte hain?
Tumhare paas pehle se do methods hain:

Method 1 – .then()
```js
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => {
    console.log(response);
  });
```

Method 2 – async/await
```js
async function getUsers() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  console.log(response);
}

getUsers();
```

Abhi dono examples sirf response object dikhayenge, actual JSON users nahi.