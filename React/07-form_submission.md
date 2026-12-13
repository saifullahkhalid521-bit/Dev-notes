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


## Let's build a complete React Form Validation
Ab ek Registration Form banate hain.

Hum 4 fields use karenge:

Field	              Validation rule
Name	              Required
Email	              Valid email format
Password	          Minimum 8 characters
Confirm Password	  Password se match hona chahiye


#### Step 1: State setup
```jsx
import { useState } from "react";

export default function RegistrationForm() {

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    confirmPassword: ""
  });

  const [errors, setErrors] = useState({});

}
```

Yahan:
* formData user ki entered values store karega.
* errors validation errors store karega.

#### Step 2: Handle input changes
```jsx
Ye tum pehle hi Form Handling mein kar chuke ho.
function handleChange(e) {
  const { name, value } = e.target;

  setFormData((prevData) => ({
    ...prevData,
    [name]: value
  }));
}
```

Jab user input change karega, formData update hoga.

#### Step 3: Create validation function

Ab sabse important part!
```jsx
function validateForm() {

  const newErrors = {};

  if (!formData.name.trim()) {
    newErrors.name = "Name is required";
  }

  if (!formData.email.trim()) {
    newErrors.email = "Email is required";
  } 
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    newErrors.email = "Enter a valid email";
  }

  if (!formData.password) {
    newErrors.password = "Password is required";
  } 
  else if (formData.password.length < 8) {
    newErrors.password = "Password must be at least 8 characters";
  }

  if (!formData.confirmPassword) {
    newErrors.confirmPassword = "Please confirm your password";
  } 
  else if (formData.password !== formData.confirmPassword) {
    newErrors.confirmPassword = "Passwords do not match";
  }

  return newErrors;
}
```
Bhai, ab isko ek-ek karke samajhte hain.

1. const newErrors = {};

Ek empty object banaya jisme hum errors add karenge.

2. Name validation

```jsx
if (!formData.name.trim()) {
  newErrors.name = "Name is required";
}
```

- .trim() name ke starting aur ending ke extra spaces remove karta hai.
- Agar name empty hai toh error add ho jayega.
Example: "    " bhi empty maana jayega.

3. Email validation
```jsx
if (!formData.email.trim()) {
  newErrors.email = "Email is required";
}
else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
  newErrors.email = "Enter a valid email";
}
```

Yahan do checks hain:

* Email empty toh error.
* Email ka format incorrect toh error.
else if ka matlab hai agar pehla condition false hai tabhi doosra check hoga.

.test() ek regular expression (Regex) method hai jo check karta hai ki string given pattern ko match karti hai ya nahi.

4. Password validation
```jsx
if (!formData.password) {
  newErrors.password = "Password is required";
}
else if (formData.password.length < 8) {
  newErrors.password = "Password must be at least 8 characters";
}
```

Yahan hum check kar rahe hain:

* Password empty toh nahi?
* Password mein minimum 8 characters hain?

5. Confirm password
```jsx
if (!formData.confirmPassword) {
  newErrors.confirmPassword = "Please confirm your password";
}
else if (formData.password !== formData.confirmPassword) {
  newErrors.confirmPassword = "Passwords do not match";
}
```

Simple! Dono passwords compare kar rahe hain.

Agar dono same nahi hain toh error.

6. Return errors
return newErrors;

Ye bahut important hai!

Validation function errors object return karega.

Example:
{
  email: "Enter a valid email",
  password: "Password must be at least 8 characters"
}

Agar sab correct hai toh {} return hoga.


##  Handle form submission with validation

Ab hum validation ko form submission ke saath connect karenge.

```jsx
function handleSubmit(e) {

  e.preventDefault();

  const validationErrors = validateForm();

  setErrors(validationErrors);

  if (Object.keys(validationErrors).length === 0) {
    alert("Registration Successful!");
  }
}
```

Samajhte hain:

* Step 1
e.preventDefault();


Browser ka default form submission prevent karega.

* Step 2
const validationErrors = validateForm();


Validation function call hoga aur errors return karega.

* Step 3
setErrors(validationErrors);


Errors state update hogi.

* Step 4
if (Object.keys(validationErrors).length === 0)


Yahan ek naya concept hai:

Object.keys() object ki saari keys ka array return karta hai.

Example:
```jsx
const errors = {
  email: "Invalid email",
  password: "Too short"
};

Object.keys(errors);

Output:
["email", "password"]

Aur:
Object.keys({}).length

Output: 0
```


Matlab agar errors object empty hai, toh form validation pass ho gayi!

Important: Hum setErrors() ke immediately baad errors state check nahi kar rahe. Hum validation function se mile hue validationErrors ko directly check kar rahe hain. React state updates asynchronous hoti hain.

## 8. Show error messages in JSX

Abhi tak humne errors check karke object mein store kiye hain.
Lekin user ko errors dikhayenge kaise?

Yahan conditional rendering ka use hoga.

Name field:
```jsx
<div>
  <input
    type="text"
    name="name"
    placeholder="Enter your name"
    value={formData.name}
    onChange={handleChange}
  />

  {errors.name && <p>{errors.name}</p>}
</div>


Email field:
<div>
  <input
    type="text"
    name="email"
    placeholder="Enter your email"
    value={formData.email}
    onChange={handleChange}
  />

  {errors.email && <p>{errors.email}</p>}
</div>
```

Same pattern password aur confirm password mein bhi use hoga.

Notice karo: name attribute ki value aur formData ki property same honi chahiye. Isse hamara handleChange correct field update kar pata hai.


## 9. Complete working code
Ab saare concepts ko combine karke complete component dekho.

```jsx
import { useState } from "react";

export default function RegistrationForm() {

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    confirmPassword: ""
  });

  const [errors, setErrors] = useState({});

  // Handle input changes
  function handleChange(e) {
    const { name, value } = e.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  }

  // Validate all fields
  function validateForm() {
    const newErrors = {};

    if (!formData.name.trim()) {
      newErrors.name = "Name is required";
    }

    if (!formData.email.trim()) {
      newErrors.email = "Email is required";
    } 
    else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
      newErrors.email = "Enter a valid email";
    }

    if (!formData.password) {
      newErrors.password = "Password is required";
    } 
    else if (formData.password.length < 8) {
      newErrors.password = "Minimum 8 characters required";
    }

    if (!formData.confirmPassword) {
      newErrors.confirmPassword = "Confirm your password";
    } 
    else if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = "Passwords do not match";
    }

    return newErrors;
  }

  // Handle form submission
  function handleSubmit(e) {
    e.preventDefault();

    const validationErrors = validateForm();

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      alert("Registration Successful!");

      console.log(formData);
    }
  }

  return (
    <form onSubmit={handleSubmit} noValidate>

      <h2>Registration Form</h2>

      {/* Name */}
      <div>
        <input
          type="text"
          name="name"
          placeholder="Enter your name"
          value={formData.name}
          onChange={handleChange}
        />
        {errors.name && <p>{errors.name}</p>}
      </div>

      {/* Email */}
      <div>
        <input
          type="text"
          name="email"
          placeholder="Enter your email"
          value={formData.email}
          onChange={handleChange}
        />
        {errors.email && <p>{errors.email}</p>}
      </div>

      {/* Password */}
      <div>
        <input
          type="password"
          name="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
        />
        {errors.password && <p>{errors.password}</p>}
      </div>

      {/* Confirm Password */}
      <div>
        <input
          type="password"
          name="confirmPassword"
          placeholder="Confirm password"
          value={formData.confirmPassword}
          onChange={handleChange}
        />
        {errors.confirmPassword && (
          <p>{errors.confirmPassword}</p>
        )}
      </div>

      <button type="submit">Register</button>

    </form>
  );
}
```

#### Complete example
 Is component mein humne Form Handling + Form Submission + Form Validation teeno ko combine kar diya hai.

Try karke dekho:
* Sab fields empty rakhkar Register click karo.
* Invalid email enter karo.
* Password 123 enter karo.
* Password 12345678 aur confirm password 12345679 enter karo.
* Finally, sab correct enter karke submit karo.
Har situation mein different result milega.


## 10. Form Validation ke kuch aur important concepts

Ab tumhe kuch additional concepts bhi pata hone chahiye.
A. HTML built-in validation
React ke bina bhi HTML kuch basic validation provide karta hai.

Attribute	          Purpose

required	          Field empty nahi chhod sakte
minLength	          Minimum characters
maxLength	          Maximum characters
"type=""email"""	  Email format check
min	                Minimum numeric value
max	                Maximum numeric value
pattern	            Custom pattern check


Example:

<input
  type="email"
  required
/>


* Iska matlab email field required hai aur browser basic email format check karega.

##### A. Ek important difference:
* HTML validation: Browser khud validation karta hai.
* Custom React validation: Hum apne rules aur error messages control karte hain.

Humne complete example mein noValidate use kiya hai taaki browser ki automatic validation ki jagah hamari custom validation chale.

#### B. Validation on Submit vs Validation on Change
Validation karne ke do common methods hain.
1. On Submit

User Register button click karega, uske baad validation hogi.
Beginner friendly

2. On Change

User typing karega aur input change hone par validation hogi.

Example: Email galat type karte hi error show hona.

Abhi humne On Submit approach use ki hai.

##### C. Validation on Blur
Ek aur common approach hai: onBlur.

Jab user kisi input field mein typing complete karke us field se bahar click karta hai, tab validation hoti hai.

Example:
<input
  type="email"
  onBlur={handleBlur}
/>


Yahan handleBlur tumhara validation handler ho sakta hai.

Isko hum future mein touched state ke saath combine kar sakte hain, taaki user ke field visit karne ke baad hi errors show hon.

#### D. Clearing errors

Suppose user ne invalid email enter kiya aur error aa gaya.

Ab user email correct kar deta hai.

Hum chahenge ki purana error bhi remove ho jaye.

Simple approach:
```jsx
function handleChange(e) {
  const { name, value } = e.target;

  setFormData((prev) => ({
    ...prev,
    [name]: value
  }));

  setErrors((prev) => ({
    ...prev,
    [name]: ""
  }));
}
```

Ab jab user kisi field ko edit karega toh us field ka previous error clear ho jayega.

Note: Ye simple approach hai. Ismein corrected field ka error clear hota hai, lekin dobara invalid value enter karne par error next submit tak wapas nahi aayega. Live validation ke liye field ko dobara validate karna padega.

#### E. Is validation ko secure samajhna galat hoga

Ek important professional concept:

Frontend validation is not enough for security.

Koi user browser ke through React validation bypass kar sakta hai.

Isliye backend par bhi validation karni zaroori hai.

For example:
* Frontend: Email format check.
* Backend: Email already registered hai ya nahi.
* Frontend: Password length check.
* Backend: Password rules enforce karna aur securely hash karna.

Ye hum PERN roadmap mein backend ke time detail mein karenge.


## Week 10 – What you should remember

##### Concept	               Important syntax

Store form values	          useState()

Store errors	              useState({})

Update input	              handleChange()

Prevent default	            e.preventDefault()

Validate inputs	            validateForm()

Store errors	              setErrors()

Check errors	              Object.keys()

Show errors	                Conditional rendering

Minimum characters	        .length

Remove extra spaces	        .trim()

Compare passwords	          !==

Validate email pattern	    Regex .test()