# Variables in JavaScript

## Definition

Variables are storage containers used to store data or information that can be used later in a program.

### Real-Time Example

Think of a variable as a **labeled box**.

| Variable   | Stored Value |
| ---------- | ------------ |
| Name Box   | "Vamsi"      |
| Age Box    | 25           |
| Salary Box | 50000        |

You can **store**, **update**, and **access** values whenever required.

---

# How to Create Variables

JavaScript provides three keywords to create variables:

1. `var` → ES5 (Old Version)
2. `let` → ES6 (Modern Version)
3. `const` → ES6 (Modern Version)

---

# Declaration

## Definition

Declaration means creating a variable **without assigning a value**.

### Example

```javascript
let userName;

console.log(userName); // undefined
```

---

# Initialization

## Definition

Initialization means assigning a value to a variable **for the first time**.

### Example

```javascript
let userName;

userName = "Galeti Vamsee Krishna";

console.log(userName);
```

---

# Re-Initialization (Reassignment)

## Definition

Re-initialization or reassignment means **updating or changing the existing value** of a variable.

### Example

```javascript
let userName = "Galeti Vamsee Krishna";

userName = "G Vamsi Krishna";

console.log(userName);
```

---

# Re-Declaration

## Definition

Re-declaration means creating a variable again using the **same variable name**.

* `var` allows re-declaration.
* `let` and `const` do **not** allow re-declaration.

### Example

```javascript
var city = "Hyderabad";

console.log(city);

var city = "Bangalore";

console.log(city);
```

---

# var vs let vs const

| Keyword | Redeclare | Reassign | Scope          |
| ------- | :-------: | :------: | -------------- |
| `var`   |   ✅ Yes   |   ✅ Yes  | Function Scope |
| `let`   |    ❌ No   |   ✅ Yes  | Block Scope    |
| `const` |    ❌ No   |   ❌ No   | Block Scope    |

---

# var Example

```javascript
var studentName = "Rahul";

studentName = "Kiran";      // Reassignment

var studentName = "Vamsi";  // Redeclaration

console.log(studentName);
```

---

# let Example

```javascript
let courseName = "JavaScript";

courseName = "React JS"; // Reassignment

// let courseName = "Node JS"; // Error

console.log(courseName);
```

---

# const Example

```javascript
const companyName = "Google";

// companyName = "Microsoft"; // Error

console.log(companyName);
```

---

# Common Mistake

## Incorrect

```javascript
const userMobileNumber = 1234567890;

mobileNumber = 1234567890;
```

> Here, `mobileNumber` is a different variable and was never declared.

## Correct

```javascript
const mobileNumber = 1234567890;

console.log(mobileNumber);
```

---

# Variable Naming Rules

1. Variable names can contain:

   * Letters (`a-z`, `A-Z`)
   * Numbers (`0-9`)
   * Underscore (`_`)
   * Dollar Sign (`$`)

2. Variable names **cannot start with a number**.

3. Variable names **cannot contain spaces**.

4. Variable names are **case-sensitive**.

5. Avoid using **JavaScript reserved keywords**.

---

# Valid Variable Names

```javascript
let firstName;
let userAge;
let employee_salary;
let $amount;
let course1;
```

---

# Invalid Variable Names

```javascript
// let 123name;
// let user name;
// let let;
// let class;
```

---

# Variable Naming Conventions

## 1. camelCase (Recommended)

```javascript
let studentName = "Vamsi";
```

## 2. PascalCase

```javascript
let StudentName = "Vamsi";
```

## 3. snake_case

```javascript
let student_name = "Vamsi";
```

## 4. UPPER_CASE (Constants)

```javascript
const MAX_USERS = 100;
```

---

# Real-Time Example

## E-Commerce Order Calculation

```javascript
let customerName = "Ravi";
let productName = "iPhone 16";
let productPrice = 79999;
let quantity = 2;

let totalAmount = productPrice * quantity;

console.log("Customer :", customerName);
console.log("Product :", productName);
console.log("Quantity :", quantity);
console.log("Total Amount :", totalAmount);
```

### Output

```
Customer : Ravi
Product : iPhone 16
Quantity : 2
Total Amount : 159998
```

---

# Best Practices

* Use `let` for variables whose values may change.
* Use `const` for values that should remain constant.
* Avoid using `var` in modern JavaScript development.
* Choose meaningful and descriptive variable names.
* Follow the **camelCase** naming convention.

---

# Quick Revision

| Concept        | Description                                    |
| -------------- | ---------------------------------------------- |
| Variable       | Stores data in memory                          |
| Declaration    | Creating a variable without assigning a value  |
| Initialization | Assigning a value for the first time           |
| Reassignment   | Updating an existing value                     |
| Redeclaration  | Declaring the same variable again (`var` only) |
| `var`          | Can redeclare and reassign                     |
| `let`          | Cannot redeclare but can reassign              |
| `const`        | Cannot redeclare or reassign                   |

---

# Key Points

* Variables store data that can be used later in a program.
* `let` is the most commonly used keyword in modern JavaScript.
* `const` is used when the value should never change.
* `var` is an older keyword and is generally avoided in modern JavaScript.
* Always follow the **camelCase** naming convention.
* Use meaningful and descriptive variable names to improve code readability.

---

# Summary

* Variables are essential for storing and managing data in JavaScript.
* JavaScript provides three keywords for creating variables: `var`, `let`, and `const`.
* Understanding declaration, initialization, reassignment, and redeclaration helps write clean and maintainable code.
* Following naming rules and best practices improves code quality and readability.
