# JavaScript – Part 04: Functions

## Table of Contents

1. Introduction to Functions
2. Function Declaration
3. Function Expression
4. Anonymous Functions
5. Arrow Functions
6. Parameters and Arguments
7. Return Statement
8. Default Parameters
9. Rest Parameters
10. Callback Functions
11. Higher-Order Functions
12. Scope in JavaScript
13. Lexical Scope
14. Closures
15. Immediately Invoked Function Expression (IIFE)
16. Pure and Impure Functions
17. Practical Examples
18. Practice Questions
19. Coding Challenges
20. Interview Questions
21. React Native Connection
22. Learning Checklist

---

## 1. Introduction to Functions

### What is a Function?

A function is a reusable block of code designed to perform a particular task.

Instead of writing the same code repeatedly, we can define a function once and call it whenever required.

### Real-World Example

Imagine that Kishan needs to display a welcome message multiple times.

**Without a Function:**

```javascript
console.log("Welcome Kishan!");
console.log("Welcome Kishan!");
console.log("Welcome Kishan!");
```

**Using a Function:**

```javascript
function welcomeMessage() {
    console.log("Welcome Kishan!");
}

welcomeMessage();
welcomeMessage();
welcomeMessage();
```

**Output:**

```text
Welcome Kishan!
Welcome Kishan!
Welcome Kishan!
```

### Advantages of Functions

- Code reusability
- Better code organization
- Easy debugging
- Reduced code duplication
- Improved readability
- Easier application maintenance

### Basic Function Syntax

```javascript
function functionName() {
    // Code to execute
}

functionName();
```

---

## 2. Function Declaration

A function declaration defines a function using the `function` keyword.

### Syntax

```javascript
function functionName() {
    // Function body
}
```

### Example

```javascript
function greet() {
    console.log("Hello Kishan!");
}

greet();
```

**Output:**

```text
Hello Kishan!
```

### Example: Developer Details

```javascript
function developerDetails() {
    console.log("Name: Kishan Bairisal");
    console.log("Role: React Native Developer");
    console.log("Experience: 4.5+ Years");
}

developerDetails();
```

**Output:**

```text
Name: Kishan Bairisal
Role: React Native Developer
Experience: 4.5+ Years
```

### Function Hoisting

Function declarations can be called before their definition because they are hoisted.

```javascript
greet();

function greet() {
    console.log("Hello Kishan!");
}
```

**Output:**

```text
Hello Kishan!
```

**Important:** Function declarations are hoisted with their function body, so they can be called before their declaration in the same scope.

---

## 3. Function Expression

A function expression stores a function inside a variable.

### Syntax

```javascript
const variableName = function() {
    // Function body
};
```

### Example

```javascript
const greet = function() {
    console.log("Hello Kishan!");
};

greet();
```

**Output:**

```text
Hello Kishan!
```

### Example: Calculate Salary

```javascript
const calculateSalary = function() {
    let monthlySalary = 93000;

    console.log("Monthly Salary:", monthlySalary);
};

calculateSalary();
```

**Output:**

```text
Monthly Salary: 93000
```

### Function Declaration vs Function Expression

| Function Declaration | Function Expression |
|---|---|
| Defined using the function keyword | Function assigned to a variable |
| Can be called before its declaration | Cannot be called before the variable is initialized |
| Function declaration is hoisted | Behavior depends on the variable declaration |
| Has a function name | Can be anonymous or named |

---

## 4. Anonymous Functions

An anonymous function is a function without a name.

It is commonly used as a function expression or callback.

### Example

```javascript
const greet = function() {
    console.log("Hello Kishan!");
};

greet();
```

The function itself does not have a name. It is stored in the `greet` variable.

### Anonymous Function as a Callback

```javascript
setTimeout(function() {
    console.log("JavaScript is interesting!");
}, 2000);
```

**Output after approximately 2 seconds:**

```text
JavaScript is interesting!
```

### Important

Anonymous functions are commonly used in:

- Event handlers
- Callback functions
- Array methods
- Asynchronous operations

---

## 5. Arrow Functions

Arrow functions provide a shorter syntax for writing functions.

They were introduced in ES6 (ECMAScript 2015).

### Syntax

```javascript
const functionName = () => {
    // Function body
};
```

### Example

**Traditional Function:**

```javascript
function greet() {
    console.log("Hello Kishan!");
}

greet();
```

**Arrow Function:**

```javascript
const greet = () => {
    console.log("Hello Kishan!");
};

greet();
```

**Output:**

```text
Hello Kishan!
```

### Arrow Function with One Parameter

Parentheses can be omitted when there is exactly one simple parameter.

```javascript
const greet = name => {
    console.log(`Hello ${name}!`);
};

greet("Kishan");
```

**Output:**

```text
Hello Kishan!
```

### Arrow Function with Multiple Parameters

```javascript
const addNumbers = (a, b) => {
    console.log(a + b);
};

addNumbers(10, 20);
```

**Output:**

```text
30
```

### Arrow Function with Implicit Return

When an arrow function contains a single expression, curly braces and the `return` keyword can be omitted.

```javascript
const addNumbers = (a, b) => a + b;

console.log(addNumbers(10, 20));
```

**Output:**

```text
30
```

### Arrow Function Returning an Object

Wrap the object in parentheses to return it implicitly.

```javascript
const getDeveloper = () => ({
    name: "Kishan Bairisal",
    role: "React Native Developer"
});

console.log(getDeveloper());
```

**Output:**

```text
{
    name: "Kishan Bairisal",
    role: "React Native Developer"
}
```

### Arrow Function vs Regular Function

| Regular Function | Arrow Function |
|---|---|
| Uses `function` keyword | Uses `=>` |
| Has its own `this` based on how it is called | Inherits `this` from surrounding scope |
| Can be used as a constructor with `new` | Cannot be used as a constructor |
| Has its own `arguments` object | Does not have its own `arguments` object |
| Supports `call`, `apply`, and `bind` for setting `this` | These methods cannot change its lexical `this` |

**Important:** Arrow functions are not simply shorter regular functions. Their behavior with `this`, `arguments`, and constructors is different.

---

## 6. Parameters and Arguments

### What are Parameters?

Parameters are variables defined in a function declaration or expression.

### What are Arguments?

Arguments are the actual values passed when calling a function.

### Example

```javascript
function greet(name) {
    console.log(`Hello ${name}!`);
}

greet("Kishan");
```

Here:

- `name` is a parameter.
- `"Kishan"` is an argument.

**Output:**

```text
Hello Kishan!
```

### Multiple Parameters

```javascript
function developerDetails(name, role, experience) {
    console.log("Name:", name);
    console.log("Role:", role);
    console.log("Experience:", experience);
}

developerDetails("Kishan", "React Native Developer", 4.5);
```

**Output:**

```text
Name: Kishan
Role: React Native Developer
Experience: 4.5
```

### Example: Addition Function

```javascript
function addNumbers(a, b) {
    console.log(a + b);
}

addNumbers(10, 20);
addNumbers(50, 100);
addNumbers(5, 15);
```

**Output:**

```text
30
150
20
```

### Important

JavaScript does not require you to declare parameter types.

```javascript
function displayValue(value) {
    console.log(value);
}

displayValue("Kishan");
displayValue(100);
displayValue(true);
```

The same function can receive different types of values.

---

## 7. Return Statement

The `return` statement sends a value back from a function to the place where it was called.

### Example Without Return

```javascript
function addNumbers(a, b) {
    console.log(a + b);
}

let result = addNumbers(10, 20);

console.log(result);
```

**Output:**

```text
30
undefined
```

The function prints the result but does not return it.

### Example With Return

```javascript
function addNumbers(a, b) {
    return a + b;
}

let result = addNumbers(10, 20);

console.log(result);
```

**Output:**

```text
30
```

### Example: Calculate Total Salary

```javascript
function calculateAnnualSalary(monthlySalary) {
    return monthlySalary * 12;
}

const annualSalary = calculateAnnualSalary(93000);

console.log("Annual Salary:", annualSalary);
```

**Output:**

```text
Annual Salary: 1116000
```

### Return Stops Function Execution

```javascript
function checkAge(age) {
    if (age >= 18) {
        return "Eligible";
    }

    return "Not Eligible";
}

console.log(checkAge(29));
```

**Output:**

```text
Eligible
```

### Important Points

- `return` sends a value back to the caller.
- Code after `return` in the same execution path is not executed.
- If a function has no explicit return statement, it returns `undefined`.
- A function can return strings, numbers, Booleans, arrays, objects, and other values.

---

## 8. Default Parameters

Default parameters allow you to assign default values to function parameters.

If an argument is missing or `undefined`, the default value is used.

### Example

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}!`);
}

greet("Kishan");
greet();
```

**Output:**

```text
Hello Kishan!
Hello Guest!
```

### Example: Default Technology

```javascript
function developerDetails(
    name = "Kishan",
    technology = "React Native"
) {
    console.log(`${name} is learning ${technology}`);
}

developerDetails();
developerDetails("Kishan", "JavaScript");
```

**Output:**

```text
Kishan is learning React Native
Kishan is learning JavaScript
```

### Important: null vs undefined

A default parameter is used when the argument is omitted or explicitly passed as `undefined`, but not when it is `null`.

```javascript
function greet(name = "Guest") {
    console.log(name);
}

greet();
greet(undefined);
greet(null);
```

**Output:**

```text
Guest
Guest
null
```

---

## 9. Rest Parameters

Rest parameters allow a function to accept multiple arguments and collect them into an array.

They use three dots (`...`).

### Syntax

```javascript
function functionName(...parameters) {
    // Code
}
```

### Example

```javascript
function addNumbers(...numbers) {
    console.log(numbers);
}

addNumbers(10, 20, 30, 40, 50);
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

### Example: Calculate Total

```javascript
function calculateTotal(...numbers) {
    let total = 0;

    for (const number of numbers) {
        total += number;
    }

    return total;
}

console.log(calculateTotal(10, 20, 30));
console.log(calculateTotal(100, 200, 300, 400));
```

**Output:**

```text
60
1000
```

### Rest Parameter with Normal Parameters

```javascript
function developerDetails(name, ...skills) {
    console.log("Name:", name);
    console.log("Skills:", skills);
}

developerDetails(
    "Kishan",
    "JavaScript",
    "React",
    "React Native"
);
```

**Output:**

```text
Name: Kishan
Skills: ["JavaScript", "React", "React Native"]
```

**Important Rules:**

- A function can have only one rest parameter.
- The rest parameter must be the last parameter.
- Rest parameters collect arguments into an array.

---

## 10. Callback Functions

### What is a Callback Function?

A callback is a function passed as an argument to another function so that it can be called by that function.

### Example

```javascript
function greet(name) {
    console.log(`Hello ${name}!`);
}

function processUser(callback) {
    callback("Kishan");
}

processUser(greet);
```

**Output:**

```text
Hello Kishan!
```

Here:

- `greet` is the callback function.
- `processUser` receives the callback.
- `callback("Kishan")` executes the passed function.

### Example: Callback with Anonymous Function

```javascript
function calculate(a, b, callback) {
    const result = a + b;

    callback(result);
}

calculate(10, 20, function(result) {
    console.log("Result:", result);
});
```

**Output:**

```text
Result: 30
```

### Example: Callback with Arrow Function

```javascript
function calculate(a, b, callback) {
    callback(a + b);
}

calculate(10, 20, (result) => {
    console.log(result);
});
```

**Output:**

```text
30
```

### Example: setTimeout Callback

```javascript
setTimeout(() => {
    console.log("Hello Kishan!");
}, 2000);
```

**Output after approximately 2 seconds:**

```text
Hello Kishan!
```

### Synchronous and Asynchronous Callbacks

**Synchronous Callback:**

A callback that executes during the current operation.

```javascript
function processData(callback) {
    console.log("Processing started");

    callback();

    console.log("Processing completed");
}

processData(() => {
    console.log("Callback executed");
});
```

**Output:**

```text
Processing started
Callback executed
Processing completed
```

**Asynchronous Callback:**

A callback that executes later, after an asynchronous operation completes.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Callback executed");
}, 1000);

console.log("End");
```

**Output:**

```text
Start
End
Callback executed
```

---

## 11. Higher-Order Functions

### What is a Higher-Order Function?

A higher-order function is a function that does at least one of the following:

1. Accepts another function as an argument.
2. Returns another function.

### Example: Function as an Argument

```javascript
function greet(name) {
    return `Hello ${name}!`;
}

function displayMessage(callback) {
    console.log(callback("Kishan"));
}

displayMessage(greet);
```

**Output:**

```text
Hello Kishan!
```

### Example: Function Returning Another Function

```javascript
function outerFunction() {
    return function() {
        console.log("Inner Function Executed");
    };
}

const result = outerFunction();

result();
```

**Output:**

```text
Inner Function Executed
```

### Common JavaScript Higher-Order Functions

- `map()`
- `filter()`
- `reduce()`
- `forEach()`
- `find()`
- `some()`
- `every()`
- `sort()` with a comparison callback

### Example: map()

`map()` creates a new array by transforming each element of the original array.

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubledNumbers = numbers.map((number) => {
    return number * 2;
});

console.log(doubledNumbers);
```

**Output:**

```text
[2, 4, 6, 8, 10]
```

### Example: filter()

`filter()` creates a new array containing elements that satisfy a condition.

```javascript
const numbers = [10, 15, 20, 25, 30];

const evenNumbers = numbers.filter((number) => {
    return number % 2 === 0;
});

console.log(evenNumbers);
```

**Output:**

```text
[10, 20, 30]
```

### Example: reduce()

`reduce()` processes array elements and combines them into a single accumulated result.

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce((sum, number) => {
    return sum + number;
}, 0);

console.log(total);
```

**Output:**

```text
100
```

### Example: forEach()

`forEach()` executes a callback for each array element. It does not create a new array.

```javascript
const skills = ["JavaScript", "React", "React Native"];

skills.forEach((skill) => {
    console.log(skill);
});
```

**Output:**

```text
JavaScript
React
React Native
```

### Example: find()

`find()` returns the first element that satisfies the condition. If no element matches, it returns `undefined`.

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.find((number) => number > 20);

console.log(result);
```

**Output:**

```text
30
```

---

## 12. Scope in JavaScript

### What is Scope?

Scope determines where variables and functions can be accessed in a JavaScript program.

JavaScript has different types of scope.

1. Global Scope
2. Function Scope
3. Block Scope
4. Module Scope

### 12.1 Global Scope

A variable declared in the global scope can generally be accessed throughout the relevant script or module.

```javascript
const developerName = "Kishan Bairisal";

function greet() {
    console.log(developerName);
}

greet();

console.log(developerName);
```

**Output:**

```text
Kishan Bairisal
Kishan Bairisal
```

### 12.2 Function Scope

Variables declared inside a function are accessible within that function and its nested scopes.

```javascript
function developerDetails() {
    const name = "Kishan";

    console.log(name);
}

developerDetails();

// console.log(name); // ReferenceError
```

The variable `name` cannot be accessed outside the function.

### 12.3 Block Scope

Variables declared using `let` and `const` inside a block are accessible only within that block and its nested scopes.

```javascript
if (true) {
    let city = "Bengaluru";
    const role = "React Native Developer";

    console.log(city);
    console.log(role);
}

// console.log(city); // ReferenceError
```

### var vs let vs const Scope

```javascript
if (true) {
    var name = "Kishan";
    let city = "Bengaluru";
    const role = "React Native Developer";
}

console.log(name);

// console.log(city); // ReferenceError
// console.log(role); // ReferenceError
```

`var` is not block-scoped. It is function-scoped or global-scoped depending on where it is declared.

### 12.4 Module Scope

In JavaScript modules, top-level variables and functions belong to the module scope unless explicitly exported.

This helps prevent unrelated files from accidentally sharing the same top-level variables.

---

## 13. Lexical Scope

### What is Lexical Scope?

Lexical scope means that a function can access variables from the scope in which it was defined.

A nested function can access variables from its outer function.

### Example

```javascript
const developerName = "Kishan";

function outerFunction() {
    const role = "React Native Developer";

    function innerFunction() {
        console.log(developerName);
        console.log(role);
    }

    innerFunction();
}

outerFunction();
```

**Output:**

```text
Kishan
React Native Developer
```

### Important

JavaScript resolves variables by looking through the current scope and then its outer lexical scopes.

This is known as the **scope chain**.

---

## 14. Closures

### What is a Closure?

A closure is created when a function remembers and can access variables from its outer lexical scope, even after that outer function has finished executing.

### Example

```javascript
function outerFunction() {
    const name = "Kishan";

    function innerFunction() {
        console.log(name);
    }

    return innerFunction;
}

const result = outerFunction();

result();
```

**Output:**

```text
Kishan
```

The inner function remembers the `name` variable even after `outerFunction()` has completed.

### Example: Counter Using Closure

```javascript
function createCounter() {
    let count = 0;

    return function() {
        count++;
        console.log(count);
    };
}

const counter = createCounter();

counter();
counter();
counter();
```

**Output:**

```text
1
2
3
```

### How Does It Work?

1. `createCounter()` creates a local variable named `count`.
2. It returns an inner function.
3. The returned function retains access to `count`.
4. Every time `counter()` executes, the same variable is updated.

### Example: Private Variable

```javascript
function createBankAccount() {
    let balance = 1000;

    return {
        deposit(amount) {
            balance += amount;
            console.log("Balance:", balance);
        },

        getBalance() {
            return balance;
        }
    };
}

const account = createBankAccount();

account.deposit(500);

console.log(account.getBalance());
```

**Output:**

```text
Balance: 1500
1500
```

The `balance` variable cannot be accessed directly from outside the closure.

### Real-World Uses of Closures

- Data privacy
- Maintaining state
- Function factories
- Event handlers
- Callbacks
- Memoization
- Maintaining values between function calls

---

## 15. Immediately Invoked Function Expression (IIFE)

### What is an IIFE?

An IIFE is a function expression that executes immediately after it is defined.

### Syntax

```javascript
(function() {
    // Code
})();
```

### Example

```javascript
(function() {
    console.log("Hello Kishan!");
})();
```

**Output:**

```text
Hello Kishan!
```

### IIFE with Parameters

```javascript
(function(name) {
    console.log(`Welcome ${name}!`);
})("Kishan");
```

**Output:**

```text
Welcome Kishan!
```

### Arrow Function IIFE

```javascript
(() => {
    console.log("JavaScript Learning Started");
})();
```

**Output:**

```text
JavaScript Learning Started
```

### Why Use IIFE?

- Creates a separate function scope.
- Helps avoid introducing variables into the surrounding scope.
- Can execute initialization logic immediately.

**Note:** Modern JavaScript modules also provide their own scope, so IIFEs are less necessary for many use cases today.

---

## 16. Pure and Impure Functions

### 16.1 Pure Function

A pure function:

- Returns the same output for the same input.
- Does not modify external state.
- Does not cause observable side effects.

**Example:**

```javascript
function addNumbers(a, b) {
    return a + b;
}

console.log(addNumbers(10, 20));
console.log(addNumbers(10, 20));
```

**Output:**

```text
30
30
```

### 16.2 Impure Function

An impure function may depend on or modify external state, or produce side effects.

**Example:**

```javascript
let total = 0;

function addToTotal(value) {
    total += value;

    return total;
}

console.log(addToTotal(10));
console.log(addToTotal(20));
```

**Output:**

```text
10
30
```

The result depends on the external variable `total`.

### Difference

| Pure Function | Impure Function |
|---|---|
| Same input produces same output | Output may depend on external state |
| Does not modify external state | May modify external state |
| No observable side effects | May produce side effects |
| Easier to test | May require additional setup for testing |

---

## 17. Practical Examples

### Example 1: Calculate Total Price

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

const total = calculateTotal(500, 3);

console.log("Total Price:", total);
```

**Output:**

```text
Total Price: 1500
```

### Example 2: Find the Largest Number

```javascript
function findLargest(a, b, c) {
    if (a >= b && a >= c) {
        return a;
    } else if (b >= a && b >= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findLargest(10, 50, 30));
```

**Output:**

```text
50
```

### Example 3: Reverse a String

```javascript
function reverseString(value) {
    return value.split("").reverse().join("");
}

console.log(reverseString("Kishan"));
```

**Output:**

```text
nahsiK
```

### Example 4: Check Palindrome

A palindrome is a word that reads the same forward and backward.

```javascript
function isPalindrome(value) {
    const reversed = value.split("").reverse().join("");

    return value === reversed;
}

console.log(isPalindrome("madam"));
console.log(isPalindrome("kishan"));
```

**Output:**

```text
true
false
```

### Example 5: Count Array Elements

```javascript
function countElements(items) {
    return items.length;
}

const skills = [
    "JavaScript",
    "React",
    "React Native"
];

console.log(countElements(skills));
```

**Output:**

```text
3
```

### Example 6: Filter Experienced Developers

```javascript
const developers = [
    { name: "Amit", experience: 2 },
    { name: "Kishan", experience: 4.5 },
    { name: "Rahul", experience: 5 },
    { name: "Vishal", experience: 1 }
];

const experiencedDevelopers = developers.filter((developer) => {
    return developer.experience >= 4;
});

console.log(experiencedDevelopers);
```

**Output:**

```text
[
    { name: "Kishan", experience: 4.5 },
    { name: "Rahul", experience: 5 }
]
```

---

## 18. Practice Questions

### Basic Questions

1. What is a function in JavaScript?
2. Why do we use functions?
3. What is a function declaration?
4. What is a function expression?
5. What is an anonymous function?
6. What is an arrow function?
7. What is the difference between parameters and arguments?
8. What is the purpose of the return statement?
9. What are default parameters?
10. What are rest parameters?
11. What is a callback function?
12. What is a higher-order function?
13. What is function scope?
14. What is block scope?
15. What is lexical scope?
16. What is a closure?
17. What is an IIFE?
18. What is a pure function?
19. What is an impure function?
20. What is the difference between `map()` and `forEach()`?

---

## 19. Coding Challenges

Try solving these problems without looking at the examples above.

### Challenge 1: Greeting Function

Create a function that accepts a name and prints a welcome message.

**Expected Output:**

```text
Welcome Kishan!
```

### Challenge 2: Addition Function

Create a function that accepts two numbers and returns their sum.

### Challenge 3: Even or Odd

Create a function that accepts a number and returns whether it is even or odd.

### Challenge 4: Find the Largest Number

Create a function that accepts three numbers and returns the largest.

### Challenge 5: Factorial

Create a function that calculates the factorial of a number.

Example:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

### Challenge 6: Reverse a String

Create a function that accepts a string and returns its reverse.

### Challenge 7: Array Sum

Create a function that accepts an array and returns the sum of all its elements.

### Challenge 8: Filter Even Numbers

Given an array, return a new array containing only even numbers using `filter()`.

### Challenge 9: Double Array Values

Given an array, return a new array with every value multiplied by 2 using `map()`.

### Challenge 10: Calculate Total Using Rest Parameters

Create a function that accepts any number of numeric arguments and returns their total.

### Challenge 11: Callback Function

Create a function that accepts two numbers and a callback. Pass their sum to the callback.

### Challenge 12: Closure Counter

Create a counter using closures. Every time the returned function is called, increase the count by one.

### Challenge 13: Developer Object

Create a function that accepts a developer's name, role, and experience and returns an object containing those details.

### Challenge 14: Function Returning a Function

Create a function that returns another function. Call the returned function and display a message.

---

## 20. Interview Questions

| Question | Short Answer |
|---|---|
| What is a function? | A reusable block of code designed to perform a task. |
| What is function declaration? | A function defined using the `function` keyword. |
| What is function expression? | A function assigned to a variable. |
| What is an arrow function? | A shorter function syntax introduced in ES6. |
| What are parameters? | Variables listed in a function definition. |
| What are arguments? | Actual values passed to a function. |
| What does return do? | Sends a value back to the caller. |
| What is a callback? | A function passed to another function. |
| What is a higher-order function? | A function that accepts or returns another function. |
| What is a closure? | A function that retains access to its outer lexical scope. |
| What is lexical scope? | Scope determined by where code is written. |
| What is an IIFE? | A function expression that executes immediately. |
| What is a pure function? | A function that produces the same output for the same input without side effects. |
| What are rest parameters? | Parameters that collect multiple arguments into an array. |
| What are default parameters? | Default values used when an argument is omitted or undefined. |
| Does an arrow function have its own `this`? | No, it inherits `this` from its surrounding scope. |
| Can an arrow function be used with `new`? | No. |
| What is function hoisting? | Function declarations can be called before their declaration. |
| Difference between map and forEach? | `map()` returns a new array; `forEach()` returns undefined. |

---

## 21. React Native Connection

Functions are one of the most important concepts in React Native development.

You use functions for:

- Handling button clicks
- Managing component logic
- Processing API responses
- Updating application state
- Form validation
- Rendering lists
- Reusing business logic
- Handling navigation actions

### Example 1: Button Event Handler

```jsx
import React from "react";
import { View, Button } from "react-native";

const App = () => {
    const handlePress = () => {
        console.log("Hello Kishan!");
    };

    return (
        <View>
            <Button
                title="Click Me"
                onPress={handlePress}
            />
        </View>
    );
};

export default App;
```

**Explanation:**

- `handlePress` is an arrow function.
- `onPress` receives the function reference.
- The function executes when the button is pressed.

**Important:** Use `onPress={handlePress}`, not `onPress={handlePress()}`, when you want the function to execute after the button is pressed rather than during rendering.

### Example 2: State Update Function

```jsx
import React, { useState } from "react";
import { View, Text, Button } from "react-native";

const App = () => {
    const [count, setCount] = useState(0);

    const incrementCount = () => {
        setCount(previousCount => previousCount + 1);
    };

    return (
        <View>
            <Text>Count: {count}</Text>

            <Button
                title="Increment"
                onPress={incrementCount}
            />
        </View>
    );
};

export default App;
```

**Explanation:**

- `incrementCount` handles the button action.
- `setCount` updates the state.
- The updater callback receives the previous state value.

### Example 3: Reusable Validation Function

```javascript
const validateEmail = (email) => {
    if (!email) {
        return "Email is required";
    }

    if (!email.includes("@")) {
        return "Invalid email";
    }

    return "";
};

console.log(validateEmail("kishan@example.com"));
```

### Example 4: Processing API Data

```javascript
const users = [
    { id: 1, name: "Amit", isActive: true },
    { id: 2, name: "Kishan", isActive: true },
    { id: 3, name: "Rahul", isActive: false }
];

const activeUsers = users.filter((user) => user.isActive);

console.log(activeUsers);
```

**Output:**

```text
[
    { id: 1, name: "Amit", isActive: true },
    { id: 2, name: "Kishan", isActive: true }
]
```

### Example 5: Reusable API Function

```javascript
const getUserDetails = async (userId) => {
    try {
        const response = await fetch(
            `https://jsonplaceholder.typicode.com/users/${userId}`
        );

        if (!response.ok) {
            throw new Error("Failed to fetch user");
        }

        const data = await response.json();

        return data;
    } catch (error) {
        console.log(error.message);
        return null;
    }
};

getUserDetails(1).then((user) => {
    console.log(user);
});
```

**Explanation:**

- `async` declares an asynchronous function.
- `await` waits for a Promise to settle.
- `try...catch` handles errors.
- The function returns the API data or `null`.

---

## 22. Learning Checklist

- [ ] Understand function declarations.
- [ ] Understand function expressions.
- [ ] Practice anonymous functions.
- [ ] Learn arrow functions.
- [ ] Understand parameters and arguments.
- [ ] Practice return statements.
- [ ] Learn default parameters.
- [ ] Understand rest parameters.
- [ ] Practice callback functions.
- [ ] Understand higher-order functions.
- [ ] Practice map, filter, reduce and forEach.
- [ ] Understand global, function and block scope.
- [ ] Learn lexical scope.
- [ ] Understand closures.
- [ ] Practice IIFE.
- [ ] Understand pure and impure functions.
- [ ] Complete all coding challenges.
- [ ] Revise interview questions.
- [ ] Practice React Native event handlers.


**Author:** Kishan Bairisal  
**Repository:** Developer Notes  
**Course:** JavaScript from Basics to Advanced
