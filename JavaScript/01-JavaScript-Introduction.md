# JavaScript Fundamentals

## 1. Introduction to JavaScript

JavaScript is a programming language used to make websites interactive and dynamic.

**Examples:**
- Button clicks
- Form validation
- Dynamic content
- API calls
- Animations

JavaScript can also be used for backend development with Node.js and mobile app development with React Native.

## 2. Running JavaScript

We can run JavaScript in different ways:

1. Browser Console
2. HTML file
3. Code editors like VS Code
4. Node.js terminal

### Using Console

```javascript
console.log("Hello, Kishan!");
```

`console.log()` displays output in the console.

### Using Alert

```javascript
alert("Welcome to JavaScript");
```

`alert()` displays a popup message in the browser.

## 3. Variables in JavaScript

A variable is a container used to store data.

JavaScript provides three ways to declare variables:

```javascript
var name = "Kishan";
let age = 29;
const country = "India";
```

### Variable Declaration Keywords

| Keyword | Description |
|---|---|
| var | Function-scoped variable |
| let | Block-scoped variable |
| const | Block-scoped constant binding |

### Example

```javascript
let name = "Kishan";
let age = 29;

console.log(name);
console.log(age);
```

### Variable Naming Rules

1. Names can contain letters, numbers, `_` and `$`.
2. Names cannot start with a number.
3. Spaces are not allowed.
4. JavaScript is case-sensitive.
5. Reserved keywords cannot be used as variable names.

```javascript
let firstName = "Kishan"; // Valid
let _age = 29;            // Valid
let $price = 100;         // Valid

// let 1name = "Kishan";  // Invalid
// let first name = "";   // Invalid
```

**Best Practice:** Use meaningful camelCase names.

---

## 4. Data Types in JavaScript

Data types define the type of value stored in a variable.

JavaScript has two main categories:

### A. Primitive Data Types

1. String
2. Number
3. BigInt
4. Boolean
5. Undefined
6. Null
7. Symbol

### B. Non-Primitive Data Type

- Object (includes arrays and functions as objects)

### Examples

```javascript
let name = "Kishan";       // String
let age = 29;              // Number
let price = 99.99;         // Number
let isDeveloper = true;    // Boolean
let result;                // Undefined
let salary = null;         // Null
let bigNumber = 123n;      // BigInt
```

### typeof Operator

The `typeof` operator tells us the type of a value.

```javascript
console.log(typeof "Kishan"); // string
console.log(typeof 29);       // number
console.log(typeof true);     // boolean
console.log(typeof undefined);// undefined
```

**Important:** `typeof null` returns `"object"`. This is a historical JavaScript behavior.

---

## 5. Null vs Undefined

| Null | Undefined |
|---|---|
| Intentional absence of value | Value not assigned |
| Assigned manually | Usually assigned automatically |
| `typeof` returns object | `typeof` returns undefined |

### Example

```javascript
let salary = null;
let address;

console.log(salary); // null
console.log(address); // undefined
```

**Remember:**
- `null` = intentionally empty.
- `undefined` = value not assigned.

---

## 6. NaN in JavaScript

NaN means **Not-a-Number**.

It represents an invalid numeric result.

```javascript
console.log("Kishan" - 10); // NaN
console.log(10 / "Hello");  // NaN
```

### isNaN()

Checks whether a value becomes NaN after numeric conversion.

```javascript
console.log(isNaN(100));       // false
console.log(isNaN("Kishan"));  // true
```

### Number.isNaN()

Checks whether the actual value is NaN without converting it.

```javascript
console.log(Number.isNaN(NaN));      // true
console.log(Number.isNaN("Kishan")); // false
```

**Important:** NaN is not equal to itself.

```javascript
console.log(NaN === NaN); // false
```

---

## 7. var vs let vs const

| Feature | var | let | const |
|---|---|---|---|
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| Scope | Function | Block | Block |
| Must initialize immediately | No | No | Yes |

### Example

```javascript
var name = "Kishan";
name = "Kishan Bairisal";

let age = 29;
age = 30;

const country = "India";

console.log(name);
console.log(age);
console.log(country);
```

**Best Practice:**
- Use `const` by default.
- Use `let` when reassignment is required.
- Avoid `var` in modern JavaScript.

**Important:** A `const` object or array can still have its contents modified. Its variable binding cannot be reassigned.

---

## Quick Revision

- JavaScript makes websites interactive.
- `console.log()` prints output.
- Variables store data.
- `var`, `let`, and `const` declare variables.
- JavaScript has 7 primitive data types.
- `typeof` checks the type of a value.
- `null` represents intentional absence.
- `undefined` means a value is not assigned.
- `NaN` means Not-a-Number.
- `let` and `const` are block-scoped.
- Prefer `const` and `let` in modern JavaScript.

---

**End of Part 01 – JavaScript Fundamentals**

**Next:** Part 02 – JavaScript Operators and Expressions.
