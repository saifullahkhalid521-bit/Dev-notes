# Topics 
1. Form Submission
2. Form Validation

## 1. Sabse pehle samjho: Form Submission hota kya hai?

* Imagine karo tum ek website bana rahe ho jisme ek registration form hai.

User apni details enter karta hai:
- First Name:    Saif
- Last Name:     Khalid
- Email:         saif@gmail.com
- City:          Jamshedpur

* Ab user jab Submit button click karta hai, toh kya hona chahiye?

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

* Iska matlab hai:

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
1. Page reload ho sakta hai.
2. Browser form data ko default form submission process mein bhej sakta hai.
3. Current page refresh ho sakta hai.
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
* Ab page reload nahi hoga aur console mein message print hoga.

## 4. Controlled Components ke saath Form Submission

1. State kya hota hai.
2. useState kaise use karte hain.
3. State update kaise karte hain.
4. Props aur State ka difference.
5. Form handling.
6. handleChange.
7. Controlled Components.

* Ab in sabko combine karte hain.

* Imagine karo hum ek registration form bana rahe hain.

```jsx

import { useState } from "react";

function RegistrationForm() {

  const [formData, setFormData] = useState({
    firstName: "",
    lastName: "",
    email: ""
  });

  // Input change handle karna
  function handleChange(e) {

    const { name, value } = e.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));

  }

  // Form submission handle karna
  function handleSubmit(e) {

    e.preventDefault();

    console.log(formData);

  }

  return (
    <form onSubmit={handleSubmit}>

      <input
        type="text"
        name="firstName"
        placeholder="First Name"
        value={formData.firstName}
        onChange={handleChange}
      />

      <input
        type="text"
        name="lastName"
        placeholder="Last Name"
        value={formData.lastName}
        onChange={handleChange}
      />

      <input
        type="email"
        name="email"
        placeholder="Email"
        value={formData.email}
        onChange={handleChange}
      />

      <button type="submit">
        Register
      </button>

    </form>
  );
}

export default RegistrationForm;

```

### poora flow samjho

Is example mein 3 important steps hain:

1. Step 1: User input enter karta hai
   
   onChange execute hota hai aur handleChange state update karta hai.
   
   Input → handleChange → formData updated
2. Step 2: User Submit button click karta hai
   
   Form ka onSubmit event trigger hota hai.
   
   Submit button → handleSubmit
3. Step 3: Data collect hota hai
   
   event.preventDefault() page reload rokta hai aur console.log(formData) current form data show karta hai.
   
   handleSubmit → formData → Console

### Console mein output kaisa dikhega?

```jsx   
Agar user ye details enter karta hai:
{
  firstName: "Saif",
  lastName: "Khalid",
  email: "saif@gmail.com"
}

Toh Submit click karne par console mein ye output aayega:

{
  firstName: "Saif",
  lastName: "Khalid",
  email: "saif@gmail.com"
}
```

1. Notice karo: Humein manually har input ka data collect nahi karna pada.

2. Kyun?

3. Because hum pehle se hi formData state mein saari input values store kar rahe hain.

* Isliye submission ke time simply formData access kar liya.

## lesson ka quick revision
Concept	Kaam
onSubmit	          ||Form submission detect karta hai
handleSubmit	      ||Submission ka logic execute karta hai
event	              ||Event ki information deta hai
preventDefault()	  ||Browser ka default form behaviour rokta hai
formData	          ||Form ki saari current values store karta hai
console.log()	      ||Submitted data console mein show karta hai

#### Ek important baat: Abhi hum data console mein show kar rahe hain. Real applications mein isi data ko API/backend ko send kiya ja sakta hai, jahan database mein save kiya jaata hai.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Form Validation hota kya hai?

Form Validation is the process of checking whether the information entered by a user is correct and follows the required rules before submitting the form.

Matlab user ne jo information di hai, hum check karenge ki woh sahi hai ya nahi.

## Form Validation ke 2 important types

1. Client-side validation
Browser / React
User ke browser mein hi validation hoti hai.

Example: Email empty hai toh React turant error dikha dega.

2. Server-side validation
Backend
Data backend/server par dobara check hota hai.

Example: React ne email valid maan liya, lekin server database mein check karega ki email already registered toh nahi hai.

Abhi hum React ki client-side validation seekhenge. Backend validation future mein Node.js aur Express ke saath karenge.

## Form Validation kaise work karti hai?

Form validation mein 4 main cheezein hoti hain:
1. Rules: Decide karna ki input kaisa hona chahiye.
2. Checking: User ki entered value ko rules se compare karna.
3. Error Messages: Agar value galat hai toh user ko batana.
4. Successful Submission: Agar saari values correct hain toh form submit karna.

## Important concepts and syntax

1. Error state

Jaise hum input ki value store karne ke liye useState use karte hain, waise hi errors store karne ke liye bhi useState use karenge.
const [errors, setErrors] = useState({});

Iska matlab hai hum ek object mein saare errors store karenge.

### Example
```jsx
{
  name: "Name is required",
  email: "Invalid email",
  password: "Password is too short"
}

ager koi error nahi hai :

{}
Empty object ka matlab hai currently koi validation error nahi hai.
```

2. Validation function 

Ye hamara main checker hoga.
function validateForm() {
  // Check all input fields
}

Is function ka kaam hoga:
* Name check karna.
* Email check karna.
* Password check karna.
* Errors object return karna.


3. Conditional rendering

Error tabhi show karna hai jab error exist karta ho.
{errors.email && <p>{errors.email}</p>}


Iska matlab:

Agar errors.email exist karta hai, tabhi error message show karo.

Agar error nahi hai toh kuch show mat karo.

Ye teen concepts aaj ke topic ke sabse important building blocks hain.