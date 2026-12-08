# **Part 16: Higher-Order Functions (HOF) in JavaScript**

## **1. What is a Higher-Order Function?**

A **Higher-Order Function (HOF)** is a function that:

1. Accepts another function as an argument.
2. Returns another function.

A function that accepts another function as an argument is the main concept in this part.

## **2. Simple Example**

```
function greet(name) {
  return `Hello, ${name}`;
}

function processUser(callback) {
  console.log(callback("Kishan"));
}

processUser(greet);
```

**Output:**

```
Hello, Kishan
```

Here:

- `processUser()` is the Higher-Order Function.
- `greet()` is passed as an argument.

## **3. Calculator Example**

Suppose Kishan wants to create a calculator that supports addition, subtraction, and multiplication.

```
const add = (a, b) => a + b;

const subs = (a, b) => Math.abs(a - b);

const mult = (a, b) => a * b;

const calculator = (num1, num2, operator) => {
  return operator(num1, num2);
};

console.log(calculator(5, 6, add));
console.log(calculator(5, 6, subs));
console.log(calculator(5, 6, mult));
```

**Output:**

```
11
1
30
```

Here:

- `calculator()` is the Higher-Order Function.
- `add()`, `subs()`, and `mult()` are callback functions.
- The calculator accepts a function and executes it.

## **4. Why Use Higher-Order Functions?**

- Reuse code.
- Avoid repeating logic.
- Make code flexible.
- Keep code clean and manageable.
- Pass different operations to the same function.

## **5. Real-World Example**

Imagine Kishan has a list of students and wants to print each student's name.

```
const students = ["Kishan", "Rahul", "Amit"];

students.forEach((name) => {
  console.log(name);
});
```

**Output:**

```
Kishan
Rahul
Amit
```

Here, `forEach()` is a Higher-Order Function because it accepts a callback function.

## **6. Practice Challenges**

1. Create a function that accepts another function and executes it.
2. Create a calculator using addition, subtraction, and multiplication callbacks.
3. Use `forEach()` to print all names from an array.
4. Create a function that accepts a callback to calculate the square of a number.

## **7. Interview Questions**

**Q1. What is a Higher-Order Function?**

A function that accepts another function as an argument or returns a function.

**Q2. Give examples of Higher-Order Functions.**

- `forEach()`
- `map()`
- `filter()`
- `reduce()`

**Q3. What is the difference between HOF and callback?**

- HOF: The function that accepts or returns another function.
- Callback: The function passed to another function or invoked by it.

**Q4. Why do we use Higher-Order Functions?**

To improve code reusability, flexibility, and readability.

## **8. Quick Revision**

- HOF means Higher-Order Function.
- HOF can accept another function as an argument.
- HOF can also return another function.
- Callback functions are passed to other functions.
- `forEach()`, `map()`, and `filter()` are common examples.

## **9. Cheat Sheet**

| Concept     | Meaning                                           |
| ----------- | ------------------------------------------------- |
| HOF         | Function that accepts or returns another function |
| Callback    | Function passed to another function               |
| `forEach()` | Executes callback for each element                |
| `map()`     | Creates a new transformed array                   |
| `filter()`  | Creates a new filtered array                      |
| `reduce()`  | Reduces array values to one result                |

**Remember:** HOF is the function that works with another function. A callback is the function passed to it.

