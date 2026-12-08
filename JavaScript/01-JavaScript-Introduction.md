# JavaScript – Part 01: Introduction & Fundamentals

**Author:** Kishan Bairisal
**Level:** Beginner
**Category:** JavaScript

---

## 📚 Table of Contents

1. [Introduction to JavaScript](#1-introduction-to-javascript)
2. [HTML vs CSS vs JavaScript](#2-html-vs-css-vs-javascript)
3. [Where to Write JavaScript](#3-where-to-write-javascript)
4. [Variables in JavaScript](#4-variables-in-javascript)
5. [Variable Naming Rules](#5-variable-naming-rules)
6. [Data Types](#6-data-types)
7. [typeof Operator](#7-typeof-operator)
8. [null vs undefined](#8-null-vs-undefined)
9. [Understanding NaN](#9-understanding-nan)
10. [var vs let vs const](#10-var-vs-let-vs-const)
11. [Practice Questions](#11-practice-questions)
12. [Interview Questions](#12-interview-questions)

---

## 1. Introduction to JavaScript

### What is JavaScript?

JavaScript is a high-level programming language used to make websites and applications interactive and dynamic.

**Uses of JavaScript:**

- Frontend Web Development
- Backend Development using Node.js
- Mobile Application Development using React Native
- Desktop Application Development
- Web Application Development

### Example

```javascript
console.log("Hello, I am Kishan Bairisal!");
```

**Output:**

```text
Hello, I am Kishan Bairisal!
```

---

## 2. HTML vs CSS vs JavaScript

| Technology | Purpose                              |
| ---------- | ------------------------------------ |
| HTML       | Defines the structure of a webpage   |
| CSS        | Controls design and styling          |
| JavaScript | Adds functionality and interactivity |

**Real-world example: Login Page**

- HTML: Creates username and password fields.
- CSS: Designs the login page.
- JavaScript: Validates user input and handles login functionality.

---

## 3. Where to Write JavaScript

JavaScript can be written and executed in different environments.

### A. Browser Console

1. Open Google Chrome.
2. Right-click on a webpage.
3. Select Inspect.
4. Open the Console tab.
5. Write JavaScript code.

```javascript
console.log("Welcome Kishan!");
alert("Welcome to JavaScript!");
```

### B. Visual Studio Code

Popular code editors:

- Visual Studio Code
- WebStorm
- Sublime Text

### C. Node.js

Node.js allows JavaScript to run outside the browser.

```javascript
console.log("Kishan is learning JavaScript");
```

Run the file:

```bash
node index.js
```

---

## 4. Variables in JavaScript

### What is a Variable?

A variable is a named container used to store data.

### Syntax

```javascript
let variableName = value;
```

### Example

```javascript
let developerName = "Kishan Bairisal";
let age = 29;
let experience = 4.5;
let isDeveloper = true;

console.log(developerName);
console.log(age);
console.log(experience);
console.log(isDeveloper);
```

**Output:**

```text
Kishan Bairisal
29
4.5
true
```

### Types of Variable Declarations

JavaScript provides three main ways to declare variables:

```javascript
var name = "Kishan";
let age = 29;
const role = "React Native Developer";
```

---

## 5. Variable Naming Rules

### Valid Variable Names

```javascript
let myName = "Kishan";
let _myName = "Kishan";
let $myName = "Kishan";
let userName1 = "Kishan";
let firstName = "Kishan";
```

### Invalid Variable Names

```javascript
// let 1name = "Kishan";    // Cannot start with a number
// let my-name = "Kishan";  // Hyphen is not allowed
// let my name = "Kishan";  // Spaces are not allowed
```

### Naming Best Practices

- Use meaningful variable names.
- Follow camelCase naming convention.
- Variable names are case-sensitive.
- Do not use JavaScript reserved keywords.
- Avoid unnecessary short variable names.

**Example:**

```javascript
// Bad practice
let x = "Kishan";

// Good practice
let developerName = "Kishan Bairisal";
```

---

## 6. Data Types

JavaScript has two broad categories of data types:

1. Primitive Data Types
2. Non-Primitive Data Types

### 6.1 Primitive Data Types

| Data Type | Description                  | Example        |
| --------- | ---------------------------- | -------------- |
| String    | Text data                    | `"Kishan"`     |
| Number    | Numeric values               | `29`, `4.5`    |
| Boolean   | True or false                | `true`         |
| Undefined | Value not assigned           | `undefined`    |
| Null      | Intentional absence of value | `null`         |
| BigInt    | Large integer values         | `123n`         |
| Symbol    | Unique identifier            | `Symbol("id")` |

### String

```javascript
let name = "Kishan Bairisal";

console.log(name);
console.log(typeof name);
```

**Output:**

```text
Kishan Bairisal
string
```

### Number

```javascript
let age = 29;
let experience = 4.5;

console.log(age);
console.log(experience);
console.log(typeof age);
```

**Output:**

```text
29
4.5
number
```

### Boolean

```javascript
let isDeveloper = true;
let isBackendDeveloper = false;

console.log(isDeveloper);
console.log(isBackendDeveloper);
```

### Undefined

```javascript
let projectName;

console.log(projectName);
console.log(typeof projectName);
```

**Output:**

```text
undefined
undefined
```

### Null

```javascript
let selectedProject = null;

console.log(selectedProject);
console.log(typeof selectedProject);
```

**Output:**

```text
null
object
```

**Important:** `typeof null` returns `"object"` because of a historical JavaScript behavior.

### BigInt

```javascript
let bigNumber = 123456789012345678901234567890n;

console.log(bigNumber);
console.log(typeof bigNumber);
```

### Symbol

```javascript
let userId = Symbol("id");

console.log(typeof userId);
```

### 6.2 Non-Primitive Data Types

Common examples:

- Object
- Array
- Function

**Object Example:**

```javascript
const developer = {
    name: "Kishan Bairisal",
    experience: 4.5,
    technology: "React Native"
};

console.log(developer.name);
console.log(developer.technology);
```

**Array Example:**

```javascript
const skills = ["JavaScript", "React", "React Native"];

console.log(skills[0]);
console.log(skills[1]);
console.log(skills[2]);
```

**Function Example:**

```javascript
function greetDeveloper() {
    console.log("Hello Kishan!");
}

greetDeveloper();
```

---

## 7. typeof Operator

### What is typeof?

The `typeof` operator returns a string representing the type of a value.

### Syntax

```javascript
typeof variableName;
```

### Example

```javascript
let name = "Kishan";
let age = 29;
let isDeveloper = true;
let project = null;
let city;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isDeveloper);
console.log(typeof project);
console.log(typeof city);
```

**Output:**

```text
string
number
boolean
object
undefined
```

### Important typeof Results

| Value           | typeof Result |
| --------------- | ------------- |
| `"Kishan"`      | `"string"`    |
| `29`            | `"number"`    |
| `true`          | `"boolean"`   |
| `undefined`     | `"undefined"` |
| `null`          | `"object"`    |
| `{}`            | `"object"`    |
| `[]`            | `"object"`    |
| `function() {}` | `"function"`  |

---

## 8. null vs undefined

### Undefined

A variable is declared but has not been assigned a value.

```javascript
let projectName;

console.log(projectName);
```

### Null

A variable is intentionally assigned an empty or absent value.

```javascript
let currentProject = null;

console.log(currentProject);
```

### Difference

| Undefined                    | Null                         |
| ---------------------------- | ---------------------------- |
| Value has not been assigned  | Intentional absence of value |
| Usually occurs automatically | Assigned explicitly          |
| typeof returns `"undefined"` | typeof returns `"object"`    |

**Interview Answer:**

`undefined` means a variable has been declared but has not been assigned a value. `null` represents the intentional absence of a value.

---

## 9. Understanding NaN

### What is NaN?

NaN stands for **Not-a-Number**.

It represents an invalid numeric result.

### Example

```javascript
console.log("Kishan" - 10);
console.log(100 / "Developer");
```

**Output:**

```text
NaN
NaN
```

### isNaN()

The global `isNaN()` function converts the value to a number before checking whether it is NaN.

```javascript
console.log(isNaN(100));
console.log(isNaN("Kishan"));
console.log(isNaN("100"));
```

**Output:**

```text
false
true
false
```

### Number.isNaN()

`Number.isNaN()` checks whether a value is actually NaN without converting it first.

```javascript
console.log(Number.isNaN(NaN));
console.log(Number.isNaN("Kishan"));
console.log(Number.isNaN(100));
```

**Output:**

```text
true
false
false
```

### Difference

| isNaN()                                 | Number.isNaN()                      |
| --------------------------------------- | ----------------------------------- |
| Performs numeric conversion             | Does not perform numeric conversion |
| Can return true for non-numeric strings | Returns true only for actual NaN    |

**Important:**

```javascript
console.log(NaN === NaN);
```

Output:

```text
false
```

NaN is not equal to itself.

---

## 10. var vs let vs const

### var

`var` is the older way of declaring variables.

```javascript
var developerName = "Kishan";

developerName = "Kishan Bairisal";

console.log(developerName);
```

### let

`let` allows reassignment.

```javascript
let experience = 4;

experience = 4.5;

console.log(experience);
```

### const

`const` does not allow reassignment.

```javascript
const role = "React Native Developer";

console.log(role);
```

### Comparison

| Feature                     | var                        | let            | const          |
| --------------------------- | -------------------------- | -------------- | -------------- |
| Reassignment                | Yes                        | Yes            | No             |
| Redeclaration in same scope | Yes                        | No             | No             |
| Scope                       | Function                   | Block          | Block          |
| Hoisting                    | Yes                        | Yes            | Yes            |
| Access before declaration   | undefined (after hoisting) | ReferenceError | ReferenceError |

### What is Scope?

Scope determines where a variable can be accessed.

**Function Scope Example:**

```javascript
function developerDetails() {
    var name = "Kishan";

    console.log(name);
}

developerDetails();
```

**Block Scope Example:**

```javascript
if (true) {
    let city = "Bengaluru";
    const role = "React Native Developer";

    console.log(city);
    console.log(role);
}
```

### Important: const with Objects

`const` prevents reassignment of the variable binding. It does not prevent changing object properties.

```javascript
const developer = {
    name: "Kishan",
    experience: 4.5
};

developer.experience = 5;

console.log(developer.experience);
```

**Output:**

```text
5
```

### Best Practices

- Use `const` by default.
- Use `let` when reassignment is required.
- Avoid `var` in modern JavaScript unless maintaining legacy code.

---

## 11. Practice Questions

### Basic Questions

1. What is JavaScript?
2. What is the difference between HTML, CSS and JavaScript?
3. What is a variable?
4. What are the three ways to declare variables?
5. What is the difference between `let` and `const`?
6. What are primitive data types?
7. What is the difference between `null` and `undefined`?
8. What does `typeof` do?
9. What is NaN?
10. What is the difference between `isNaN()` and `Number.isNaN()`?

### Coding Challenges

**Challenge 1: Developer Information**

Create variables for your name, age, experience and technology.

**Challenge 2: Check Data Types**

Create five variables with different values and print their data types.

**Challenge 3: Understand Undefined**

Declare a variable without assigning a value. Print its value and data type.

**Challenge 4: Understand Null**

Assign `null` to a variable. Print its value and data type.

**Challenge 5: Variable Reassignment**

Create one variable using `let`, assign a value, and then change that value.

---

## 12. Interview Questions

| Question                          | Short Answer                                               |
| --------------------------------- | ---------------------------------------------------------- |
| What is JavaScript?               | A programming language used to build dynamic applications. |
| What is a variable?               | A named storage location for a value.                      |
| What are data types?              | Categories that describe the kind of data.                 |
| What is undefined?                | A variable that has not been assigned a value.             |
| What is null?                     | An intentional absence of a value.                         |
| What is NaN?                      | A special numeric value representing an invalid number.    |
| What is typeof?                   | An operator used to determine the type of a value.         |
| Difference between let and const? | let allows reassignment; const does not.                   |
| What is block scope?              | Variables are accessible within their declared block.      |

---

## 13. React Native Connection

JavaScript fundamentals are essential for React Native development.

You will use these concepts regularly:

- Variables for storing application data.
- Data types for managing API responses.
- Objects for representing users and application data.
- Arrays for rendering lists.
- Functions for handling events and reusable logic.
- Conditions for controlling application behavior.

### Practical Example

```javascript
const user = {
    name: "Kishan Bairisal",
    role: "React Native Developer",
    experience: 4.5,
    isActive: true
};

function displayUserDetails() {
    console.log(`Name: ${user.name}`);
    console.log(`Role: ${user.role}`);
    console.log(`Experience: ${user.experience} years`);
}

displayUserDetails();
```

---

## 14. My Learning Checklist

- [ ] Understand what JavaScript is.
- [ ] Understand variables.
- [ ] Learn variable naming rules.
- [ ] Understand all primitive data types.
- [ ] Understand objects, arrays and functions.
- [ ] Practice `typeof`.
- [ ] Understand null and undefined.
- [ ] Understand NaN.
- [ ] Learn var, let and const.
- [ ] Complete all coding challenges.
- [ ] Revise interview questions.

---

## Next Part

**Part 02: JavaScript Operators**

Topics:

- Arithmetic Operators
- Assignment Operators
- Comparison Operators
- Logical Operators
- Increment and Decrement
- String Concatenation
- Equality Operators
- Operator Precedence

---

**Author: Kishan Bairisal**
**Repository:** Developer Notes
**Course:** JavaScript from Basics to Advanced
