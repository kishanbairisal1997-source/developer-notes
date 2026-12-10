# **Part 04: Callback Functions in JavaScript**

## **1. What is a Callback Function?**

A **callback function** is a function passed as an argument to another function.

The receiving function can execute the callback when needed.

```
function greet(name) {
  console.log(`Hello, ${name}`);
}

function userDetails(callback) {
  const name = "Kishan";
  callback(name);
}

userDetails(greet);
```

**Output:**

```
Hello, Kishan
```

Here:

- `greet` is the callback function.
- `userDetails` receives the callback.
- `callback(name)` executes the passed function.

## **2. Callback with Arrow Function**

We can also pass an arrow function directly.

```
function calculate(callback) {
  const a = 10;
  const b = 20;

  callback(a, b);
}

calculate((x, y) => {
  console.log(x + y);
});
```

**Output:**

```
30
```

## **3. Callback in Calculator Example**

```
const add = (a, b) => a + b;

const subtract = (a, b) => a - b;

const multiply = (a, b) => a * b;

const calculator = (num1, num2, callback) => {
  return callback(num1, num2);
};

console.log(calculator(5, 6, add));
console.log(calculator(5, 6, subtract));
console.log(calculator(5, 6, multiply));
```

**Output:**

```
11
-1
30
```

Here:

- `calculator` is a Higher-Order Function.
- `add`, `subtract`, and `multiply` are callback functions.

## **4. Callback with forEach()**

JavaScript's `forEach()` method accepts a callback function.

```
const names = ["Kishan", "Rahul", "Amit"];

names.forEach((name) => {
  console.log(name);
});
```

**Output:**

```
Kishan
Rahul
Amit
```

## **5. Callback vs Higher-Order Function**

| Callback Function                         | Higher-Order Function                                   |
| ----------------------------------------- | ------------------------------------------------------- |
| Passed as an argument to another function | Accepts a function as an argument or returns a function |
| Example: `add`                            | Example: `calculator`                                   |

## **6. Practice Challenges**

1. Create a function that accepts a callback and prints your name.
2. Create a calculator using callback functions for addition and multiplication.
3. Use `forEach()` to print all numbers from an array.
4. Create a callback that checks whether a number is even or odd.

## **7. Interview Questions**

**Q1. What is a callback function?**

A function passed as an argument to another function.

**Q2. Why do we use callbacks?**

To make functions reusable and allow another function to execute specific logic.

**Q3. Is a callback always asynchronous?**

No. A callback can be synchronous or asynchronous.

**Q4. What is the difference between a callback and a Higher-Order Function?**

A callback is the function passed to another function. A Higher-Order Function accepts or returns a function.

## **8. Quick Revision**

- Callback = Function passed as an argument.
- Higher-Order Function = Function that accepts or returns another function.
- `forEach()` uses callbacks.
- Callbacks help make code reusable.
- Callbacks can be synchronous or asynchronous.

## **9. Cheat Sheet**

| Concept                 | Example                      |
| ----------------------- | ---------------------------- |
| Callback function       | `function greet() {}`        |
| Passing callback        | `userDetails(greet)`         |
| Executing callback      | `callback()`                 |
| Arrow callback          | `() => console.log("Hello")` |
| Callback with arguments | `callback(a, b)`             |
| Array callback          | `arr.forEach(callback)`      |

**Remember:** A callback is simply a function that we pass to another function so that it can be called from there.

