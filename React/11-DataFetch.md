# Fetching Data from Public APIs

## API kya hoti hai?

Maan lo tum ek Weather App bana rahe ho. Tumhare paas weather ka data nahi hai, lekin kisi external service ke paas available hai.

Tumhari React application us service se request karegi, aur service tumhe data return karegi.


## Public API kya hoti hai1?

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

## API data ko React main kaise handle karte hain?

Jab API se data aata hai, toh woh automatically React screen par display nahi hota.

Humein generally 3 steps follow karne hote hain:
1. API se data fetch karna.
2. Data ko React state mein store karna.
3. State ke data ko JSX mein display karna.

### Example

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