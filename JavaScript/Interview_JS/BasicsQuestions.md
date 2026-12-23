# JavaScript Interview Questions

## Q.1 What is JavaScript?

**Ans:** JavaScript is a programming language that adds interactivity and behavior to web pages.

---

## Q.2 What are the different data types present in JavaScript?

**Ans:** To know the type of a JavaScript variable, we can use the `typeof` operator.

### i. Primitive Data Type

**a. String:** It represents a series of characters and is written with quotes (single or double).

```javascript
var a = "kishan";
```

**b. Boolean:** It represents a logical entity and can have only two values: true or false.

```javascript
var a = True, b = False;
```

**c. Number:** It represents a number and can be written with or without decimals.

```javascript
var a = 23, b = 2.4;
```

**d. undefined:** When a variable is declared but not assigned the default value would be undefined.

```javascript
var a;
```

**e. Null:** The default value of Object.

```javascript
var a = Null, later a = {...};
```

**f. BigInt:** It can store large integers and is represented by adding “n” to an integer literal.

```javascript
var a = 123456789012345678;
```

**g. Symbol:** It is a new data type introduced in the ES6 version of JavaScript. It is used to store an anonymous and unique value.

```javascript
var symbol = Symbol('symbol');
```

### ii. Non Primitive Type

**Object:** Used to store collection of data.

**a. Object:** Collection of data in key value pair.

```javascript
var a = { name: "Kishan", age: 29 };
```

**b. Array:** Collection of ordered list.

```javascript
var a = ["Kishan", 29];
```

---

## Q.3 Explain Hoisting in JavaScript.

**Ans:** Hoisting is the default behaviour of JavaScript where all variable and function declarations are processed before code execution.

### Example 1: `var` Hoisting

```javascript
console.log(a); // undefined
var a = 10;
```

### Example 2: Function Hoisting

```javascript
greet(); // Hello World

function greet() {
    console.log("Hello World");
}
```

### Example 3: `let` and `const` Hoisting

`let` and `const` are hoisted but cannot be accessed before initialization (Temporal Dead Zone).

```javascript
console.log(a); // ReferenceError
let a = 10;

console.log(b); // ReferenceError
const b = 20;
```
## Q.4 Difference between “ == “ and “ === “ operators.
Ans : “==” is used to compare values whereas, “ === “ is used to compare both values and types.

## Q.5 What is NaN in JavaScript?**

**Ans:** NaN stands for **Not-a-Number**. It indicates a value that is not a legal number.

- `typeof NaN` returns `"number"`.
- `isNaN()` checks whether a value is NaN after converting it to a number.

```
isNaN("Hello"); // true
isNaN(345);     // false
isNaN("1");     // false
isNaN(true);    // false
isNaN(undefined); // true
```

## Q.6 Explain Pass by Value and Pass by Reference.**

**Ans:** In JavaScript, primitive data types are passed by value and non-primitive data types are passed by reference.

**1. Pass by Value (Primitive Data Types)**

A copy of the value is assigned to another variable. Changes to one variable do not affect the other.

```
var y = 234;
var z = y;

y = 23;

console.log(z); // 234
```

**2. Pass by Reference (Objects)**

When two variables share a reference to the same object, changes made through one variable are visible through the other.

```
var obj = { name: "Vivek" };
var obj2 = obj;

obj.name = "Akki";

console.log(obj2); // { name: "Akki" }
```

## Q.7 What is an Immediately Invoked Function Expression (IIFE)?**

**Ans:** An IIFE is a function that executes immediately after it is defined.

**Syntax:**

```
(function () {
    console.log("Hello Kishan");
})();
```

**Explanation:**

- First `()` converts the function into a function expression.
- Second `()` immediately invokes (executes) the function.

## Q.8 What is Strict Mode in JavaScript?**

**Ans:** Strict Mode is a feature introduced in ES5 that helps write safer JavaScript code by throwing errors for certain unsafe practices.

**Syntax:**

```
"use strict";

x = 10; // ReferenceError
```

**Characteristics of Strict Mode:**

1. Duplicate function parameters are not allowed.
2. Reserved keywords cannot be used as variable or function names.
3. Undeclared variables cannot be created.
4. Silent errors are converted into errors.
5. It can be enabled using `"use strict"` at the beginning of a script or function.

## Q.9 Explain Higher-Order Functions in JavaScript.**

**Ans:** Higher-Order Functions are functions that take other functions as arguments or return functions as their results.

**Example:**

```
function higherOrder(fn) {
    fn();
}

higherOrder(function() {
    console.log("Hello World");
});
```

## Q.10 Explain the&#x20;**`this`**&#x20;keyword in JavaScript.**

**Ans:** The `this` keyword refers to the object that is calling the function. Its value depends on how the function is invoked.

**Example 1: Global Context**

```
function doSomething() {
    console.log(this);
}

doSomething(); // Window object (in a browser, non-strict mode)
```

**Example 2: Object Method**

```
var obj = {
    name: "Vivek",
    getName: function() {
        console.log(this.name);
    }
};

obj.getName(); // Vivek
```

**Example 3: Different Object**

```
var obj = { name: "Vivek" };

var getName = function() {
    console.log(this.name);
};

var obj2 = { name: "Akshay", getName };

obj2.getName(); // Akshay
```
## Q.11 Explain&#x20;**`call()`**,&#x20;**`apply()`**, and&#x20;**`bind()`**&#x20;methods in JavaScript.**

**Ans:** These methods are used to control the value of `this` when calling a function.

**1.&#x20;**`call()` – Calls a function immediately and accepts arguments separately.

```
function greet(message) {
    return this.name + " " + message;
}

var obj = { name: "John" };

greet.call(obj, "is awesome"); // John is awesome
```

**2.&#x20;**`apply()` – Similar to `call()`, but accepts arguments as an array.

```
greet.apply(obj, ["is awesome"]); // John is awesome
```

**3.&#x20;**`bind()` – Returns a new function with `this` permanently bound to the specified object.

```
var newGreet = greet.bind(obj, "is awesome");

newGreet(); // John is awesome
```

**Remember:**

| Method    | Purpose                                   |
| --------- | ----------------------------------------- |
| `call()`  | Calls immediately; arguments separately.  |
| `apply()` | Calls immediately; arguments as an array. |
| `bind()`  | Returns a new function to call later.     |

## Q.12 What is Currying in JavaScript?**

**Ans:** Currying is a technique that converts a function with multiple arguments into a sequence of functions, each taking one argument at a time.

**Example:**

```
function add(a) {
    return function(b) {
        return a + b;
    };
}

add(3)(4); // Returns 7
```

**Remember:**

- Normal function: `add(a, b)`
- Curried function: `add(a)(b)`

Currying changes how a function is called, not what it does.

## Q.13 Explain Scope and Scope Chain in JavaScript.**

**Ans: Scope** determines where variables and functions can be accessed in JavaScript.

**Types of Scope:**

1. **Global Scope:** Variables declared outside functions can be accessed throughout the code.
2. **Function Scope:** Variables declared inside a function can only be accessed within that function.
3. **Block Scope:** Variables declared with `let` and `const` inside `{ }` can only be accessed within that block.

**Example:**

```
let global = "Hello";

function greet() {
    let message = "Kishan";

    console.log(global);  // Hello
    console.log(message); // Kishan
}

greet();
```

### **What is Scope Chain?**

**Ans:** Scope Chain is the process JavaScript uses to find a variable. If a variable is not found in the current scope, JavaScript searches in the outer scope until it finds the variable or reaches the global scope.

**Example:**

```
let a = 10;

function outer() {
    let b = 20;

    function inner() {
        let c = 30;
        console.log(a, b, c); // 10 20 30
    }

    inner();
}

outer();
```

**Remember:** JavaScript searches from the current scope to the outer scope and finally to the global scope.

## Q.14 What are Object Prototypes in JavaScript?

**Interview Definition:** A prototype is an object from which another object inherits properties and methods. JavaScript uses the **prototype chain** to find properties or methods that are not available directly on an object.

- Arrays inherit from `Array.prototype`.
- Dates inherit from `Date.prototype`.
- Plain objects inherit from `Object.prototype`.
- The prototype chain ends when it reaches `null`.

**Example:**
```javascript
const arr = [];

arr.push(2);

console.log(arr); // [2]
console.log(Object.getPrototypeOf(arr) === Array.prototype); // true
```

Here, `push()` is inherited from `Array.prototype`, so we can use it without defining it inside `arr`.

## Q.15 What are Callbacks in JavaScript?

**Interview Definition:** A callback is a function passed as an argument to another function and executed later when called.

**Example:**
```javascript
function greet(name) {
    console.log("Hello " + name);
}

function processUser(callback) {
    callback("Kishan");
}

processUser(greet); // Hello Kishan
```

**Remember:**
- A callback is passed as an argument to another function.
- It is executed when the receiving function calls it.
- Callbacks are commonly used in asynchronous operations like API calls, timers, and event handling.

## Q.16 What are the types of errors in JavaScript?

**Interview Definition:** JavaScript errors are mainly classified into two categories: Syntax Errors and Logical Errors.

1. **Syntax Error:** Occurs when code breaks JavaScript's syntax rules, preventing it from executing correctly.
2. **Logical Error:** Occurs when the code runs without errors but produces an incorrect result due to faulty logic.

**Example:**

```javascript
// Syntax Error
console.log("Hello";

// Logical Error
let a = 10;
let b = 5;

console.log(a - b); // 5 (incorrect if addition was expected)
```

**Remember:**
- Syntax errors are caused by incorrect code structure.
- Logical errors are caused by incorrect logic.
- Logical errors can be harder to identify because the code executes.

## Q.17 What is Memoization in JavaScript?

**Interview Definition:** Memoization is an optimization technique that stores the results of expensive function calls and reuses them when the same inputs occur again, avoiding repeated calculations.

**Example:**
```javascript
function memoizedAdd() {
    const cache = {};

    return function(num) {
        if (num in cache) {
            console.log("Cached value");
            return cache[num];
        }

        cache[num] = num + 256;
        return cache[num];
    };
}

const add = memoizedAdd();

console.log(add(20)); // 276 (calculated)
console.log(add(20)); // 276 (cached)
```

**Remember:**
- Memoization stores previously calculated results in a cache.
- It improves performance by avoiding repeated calculations.
- It is useful for expensive function calls.
- It saves execution time but consumes extra memory.

## Q.18 What is Recursion in JavaScript?

**Interview Definition:** Recursion is a programming technique in which a function calls itself repeatedly until a specified condition (base case) is met.

**Example:**
```javascript
function add(number) {
    if (number <= 0) {
        return 0; // Base case
    }

    return number + add(number - 1);
}

console.log(add(3)); // 6
```

**How it works:**
```text
add(3) = 3 + add(2)
       = 3 + 2 + add(1)
       = 3 + 2 + 1 + add(0)
       = 6
```

**Remember:**
- A recursive function calls itself.
- Every recursive function needs a base case to stop.
- Recursion is useful for problems that can be broken into smaller subproblems.

## Q.19 What is the use of a Constructor Function in JavaScript?

**Interview Definition:** A constructor function is used to create multiple objects with similar properties and methods using the `new` keyword.

**Example:**
```javascript
function Person(name, age, gender) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

const person1 = new Person("Kishan", 29, "male");
const person2 = new Person("Rahul", 25, "male");

console.log(person1);
console.log(person2);
```

**Remember:**
- Constructor functions act as templates for creating objects.
- Use the `new` keyword to create objects.
- `this` refers to the newly created object.
- Constructor names conventionally use PascalCase (e.g., `Person`).

## 20. What are Arrow Functions?

**Definition:** Arrow functions (ES6) are a shorter way to write function expressions using the `=>` syntax.

### Syntax

```javascript
// Normal Function
const add = function(a, b) {
    return a + b;
};

// Arrow Function
const addArrow = (a, b) => a + b;
```

### Arrow Function Rules

| Case | Rule | Example |
|---|---|---|
| One expression | Skip `{}` and `return` | `(a, b) => a + b` |
| One parameter | Skip `()` | `num => num * 2` |
| No parameters | Use `()` | `() => "Hi"` |
| Multiple statements | Use `{}` and `return` | `(a, b) => { return a + b; }` |
| Return an object | Wrap object in `()` | `() => ({ id: 1 })` |

### Difference in `this`

- Normal functions have their own `this`, determined by how they are called.
- Arrow functions do not have their own `this`; they inherit it from the surrounding scope.

```javascript
const person = {
    name: "Kishan",
    normal: function() {
        return this.name;
    },
    arrow: () => this.name
};

person.normal(); // "Kishan"
person.arrow();  // Outer scope's name
```

### Important Points

- Introduced in ES6.
- Cannot be used as constructors (`new`).
- Do not have their own `this` or `arguments`.
- Can be used as callbacks.
- Use rest parameters (`...args`) instead of `arguments`.
- Avoid arrow functions for object methods when you need `this` to refer to the object.

**React Native Example:**

```javascript
const numbers = [1, 2, 3];

const result = numbers.map(num => num * 2);

console.log(result); // [2, 4, 6]
```

## Q.21 What is the difference between `var`, `let`, and `const`?

- **`var`:** Used to declare variables (can be redeclared and reassigned).
- **`let`:** Used to declare variables that can be reassigned.
- **`const`:** Used to declare variables that cannot be reassigned.

## Q. What are Rest Parameters and the Spread Operator in JavaScript?

Both **Rest Parameters** and the **Spread Operator** were introduced in ES6. They use the same `...` syntax but serve different purposes.

### 1. Rest Parameter (`...`)

- Collects multiple function arguments into a single array.
- Used in function parameters.
- Must always be the last parameter.

```javascript
function add(...numbers) {
  return numbers.reduce((sum, num) => sum + num, 0);
}

console.log(add(10, 20, 30)); // 60
```

### 22. Spread Operator (`...`)

- Expands an array or object into individual elements or properties.
- Used to copy, merge, or pass array values to a function.

```javascript
const numbers = [10, 20, 30];

console.log(...numbers); // 10 20 30

const newNumbers = [...numbers, 40];
console.log(newNumbers); // [10, 20, 30, 40]
```

### Difference Between Rest and Spread

| Rest Parameter | Spread Operator |
|---|---|
| Collects values into an array. | Expands values from an array or object. |
| Used in function parameters. | Used in function calls, arrays, and objects. |

**Remember:**
- **Rest:** Collects values.
- **Spread:** Expands values.

**Q.23 How many ways can you create an object in JavaScript?**

JavaScript provides several ways to create objects. Here are six common approaches:

### **1. Object Literal**

```
const person = { name: "Kishan", age: 29 };
```

### **2. Using&#x20;**`new Object()`

```
const person = new Object();
person.name = "Kishan";
```

### **3. Using a Constructor Function**

```
function Person(name) {
  this.name = name;
}
const person = new Person("Kishan");
```

### **4. Using a Class**

```
class Person {
  constructor(name) {
    this.name = name;
  }
}
const person = new Person("Kishan");
```

### **5. Using&#x20;**`Object.create()`

```
const person = Object.create(null);
person.name = "Kishan";
```

### **6. Using a Factory Function**

```
function createPerson(name) {
  return { name: name };
}
const person = createPerson("Kishan");
```

**Remember:** Object literals are the simplest and most commonly used way to create objects in JavaScript.






