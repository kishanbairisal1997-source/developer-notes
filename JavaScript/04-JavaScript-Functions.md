# Functions in JavaScript

## 1. What Is a Function?

A function is a reusable block of code designed to perform a particular task.

**Why do we use functions?**
- Code reusability.
- Avoid repeating code.
- Make code easier to maintain.
- Keep programs organized.

**DRY:** Don't Repeat Yourself.

## 2. Function Declaration

A function declaration defines a function using the `function` keyword.

**Syntax:**

```javascript
function functionName() {
  // Code to execute
}
```

**Example:**

```javascript
function greet() {
  console.log("Hello Kishan!");
}
```

Defining a function does not execute it.

## 3. Calling a Function

To execute a function, we need to call it.

```javascript
function greet() {
  console.log("Hello Kishan!");
}

greet(); // Function call
```

Output:

```text
Hello Kishan!
```

A function can be called multiple times.

```javascript
function greet() {
  console.log("Welcome to JavaScript");
}

greet();
greet();
greet();
```

## 4. Function Parameters and Arguments

**Parameters:** Variables listed in the function definition.

**Arguments:** Actual values passed when calling the function.

```javascript
function add(a, b) {
  console.log(a + b);
}

add(10, 20);
```

Here:
- `a` and `b` are parameters.
- `10` and `20` are arguments.

Output:

```text
30
```

## 5. Return Statement

The `return` statement sends a value back from a function to its caller.

It also stops the function's execution.

```javascript
function add(a, b) {
  return a + b;
}

let result = add(10, 20);

console.log(result); // 30
```

### Console.log vs Return

| `console.log()` | `return` |
|---|---|
| Displays output in the console | Sends a value back |
| Does not return the displayed value | Makes the value available to the caller |
| Mainly used for debugging and displaying information | Used to produce results from functions |

**Important:** If a function does not explicitly return a value, it returns `undefined`.

## 6. Function Expression

A function expression means creating a function and assigning it to a variable.

```javascript
const add = function(a, b) {
  return a + b;
};

console.log(add(10, 20)); // 30
```

Here, the function is stored in the `add` variable.

**Difference:** A function declaration can generally be called before its definition because of hoisting. A function expression assigned to a `const` or `let` cannot be called before its initialization.

## 7. Anonymous Function

An anonymous function is a function without a name.

```javascript
const greet = function() {
  console.log("Hello Kishan!");
};

greet();
```

The function itself has no name, but it is stored in the `greet` variable.

## 8. Function Declaration vs Function Expression

| Function Declaration | Function Expression |
|---|---|
| Uses a function name | Can be anonymous |
| Created using `function` declaration syntax | Assigned to a variable |
| Can be called before its declaration | Cannot be called before initialization when assigned to `let` or `const` |

## 9. Quick Revision

| Concept | Meaning |
|---|---|
| Function | Reusable block of code |
| Function declaration | Defines a function |
| Function call | Executes a function |
| Parameter | Variable in function definition |
| Argument | Value passed during function call |
| Return | Sends a result back |
| Function expression | Function assigned to a variable |
| Anonymous function | Function without a name |
| DRY | Don't Repeat Yourself |

## 10. Practice Questions

1. Create a function to print your name.
2. Create a function that adds two numbers.
3. Create a function that returns the square of a number.
4. Create a function that checks whether a number is even or odd.
5. Explain the difference between parameters and arguments.
6. Explain the difference between `console.log()` and `return`.
7. What is a function expression?
8. What is an anonymous function?
9. What happens when a function does not return anything?
10. What is the difference between a function declaration and a function expression?

## Interview Points

- What is a function in JavaScript?
- Why do we use functions?
- What are parameters and arguments?
- What is the purpose of the `return` keyword?
- What is function hoisting?
- What is an anonymous function?
- What is the difference between function declaration and function expression?

