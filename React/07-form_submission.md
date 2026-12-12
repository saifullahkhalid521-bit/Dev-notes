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


### Lekin is code mein ek important problem hai!

3. event.preventDefault() kya hota hai?
Ye Form Submission ka sabse important concept hai.

Normally HTML form submit hone par browser apna default behaviour perform karta hai.

For example:
- Page reload ho sakta hai.
- Browser form data ko default form submission process mein bhej sakta hai.
- Current page refresh ho sakta hai.
Lekin React applications mein hum generally nahi chahte ki form submit hote hi page reload ho.

Hum chahte hain ki React khud form submission handle kare.

Isliye hum use karte hain:
event.preventDefault();

Iska simple meaning:

Browser! Tum apna default kaam mat karo. Form submission ko hum JavaScript se handle karenge.

### Example:
```jsx
function MyForm() {

  function handleSubmit(event) {

    event.preventDefault();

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
```
Ab page reload nahi hoga aur console mein message print hoga.