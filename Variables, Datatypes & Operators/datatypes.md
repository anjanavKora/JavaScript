# JavaScript Data Types

## Definition

Data Types define what kind of value is stored inside a variable.

### Examples

| Variable | Data Type |
|----------|-----------|
| Name | String |
| Age | Number |
| IsLoggedIn | Boolean |
| Products | Array |
| UserDetails | Object |

JavaScript Data Types are divided into:

1. Primitive Data Types
2. Non-Primitive Data Types

---

# Primitive Data Types

## Definition

Primitive Data Types store a single value in a variable.

### Key Points

- Stores a single value
- Immutable
- Compared by value
- Does not use references

### Types

1. String
2. Number
3. Boolean
4. Null
5. Undefined

---

# String

## Definition

String is used to store textual data.

### Why?

Whenever we need to store:

- Names
- Addresses
- Messages
- Emails

### Represented With

```javascript
''
""
``
```

### Example

```javascript
const firstName = "Galeti";

console.log(typeof firstName);
console.log(firstName);
```

Another Example

```javascript
const lastName = 'Krishna';

console.log(lastName);
```

### Template Literal

```javascript
const fullName = `My name is ${firstName} ${lastName}`;

console.log(fullName);
```

### Real-Time Example

E-Commerce Product Name

```javascript
const productName = "iPhone 16";

console.log(productName);
```

---

# Number

## Definition

Number is used to store numeric values.

### Can Store

- Integers
- Decimal Numbers

### Example

```javascript
const userPhoneNumber = 8123456789;
const userAge = 24;
const userPerformanceRating = 4.5;

console.log(typeof userAge);
```

### Real-Time Example

Bank Account Balance

```javascript
const accountBalance = 50000;

console.log(accountBalance);
```

---

# Boolean

## Definition

Boolean stores only two values.

- true
- false

### Why?

Used for decision making.

### Example

```javascript
let isAuthenticated = true;
let isPrimeUser = false;

console.log(typeof isAuthenticated);
```

### Real-Time Example

Netflix Login System

```javascript
const isUserLoggedIn = true;

if (isUserLoggedIn) {
    console.log("Access Granted");
}
```

---

# Null

## Definition

Null means intentionally empty.

Developer assigns `null` manually.

### Example

```javascript
let userLocation = null;

console.log(userLocation);
```

### Interview Question

```javascript
console.log(typeof null);
// object
```

### Real-Time Example

Food Delivery App

```javascript
let deliveryPartner = null;
```

---

# Undefined

## Definition

Variable is declared but value is not assigned.

### Example

```javascript
let userAddress;

console.log(userAddress);
console.log(typeof userAddress);
```

### Real-Time Example

Registration Form

```javascript
let middleName;
```

---

# Non-Primitive Data Types

## Definition

Non-Primitive Data Types store multiple values.

### Key Points

- Stores multiple values
- Mutable
- Compared by reference
- Uses memory references

### Types

1. Array
2. Object

---

# Array

## Definition

Array is used to store multiple values inside a single variable.

### Represented With

```javascript
[]
```

### Example

```javascript
const userNames = [
    "Galeti",
    "Krishna",
    "Reddy",
    "Sumanth"
];

console.log(userNames);
```

### Accessing Array Values

```javascript
console.log(userNames[0]);
console.log(userNames[1]);
```

### Array with Mixed Data Types

```javascript
const userDetails = [
    "Galeti Vamsi Krishna",
    24,
    8123456789,
    true,
    null
];

console.log(userDetails);
```

### Real-Time Example

Shopping Cart

```javascript
const cartItems = [
    "Laptop",
    "Mouse",
    "Keyboard"
];

console.log(cartItems);
```

---

# Object

## Definition

Object stores data in key-value pairs.

### Represented With

```javascript
{}
```

### Example

```javascript
const userInformation = {
    fullName: "Galeti Vamsi Krishna",
    age: 24,
    mobileNumber: 8123456789,
    isLoggedIn: true,
    location: null
};

console.log(userInformation);
```

### Accessing Object Properties

```javascript
console.log(userInformation.fullName);
console.log(userInformation.age);
```

### Real-Time Example

Student Management System

```javascript
const student = {
    id: 101,
    name: "Vamsi",
    course: "MERN Stack"
};

console.log(student);
```

---

# Array of Objects

## Definition

Array of Objects is a collection of multiple objects.

Most commonly used data structure in:

- ReactJS
- NodeJS
- APIs
- Databases

### Representation

```javascript
[
   {},
   {},
   {}
]
```

### Example

```javascript
const employees = [
    {
        id: 1,
        name: "Aarav Sharma",
        role: "Software Engineer",
        department: "Engineering",
        salary: 75000,
        isActive: true,
        skills: ["JavaScript", "React", "Node.js"]
    },
    {
        id: 2,
        name: "Priya Reddy",
        role: "UI/UX Designer",
        department: "Design",
        salary: 68000,
        isActive: true
    },
    {
        id: 3,
        name: "Rahul Verma",
        role: "Project Manager",
        department: "Management",
        salary: 90000,
        isActive: false
    },
    {
        id: 4,
        name: "Sneha Patel",
        role: "QA Engineer",
        department: "Quality Assurance",
        salary: 62000,
        isActive: true
    }
];
```

### Accessing Data

```javascript
console.log(employees[0].name);

console.log(employees[0].skills[1]);

console.log(employees[2].role);
```

### Real-Time Examples

- Employee Management System
- Amazon Products
- Student Records
- Hospital Management
- Banking Applications

---

# Quick Revision

| Data Type | Description |
|-----------|-------------|
| String | Text Data |
| Number | Numeric Data |
| Boolean | true / false |
| Null | Empty Value |
| Undefined | Value Not Assigned |
| Array | Multiple Values |
| Object | Key-Value Pairs |
| Array of Objects | Multiple Records |

---

# Interview Points

## Primitive Data Types

- String
- Number
- Boolean
- Null
- Undefined

## Non-Primitive Data Types

- Array
- Object

## Most APIs Return

**Array of Objects**

---

# Summary

- Primitive data types store a single value.
- Non-primitive data types store multiple values.
- Arrays store ordered collections.
- Objects store data as key-value pairs.
- Most real-world APIs return data as an **Array of Objects**.

# Outcome
-Understand what JavaScript Data Types are and why they are important.
-Differentiate between Primitive and Non-Primitive data types.
*Identify and use the five Primitive Data Types:
   -String
   -Number
   -Boolean
   -Null
   -Undefined
-Create and manipulate Arrays to store multiple values.
-Create and use Objects to store data in key-value pairs.
-Understand the concept of Arrays of Objects, which are widely used in APIs, databases,   ReactJS, and Node.js applications.
-Access values from arrays and object properties using indexing and dot notation.
-Use the typeof operator to determine the data type of a variable.
-Apply JavaScript data types in real-world scenarios such as user management, e-commerce, banking, authentication, shopping carts, and employee management systems.
-Build a strong foundation for learning advanced JavaScript concepts like functions, DOM manipulation, APIs, React, and backend development.

**Next Session:** Operators.