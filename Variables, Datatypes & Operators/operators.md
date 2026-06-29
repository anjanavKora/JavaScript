# JavaScript Operators

## Definition

Operators are special symbols used to perform operations on variables and values.

JavaScript provides different types of operators to perform arithmetic calculations, comparisons, assignments, logical operations, and more.

---

# Types of Operators

1. Arithmetic Operators
2. Assignment Operators
3. Comparison Operators
4. Logical Operators
5. Bitwise Operators
6. Ternary Operator
7. Type Operator
8. Increment and Decrement Operators

---

# 1. Arithmetic Operators

## Definition

Arithmetic operators are used to perform mathematical calculations.

### Operators

| Operator | Description            |
| -------- | ---------------------- |
| `+`      | Addition               |
| `-`      | Subtraction            |
| `*`      | Multiplication         |
| `/`      | Division               |
| `%`      | Modulus (Remainder)    |
| `**`     | Exponentiation (Power) |

### Example

```javascript
const num1 = "1000";
const num2 = "200";
const num3 = 200;

console.log(`
num1 + num2 = ${num3 + num1 + num2}
num1 - num2 = ${num1 - num2}
num1 * num2 = ${num1 * num2}
num1 / num2 = ${num1 / num2}
num1 % num2 = ${num1 % num2}
num1 ** num2 = ${num1 ** num2}
`);
```

### Output

```text
num1 + num2 = 2001000200
num1 - num2 = 800
num1 * num2 = 200000
num1 / num2 = 5
num1 % num2 = 0
num1 ** num2 = 1e+600
```

> **Note:** When using the `+` operator with strings, JavaScript performs **string concatenation**.

---

# 2. Assignment Operators

## Definition

Assignment operators are used to assign or update the value of a variable.

### Operators

| Operator | Meaning             |
| -------- | ------------------- |
| `=`      | Assign              |
| `+=`     | Add and Assign      |
| `-=`     | Subtract and Assign |
| `*=`     | Multiply and Assign |
| `/=`     | Divide and Assign   |
| `%=`     | Modulus and Assign  |
| `**=`    | Exponent and Assign |

### Example

```javascript
let num4 = 500;

num4 += 200;
num4 -= 400;
num4 *= 2;
num4 /= 4;
num4 %= 10;
num4 **= 2;

console.log(num4);
```

### Output

```text
0
```

---

# 3. Comparison Operators

## Definition

Comparison operators compare two values and return either `true` or `false`.

### Operators

| Operator | Description            |
| -------- | ---------------------- |
| `==`     | Equal (Loose Equality) |
| `===`    | Strict Equal           |
| `!=`     | Not Equal              |
| `!==`    | Strict Not Equal       |
| `>`      | Greater Than           |
| `<`      | Less Than              |
| `>=`     | Greater Than or Equal  |
| `<=`     | Less Than or Equal     |

### Example

```javascript
const num5 = 100;
const num6 = "100";

console.log(`
num5 > num6 : ${num5 > num6}
num5 < num6 : ${num5 < num6}
num5 >= num6 : ${num5 >= num6}
num5 <= num6 : ${num5 <= num6}
num5 == num6 : ${num5 == num6}
num5 === num6 : ${num5 === num6}
num5 != num6 : ${num5 != num6}
num5 !== num6 : ${num5 !== num6}
`);
```

### Output

```text
num5 > num6 : false
num5 < num6 : false
num5 >= num6 : true
num5 <= num6 : true
num5 == num6 : true
num5 === num6 : false
num5 != num6 : false
num5 !== num6 : true
```

---

# 4. Logical Operators

## Definition

Logical operators combine or reverse boolean expressions.

### Operators

| Operator | Description |   |            |
| -------- | ----------- | - | ---------- |
| `&&`     | Logical AND |   |            |
| `        |             | ` | Logical OR |
| `!`      | Logical NOT |   |            |

---

## Truth Table

| A | B | A && B | A || B |  !A |
| - | - | :----: | :----: | :-: |
| 0 | 0 |    0   |    0   |  1  |
| 0 | 1 |    0   |    1   |  1  |
| 1 | 0 |    0   |    1   |  0  |
| 1 | 1 |    1   |    1   |  0  |

### Example

```javascript
const num7 = 10;
const num8 = 20;
const num9 = 30;

console.log(`
(num7 > num8) && (num7 > num9) : ${(num9 > num7 && num9 > num8) && (num7 > num8) && (num7 > num9)}
(num7 > num8) || (num7 > num9) : ${(num7 > num8) || (num7 > num9) || true}
!(num7 > num8) : ${!(num7 > num8)}
`);
```

### Output

```text
(num7 > num8) && (num7 > num9) : false
(num7 > num8) || (num7 > num9) : true
!(num7 > num8) : true
```

---

# 5. Bitwise Operators

## Definition

Bitwise operators perform operations on the binary representation of numbers.

### Operators

| Operator | Description          |
| -------- | -------------------- |
| `&`      | Bitwise AND          |
| `\|`     | Bitwise OR           |
| `^`      | Bitwise XOR          |
| `~`      | Bitwise NOT          |
| `<<`     | Left Shift           |
| `>>`     | Right Shift          |
| `>>>`    | Unsigned Right Shift |

---

# 6. Ternary Operator

## Definition

The Ternary Operator is a shorthand version of the `if...else` statement.

### Syntax

```javascript
condition ? expression1 : expression2;
```

### Example

```javascript
const age = 20;

console.log(age >= 18 ? "Eligible" : "Not Eligible");
```

### Output

```text
Eligible
```

---

# 7. Type Operator

## Definition

The `typeof` operator returns the data type of a variable or value.

### Example

```javascript
const name = "Vamsi";

console.log(typeof name);
```

### Output

```text
string
```

---

# 8. Increment and Decrement Operators

## Definition

These operators increase or decrease a variable's value by one.

### Operators

| Operator | Description |
| -------- | ----------- |
| `++`     | Increment   |
| `--`     | Decrement   |

### Example

```javascript
let x = 10;
let y = x--;

console.log(`Value of x : ${x} and value of y : ${y}`);
```

### Output

```text
Value of x : 9 and value of y : 10
```

> **Note:** `x--` is a **post-decrement** operator. It assigns the current value to `y` first and then decreases `x`.

---

# Quick Revision

| Operator Type       | Purpose                         |
| ------------------- | ------------------------------- |
| Arithmetic          | Mathematical calculations       |
| Assignment          | Assign or update values         |
| Comparison          | Compare two values              |
| Logical             | Combine or reverse conditions   |
| Bitwise             | Binary operations               |
| Ternary             | Short-hand `if...else`          |
| Type                | Check data type                 |
| Increment/Decrement | Increase or decrease value by 1 |

---

# Real-Time Applications

* Shopping Cart Price Calculation
* Student Grade Comparison
* Login Authentication
* Form Validation
* Access Control
* Discount Calculation
* Eligibility Checking
* Counter Applications
* Inventory Management

---

# Key Points

* Operators are used to manipulate values and variables.
* Arithmetic operators perform mathematical calculations.
* Assignment operators update variable values.
* Comparison operators always return `true` or `false`.
* Logical operators combine multiple conditions.
* `typeof` is used to determine the data type.
* The ternary operator provides a concise alternative to `if...else`.
* Increment (`++`) and decrement (`--`) operators modify a value by one.

---

# Summary

JavaScript operators are fundamental building blocks for writing expressions and implementing program logic. Understanding arithmetic, assignment, comparison, logical, bitwise, ternary, type, and increment/decrement operators enables developers to perform calculations, make decisions, validate conditions, and build dynamic web applications efficiently.
