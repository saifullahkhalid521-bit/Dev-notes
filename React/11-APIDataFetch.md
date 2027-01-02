# Fetching Data from Public APIs
## Topics
   1. API kya hoti hai?
   2. fetch() ka introduction
   3. async/await with useEffect
   4. API response handle karna
   5. JSON data convert karna
   6. API data ko React state mein store karna
   7. API data ko JSX mein render karna


## 1 API kya hoti hai?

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

## 2 fetch() Introduction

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

**fetch() ke saath await ka use kyun karte hain?**
await ka use isliye karte hain taaki JavaScript Promise settle hone tak us async function ke andar next statement ko wait karwaye. Isse humein resolved response ko easily variable mein receive karne ka mauka milta hai.

## 3 async/await with useEffect

### API fetching mein useEffect ki zarurat kyun?

Tumne pehle padha hai ki API se data fetch karna ek side effect hai.

Aur React mein side effects handle karne ke liye hum useEffect use karte hain.

Isliye generally API fetching ko useEffect ke andar likhte hain.

#### Example
```jsx
useEffect(() => {
  async function getUsers() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response);
  }

  getUsers();
}, []);
```
### useEffect ke andar directly async kyun nahi likhte?

Ye galat approach hai:
```jsx
useEffect(async () => {
  const response = await fetch("API_URL");
}, []);
```

**Reason:** useEffect callback se React ko cleanup function ya undefined expect hota hai. Lekin async function hamesha Promise return karta hai.

Isliye hum useEffect ke andar ek separate async function banate hain aur use call karte hain.

Correct structure:
```jsx
useEffect(() => {

  async function getUsers() {
    // API fetching
  }

  getUsers();

}, []);
```
* Is code ka execution flow
1. Component render hota hai.
2. React UI commit karta hai.
3. useEffect execute hota hai.
4. getUsers() call hota hai.
5. fetch() API request bhejta hai.
6. await response aane ka wait karta hai.
7. Response milne ke baad next code execute hota hai.

### Empty dependency array [] kyun?

Hum generally initial mount par API fetch karna chahte hain.

**Isliye:**
```jsx
useEffect(() => {
  // Fetch API
}, []);
```

Isse normal production behavior mein component ke initial mount par effect setup execute hota hai.

Development Strict Mode mein extra setup/cleanup cycle ho sakta hai, ye yaad rakhna.

#### Example
```jsx
Example:
useEffect(() => {
  async function getUsers() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response);
  }

  getUsers();
}, []);
```

## 4 API Response Handling

Ab samjho ki server se response aane ke baad humein kya milta hai.

1. Response object kya hota hai?
```js
const response = await fetch(
  "https://jsonplaceholder.typicode.com/users"
);

console.log(response);
```

* Yahan response mein actual users ka array nahi milega.

* Ismein ek Response object milega.

Is object mein useful information hoti hai:

**Property**	           || **Meaning**
response.status	         || HTTP status code
response.ok	             || Request successful status range mein hai ya nahi
response.statusText      ||	Status ka text description
response.headers	       || Response headers


### HTTP Status Codes

Server apne response ke saath status code bhi bhejta hai.
Status	              ||   Meaning
200	                  || OK – Request successful
201	                  || Created – Resource created
400	                  || Bad Request
401	                  || Unauthorized
403	                  || Forbidden
404	                  || Not Found
500	                  || Internal Server Error


### response.ok kya karta hai?

Ye bahut important hai.
```jsx
const response = await fetch("API_URL");

if (!response.ok) {
  throw new Error("Something went wrong!");
}
```

* response.ok === true: Status code 200–299 ke beech hai.
* response.ok === false: Status code successful range mein nahi hai.
Important: fetch() normally 404 ya 500 response par automatically reject nahi hota. Isliye response.ok check karna zaroori hai.

### Complete response handling example
```jsx
useEffect(() => {
  async function getUsers() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    console.log(response.status);
    console.log(response.ok);
  }

  getUsers();
}, []);
```
Abhi humne throw new Error() introduce kiya hai. Isko Loading and Error States mein properly handle karenge.


## 5 JSON Data Conversion

### response.json() kya karta hai?

Jab hum fetch() se response receive karte hain, toh humein Response object milta hai.

Actual JSON body ko JavaScript data mein convert karne ke liye hum use karte hain:

response.json()

#### Example
```jsx
useEffect(() => {
  async function getUsers() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    const data = await response.json();

    console.log(data);
  }

  getUsers();
}, []);
```
Ab data mein JavaScript array of objects milega.

### Dono await kyun hain?
Ye bahut important hai:

const response = await fetch("API_URL");
const data = await response.json();


* First await: Server se response aane ka wait.
* Second await: Response body ko read aur JSON mein convert hone ka wait.

response.json() bhi Promise return karta hai.

## 6 API Data ko React State main Store Karna 


### State kyun use karte hain?

* Maan lo API se 10 users ka data receive hua.

Humein is data ko React component mein store karna hai, taaki data update hone par React UI ko re-render kar sake.

const [users, setUsers] = useState([]);
 
* users: API data store karega.
* setUsers: API data update karega.
* []: Initially empty array, kyunki abhi data receive nahi hua.

### API data state mein kaise store hoga?

```jsx 
const data = await response.json();

setUsers(data);
```
Bas! API se converted data users state mein store ho jayega.

### Complete flow samjho

```jsx
useEffect(() => {
  async function getUsers() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    const data = await response.json();

    setUsers(data);
  }

  getUsers();
}, []);
```
**Execution:**
1. Component mount.
2. useEffect execute.
3. API request.
4. Response receive.
5. JSON conversion.
6. setUsers(data) se state update.
7. React component re-render.


## 7 API Data ko JSX mein Render Karna

Maan lo tumhari users state mein 10 users ka array hai.

Tumhe sabhi users screen par display karne hain.

### .map() ka use

React mein bhi hum .map() use karke array ke har item ke liye JSX element create karte hain.

#### Example
```jsx
const users = [
  { id: 1, name: "Saif" },
  { id: 2, name: "Rahul" },
  { id: 3, name: "Aman" }
];

{users.map((user) => (
  <h2 key={user.id}>{user.name}</h2>
))}
```

### key prop kya hai?

<h2 key={user.id}>{user.name}</h2>

React ko har list item ki unique identity dene ke liye key use karte hain.

API data mein generally id available hoti hai, isliye key={user.id} use karna best hai.

### Complete API Data Fetching Flow

* Ab tak jo concepts seekhe hain, unko ek saath dekho:

```jsx
import { useEffect, useState } from "react";

export function UsersList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function getUsers() {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      const data = await response.json();

      setUsers(data);
    }

    getUsers();
  }, []);

  return (
    <div>
      <h2>Users List</h2>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

// Search user component

export function SearchD () {
  const [users , setUsers] = useState([]);
  const [search , setSearch] = useState("");

  useEffect(() => {
    async function getData() {
      const response = await fetch("https://jsonplaceholder.typicode.com/users");

      const data = await response.json();
      setUsers(data);
    }
    getData();
  },[users])

  const filteredUsers = users.filter((user) => 
    user.name.toLowerCase().includes(search.toLowerCase())
  );

  return(
    <div>
      <h2>Users Data 🤖</h2>
      <input type="text" value={search} placeholder="Enter Name" onChange={(e) => setSearch(e.target.value)} />

      <div>
        {filteredUsers.length > 0 ? (
          filteredUsers.map((user) => (
            <div key={user.id}>
              <h3>{user.name}</h3>
              <h5>{user.email}</h5>
              <h5>{user.address.city}</h5>
            </div>
          ))
        ) : ( 
        <h3>No user found</h3> 
        )}
      </div>
    </div>
  )
}

```
 
**Short Note**

1. API kya hoti hai?

API (Application Programming Interface) ek medium hai jo do software applications ko communicate karne deta hai. Iske through React application external server se data request kar sakti hai.


2. fetch() ka Introduction

fetch() JavaScript ka built-in function hai jo API ko HTTP request bhejne ke liye use hota hai. Ye immediately actual data nahi, balki ek Promise return karta hai.


3. async/await with useEffect

API fetching ek side effect hai, isliye hum generally useEffect ke andar API request karte hain. async/await ka use Promise ko easily handle karne ke liye hota hai.


4. API Response Handle Karna

fetch() se Response object milta hai, jisme status, ok aur headers jaisi properties hoti hain. response.ok check karta hai ki HTTP status successful range (200–299) mein hai ya nahi.


5. JSON Data Convert Karna

response.json() response body ko JavaScript object ya array mein convert karta hai. Ye bhi Promise return karta hai, isliye generally await response.json() use karte hain.


6. API Data ko React State Mein Store Karna

API se converted data receive hone ke baad setState function se use React state mein store karte hain. Isse state update hone par React component re-render hota hai.


7. API Data ko JSX Mein Render Karna

API se mile array data ko JSX mein display karne ke liye .map() use karte hain. Har list item ko unique key prop dena chahiye, generally key={user.id}.