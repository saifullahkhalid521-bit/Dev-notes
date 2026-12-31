# Loading and Error States

### Jab React application API se data fetch kare, tab user ko proper feedback dena.

**Real-world example:** Tum kisi website par users ki list open karte ho.
1. Data abhi load ho raha hai → Loading...
2. Data successfully aa gaya → Users list.
3. API fail ho gayi → Error message.


## Loading State

Sabse pehle samjho: API request complete hone mein time lagta hai. Is duration mein hum user ko loading message dikha sakte hain.

### Step 1. Loading state banao

```jsx
const [loading, setLoading] = useState(false);
```

loading batayega ki API request currently chal rahi hai ya nahi.
* false = Loading nahi ho rahi.
* true = API request chal rahi hai.

### Step 2. API fetch hone se pehle loading true karo
```jsx
setLoading(true);
```

### Step 3. API fetch complete hone ke baad loading false karo
```jsx
setLoading(false);
```

Isko finally block mein rakhna best hai, taaki request successful ho ya fail, loading state reset ho jaye.


## Error State

Ab maan lo API fail ho gayi. Hum user ko error message dikhana chahte hain.

### Step 1. Error state banao

```jsx
const [error, setError] = useState("");
```

* "" = Koi error nahi.
* Error message = API mein problem aayi hai.

### Step 2. try, catch aur finally samjho

Ye JavaScript ka error-handling mechanism hai.

Block	       ||Kaam
try	         ||Code execute karne ki koshish
catch	       ||Error aane par handle karna
finally	     ||Dono situations mein execute hota hai

### Step 3. Complete API fetching flow
Ab in concepts ko combine karte hain:

```jsx
export function FetchUsers() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    async function getUsers() {
      try {
        setLoading(true);
        setError("");

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);

      } catch (err) {
        setError(err.message);

      } finally {
        setLoading(false);
      }
    }

    getUsers();
  }, []);

  if (loading) {
    return <h2>Loading Users...</h2>;
  }

  if (error) {
    return <h2>{error}</h2>;
  }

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
```

##  Is code ka execution flow

1. Component Mount
 
2. loading = true
 
3. API Request

**API Response**

1. Success -> Users data saved

or

2. Error -> Error message saved


finally → loading = false

Users List or Error Message


### important concepts yaad rakhna

1. response.ok

fetch() HTTP 404 ya 500 par automatically catch mein nahi jaata. Isliye response.ok check karte hain.

2. throw new Error()

Agar response successful nahi hai, toh manually error throw karte hain, jise catch handle karega.

3. finally

API successful ho ya fail, loading ko false karna zaroori hai.


## API Success Handling
 
**Success handling ka matlab hai:**

1. Check karna ki response successful hai.
2. Response se data extract karna.
3. Data ko state mein save karna.
4. Loading ko stop karna.

Sabse important check:
```jsx
if (!response.ok) {
  throw new Error("API request failed");
}
```

response.ok true hota hai jab HTTP status successful range (200–299) mein ho.

Agar response successful nahi hai, toh throw new Error() error generate karega aur execution catch block mein chala jayega.

### Example success flow:

API Pequest

response.ok === true

setUsers(data)
success

Users data display.

 
## API Failure Handling

Ab API request fail hone par kya hoga?

Iske liye hum try...catch use karte hain.

**Example**
```jsx
try {
  const response = await fetch("API_URL");

  if (!response.ok) {
    throw new Error("Failed to fetch data");
  }

  const data = await response.json();

  setUsers(data);

} catch (err) {
  setError(err.message);
}
```
Yahan do situations ho sakti hain:
 
**Situation A:** Server 404 ya 500 response deta hai.

1. fetch() normally Response return karega.
2. response.ok false hoga.
3. throw new Error() execute hoga.
4. catch error handle karega.

**Situation B:** Internet connection fail ho jata hai.

1. fetch() reject ho sakta hai.
2. Execution catch mein chala jayega.

Yaani catch HTTP errors aur network errors dono handle kar sakta hai, lekin HTTP errors ke liye humein response.ok manually check karna padta hai.


## Conditional Rendering

Ab humare paas teen important states hain:

```jsx
const [users, setUsers] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState("");
```

Ab in states ke according UI change karna hai.

**Case 1 Loading**
```jsx
if (loading) {
  return <h2>Loading...</h2>;
}
```

**Case 2 Error**
```jsx
if (error) {
  return <h2>{error}</h2>;
}
```

**Case 3 Success**
```jsx
return (
  <div>
    {users.map((user) => (
      <h3 key={user.id}>{user.name}</h3>
    ))}
  </div>
);
```
React mein is approach ko Conditional Rendering kehte hain.

Matlab condition ke according different UI display karna.

**UI states example**
Loading...
API request in progress

Something went wrong
API request failed

Users List

* Leanne Graham
* Ervin Howell
* Clementine Bauch

## Complete API Data-Fetching Component

Ab saare concepts combine karte hain.

Ye tumhara final component hai:
```jsx
export function FetchUsers() {

  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {

    async function getUsers() {

      try {
        setLoading(true);
        setError("");

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);

      } catch (err) {

        setError(err.message);

      } finally {

        setLoading(false);

      }
    }

    getUsers();

  }, []);

  if (loading) {
    return <h2>Loading Users...</h2>;
  }

  if (error) {
    return <h2>{error}</h2>;
  }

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
``` 

**Final revision**
1. Loading state	Request ke waqt loading indicator
2. Error state	Error message store karna
3. API success	Successful response handle karna
4. API failure	Failed request handle karna
5. Conditional rendering	State ke according UI display
6. Complete component	Sab concepts combine karna