# Form Submission

## 1. Sabse pehle samjho: Form Submission hota kya hai?

* Imagine karo tum ek website bana rahe ho jisme ek registration form hai.

User apni details enter karta hai:
- First Name: Saif
- Last Name: Khalid
- Email: saif@gmail.com
- City: Jamshedpur
Ab user jab Submit button click karta hai, toh kya hona chahiye?
1. React ko pata chale ki user ne Submit button click kiya hai.
2. Form ka data collect ho.
3. Data ko process kiya jaye.
4. Abhi ke liye hum console mein data show karenge.
Yahi process Form Submission kehlata hai.

## 2. React mein Form Submission kaise handle karte hain?

* React mein form submission handle karne ke liye hum ek event use karte hain:

* onSubmit

* Jaise humne button click ke liye onClick use kiya tha, waise hi form submit hone par onSubmit execute hota hai.

```jsx
function MyForm() {

  function handleSubmit() {
    console.log("Form Submitted!");
  }

  return (
    <form onSubmit={handleSubmit}>

      <input type="text" />

      <button type="submit">
        Submit
      </button>

    </form>
  );
}

export default MyForm;
```
#### Ab is code ko samjho:

1. onSubmit={handleSubmit}

Iska matlab hai:

Jab bhi form submit hoga, React handleSubmit function ko call karega.

2. type="submit"

Ye browser ko batata hai ki ye button form ko submit karne ke liye hai.

3. handleSubmit()

Ye hamara function hai jo form submit hone par execute hota hai.