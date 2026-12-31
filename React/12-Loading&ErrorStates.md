# Loading and Error States

## Loading and Error States kya hote hain?

Jab React application API se data fetch karti hai, tab user ko proper feedback dena zaroori hota hai.

**Real-world example:** Tum kisi website par users ki list open karte ho.

1. Data load ho raha hai → Loading...
2. Data successfully aa gaya → Users List.
3. API request fail ho gayi → Error Message.

---

## 1. Loading State

API request complete hone mein time lagta hai. Is duration mein hum user ko loading message dikha sakte hain.

### Step 1. Loading state banao

```jsx
const [loading, setLoading] = useState(false);
```

- `false` = Loading nahi ho rahi.
- `true` = API request chal rahi hai.

### Step 2. API request start hone par loading true karo

```jsx
setLoading(true);
```

### Step 3. API request complete hone par loading false karo

```jsx
setLoading(false);
```

Isko `finally` block mein rakhna best hai, taaki request successful ho ya fail, loading state reset ho jaye.

---

## 2. Error State

Agar API request fail ho jaati hai, toh hum user ko error message display karna chahte hain.

### Step 1. Error state banao

```jsx
const [error, setError] = useState("");
```

- `""` = Koi error nahi.
- Error message = API request mein problem aayi hai.

### Step 2. try, catch aur finally

Ye JavaScript ka error-handling mechanism hai.

| Block | Kaam |
|---|---|
| `try` | Code execute karne ki koshish |
| `catch` | Error aane par handle karna |
| `finally` | Success ya failure, dono situations mein execute hota hai |

---

## 3. API Success Handling

Success handling ka matlab hai:

1. Check karna ki API response successful hai.
2. Response se data extract karna.
3. Data ko state mein save karna.
4. Loading ko stop karna.

### Important: response.ok

```jsx
if (!response.ok) {
  throw new Error("API request failed");
}
```

- `response.ok` true hota hai jab HTTP status `200–299` range mein ho.
- Agar response successful nahi hai, toh `throw new Error()` manually error generate karega.
- Ye error `catch` block mein handle hoga.

### Example success flow

1. API request.
2. `response.ok === true`.
3. `response.json()` se data extract.
4. `setUsers(data)` se state update.
5. Loading false.
6. Users list display.

### Important: setError("")

```jsx
setError("");
```

Iska kaam previous error message clear karna hai, taaki next request par purana error display na ho.

---

## 4. API Failure Handling

API request fail hone par `try...catch` use karte hain.

### Example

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

Yahan 3 important situations ho sakti hain:

### Situation A: Server 404 ya 500 response deta hai

1. `fetch()` normally Response object return karega.
2. `response.ok` false hoga.
3. `throw new Error()` execute hoga.
4. Execution `catch` mein chala jayega.

### Situation B: Network failure

1. Internet connection fail ho sakta hai.
2. `fetch()` reject ho sakta hai.
3. Execution `catch` mein chala jayega.

### Situation C: JSON parsing error

1. Server invalid JSON return karta hai.
2. `response.json()` reject ho sakta hai.
3. Error `catch` mein handle hoga.

**Important:** `fetch()` HTTP 404 ya 500 par automatically `catch` mein nahi jaata. Isliye `response.ok` manually check karna zaroori hai.

---

## 5. Conditional Rendering

Conditional Rendering ka matlab hai condition ke according different UI display karna.

Humare paas 3 important states hain:

```jsx
const [users, setUsers] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState("");
```

Ab in states ke according UI display karenge.

### Case 1: Loading

```jsx
if (loading) {
  return <h2>Loading...</h2>;
}
```

### Case 2: Error

```jsx
if (error) {
  return <h2>{error}</h2>;
}
```

### Case 3: Success

```jsx
return (
  <div>
    {users.map((user) => (
      <h3 key={user.id}>{user.name}</h3>
    ))}
  </div>
);
```

### UI states example

| State | UI |
|---|---|
| Loading | Loading... |
| Error | Something went wrong |
| Success | Users List |

**Important:** Loading aur Error conditions ko users data render karne se pehle check karna chahiye.

---

## 6. Complete API Data-Fetching Component

Ab saare concepts combine karte hain.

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

### Code execution flow

1. Component mount hota hai.
2. `loading` true hota hai.
3. API request send hoti hai.
4. API response aata hai:
   - **Success:** `setUsers(data)` se users state update hoti hai.
   - **Failure:** `setError(message)` se error state update hoti hai.
5. `finally` block mein `loading` false hota hai.
6. Conditional rendering ke through Users List ya Error Message display hota hai.

---

## 7. Important Concepts to Remember

1. **Loading State:** API request ke waqt loading indicator display karna.
2. **Error State:** Error message ko state mein store karna.
3. **API Success:** Successful response se data extract karke state mein save karna.
4. **API Failure:** Failed request ko catch karke error handle karna.
5. **response.ok:** HTTP response successful hai ya nahi, check karna.
6. **throw new Error():** Manually error generate karna.
7. **finally:** Request success ho ya fail, loading reset karna.
8. **Conditional Rendering:** State ke according UI display karna.
9. **setError(""):** Previous error message clear karna.

### Extra Important Point

`setUsers(data)` call karne ke turant baad current render ka `users` variable update nahi hota. React state update schedule karta hai aur component re-render hone par updated value milti hai.

