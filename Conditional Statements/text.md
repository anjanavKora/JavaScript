# JavaScript Conditional Statements

## Definition

Conditional Statements are used to make decisions in a program. They allow different blocks of code to execute based on whether a condition is **true** or **false**.

### Key Points

* Used to perform different actions based on different conditions.
* Works on the basis of `true` or `false`.
* Helps control the flow of program execution.

---

# Types of Conditional Statements

1. `if` Statement
2. `if...else` Statement
3. Ternary Operator
4. `else if` Statement
5. `switch` Statement
6. Nested `if` Statements
7. Logical Operators (`&&`, `||`, `!`)

---

# 1. if Statement

## Definition

The `if` statement executes a block of code only when the specified condition evaluates to **true**.

### Syntax

```javascript
if (condition) {
    // Code to be executed
}
```

### Example

```javascript
const isAuthenticated = true;

if (isAuthenticated) {
    console.log("Welcome Back!");
}
```

### Real-Time Scenario

**Login Success Notification**

Generate a welcome message only after successful authentication.

---

# 2. if...else Statement

## Definition

The `if...else` statement is used when there are two possible outcomes.

* If the condition is **true**, the `if` block executes.
* Otherwise, the `else` block executes.

### Syntax

```javascript
if (condition) {
    // True Block
} else {
    // False Block
}
```

### Example 1: Product Stock Check

```javascript
const stockQuantity = 0;

if (stockQuantity > 0) {
    console.log("Product Available");
} else {
    console.log("Out of Stock");
}
```

### Example 2: Movie Ticket Eligibility

```javascript
const userAge = 16;

if (userAge >= 18) {
    console.log("Booking Allowed");
} else {
    console.log("Booking Not Allowed");
}
```

---

# 3. Ternary Operator

## Definition

The Ternary Operator is a shorthand way of writing an `if...else` statement.

### Syntax

```javascript
condition ? trueBlock : falseBlock;
```

### Example 1

```javascript
const isPremiumMember = true;

console.log(
    isPremiumMember ? "Premium Access" : "Basic Access"
);
```

### Example 2

```javascript
const paymentSuccessful = false;

console.log(
    paymentSuccessful
        ? "Payment Successful"
        : "Payment Failed"
);
```

---

# 4. else if Statement

## Definition

The `else if` statement is used to evaluate multiple conditions sequentially.

JavaScript executes the first condition that evaluates to **true**.

### Syntax

```javascript
if (condition1) {

} else if (condition2) {

} else if (condition3) {

} else {

}
```

### Example 1: Employee Performance Rating

```javascript
const performanceScore = 82;

if (performanceScore >= 90) {
    console.log("Excellent");
} else if (performanceScore >= 75) {
    console.log("Good");
} else if (performanceScore >= 60) {
    console.log("Average");
} else {
    console.log("Needs Improvement");
}
```

### Example 2: Internet Speed Classification

```javascript
const internetSpeed = 65;

if (internetSpeed >= 100) {
    console.log("High Speed");
} else if (internetSpeed >= 50) {
    console.log("Medium Speed");
} else if (internetSpeed >= 10) {
    console.log("Low Speed");
} else {
    console.log("Very Slow");
}
```

---

# 5. switch Statement

## Definition

The `switch` statement executes one block of code from multiple possible options based on the value of an expression.

### Syntax

```javascript
switch(expression){

    case value1:
        break;

    case value2:
        break;

    default:
}
```

### Example 1: Support Ticket Priority

```javascript
const ticketPriority = "High";

switch(ticketPriority){

    case "Critical":
        console.log("Response within 15 minutes");
        break;

    case "High":
        console.log("Response within 1 hour");
        break;

    case "Medium":
        console.log("Response within 4 hours");
        break;

    case "Low":
        console.log("Response within 24 hours");
        break;

    default:
        console.log("Invalid Priority");
}
```

### Example 2: User Role Dashboard

```javascript
const userRole = "HR";

switch(userRole){

    case "Admin":
        console.log("Admin Dashboard");
        break;

    case "HR":
        console.log("HR Dashboard");
        break;

    case "Manager":
        console.log("Manager Dashboard");
        break;

    case "Employee":
        console.log("Employee Dashboard");
        break;

    default:
        console.log("Guest Dashboard");
}
```

---

# 6. Nested if Statements

## Definition

A Nested `if` Statement is an `if` statement placed inside another `if` statement.

It is used when a second decision depends on the result of the first decision.

### Example 1: Employee VPN Access

```javascript
const employeeExists = true;
const employeeStatus = "Active";

if(employeeExists){

    if(employeeStatus === "Active"){
        console.log("VPN Access Granted");
    }else{
        console.log("VPN Access Denied");
    }

}else{
    console.log("User Not Found");
}
```

### Example 2: University Exam Hall Access

```javascript
const hallTicketAvailable = true;
const feeStatus = "Paid";

if(hallTicketAvailable){

    if(feeStatus === "Paid"){
        console.log("Allowed to Examination Hall");
    }else{
        console.log("Not Allowed");
    }

}
```

---

# 7. Logical Operators

## Logical AND (`&&`)

### Definition

Returns **true** only when **all** conditions are true.

```javascript
if(age >= 18 && hasID){
    console.log("Entry Allowed");
}
```

---

## Logical OR (`||`)

### Definition

Returns **true** if **at least one** condition is true.

```javascript
if(isAdmin || isManager){
    console.log("Access Granted");
}
```

---

## Logical NOT (`!`)

### Definition

Reverses the boolean value.

```javascript
const isLoggedIn = false;

console.log(!isLoggedIn);
```

---

# Complex Nested if Scenarios

## Banking Loan Approval Workflow

### Conditions

* Age ≥ 21
* Salary ≥ 50000
* Credit Score ≥ 750

### Expected Output

* Loan Approved
* Proper rejection reason

---

## Corporate System Access Control

### Conditions

* Employee Verification
* MFA Enabled
* Security Training Completed

### Expected Output

* Production Access Granted
* Appropriate rejection message

---

# Production Grade Challenge Scenarios

## E-Commerce Checkout Validation

Validate:

* User Login
* Cart Items
* Shipping Address
* Payment Method

### Expected Output

* Order Placed Successfully
* Appropriate validation error

---

## LMS Course Enrollment Validation

Validate:

* Student Login
* Prerequisite Completion
* Seat Availability
* Fee Payment

### Expected Output

* Enrollment Successful
* Exact reason for failure

---

# Advanced Real-Time Scenarios

## Hospital Appointment Booking

Validate:

* Patient Registration
* Doctor Availability
* Insurance Verification

### Expected Output

* Appointment Booked
* Appropriate rejection message

---

## Job Application Screening

Validate:

* Experience ≥ 3 Years
* Skills Match
* Degree Verified

### Expected Output

* Eligible for Interview
* Rejected with proper reason

---

# Quick Revision

| Statement        | Purpose                                 |   |                                     |
| ---------------- | --------------------------------------- | - | ----------------------------------- |
| `if`             | Executes code when condition is true    |   |                                     |
| `if...else`      | Chooses between two outcomes            |   |                                     |
| Ternary Operator | Short-hand for `if...else`              |   |                                     |
| `else if`        | Evaluates multiple conditions           |   |                                     |
| `switch`         | Selects one option from multiple values |   |                                     |
| Nested `if`      | Decision inside another decision        |   |                                     |
| `&&`             | All conditions must be true             |   |                                     |
| `                |                                         | ` | At least one condition must be true |
| `!`              | Reverses a boolean value                |   |                                     |

---

# Real-Time Applications

* Login Authentication
* Product Stock Validation
* Movie Ticket Booking
* Employee Performance Rating
* Internet Speed Classification
* Support Ticket Management
* Role-Based Dashboards
* VPN Access Control
* Loan Approval System
* E-Commerce Checkout
* LMS Enrollment
* Hospital Appointment Booking
* Job Application Screening

---

# Summary

* Conditional Statements control the flow of a JavaScript program.
* They execute different blocks of code based on conditions.
* JavaScript provides multiple ways to implement decision-making, including `if`, `if...else`, `else if`, `switch`, nested `if`, ternary operators, and logical operators.
* These concepts are fundamental for building dynamic and interactive web applications.
