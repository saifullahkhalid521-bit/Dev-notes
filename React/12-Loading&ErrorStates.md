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

