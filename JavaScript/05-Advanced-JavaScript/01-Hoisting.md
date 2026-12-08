# **Part 20: Hoisting in JavaScript**

## **1. What is Hoisting?**

Hoisting is JavaScript's behavior of setting up variable and function declarations before executing the code.

It allows JavaScript to know about declarations before reaching their actual position in the code.

**Important:** Declarations are not physically moved to the top of the code.

## **2. Creation Phase and Execution Phase**

JavaScript generally works in two phases:

1. **Creation Phase:** JavaScript creates the required memory bindings for variables and functions.
2. **Execution Phase:** JavaScript executes the code line by line.

## **3. Hoisting with&#x20;**`var`

Variables declared with `var` are initialized with `undefined` during setup.

```
console.log(myName);

var myName = "Kishan";

// Output:
// undefined
```

JavaScript handles it conceptually like this:

```
var myName;

console.log(myName);

myName = "Kishan";
```

## **4. Hoisting with&#x20;**`let`**&#x20;and&#x20;**`const`

Variables declared with `let` and `const` are also hoisted, but they are not initialized with `undefined`.

Accessing them before their declaration causes a `ReferenceError`.

```
console.log(myName);

let myName = "Kishan";

// ReferenceError
```

The period between entering the scope and executing the declaration is called the **Temporal Dead Zone (TDZ)**.

The same behavior applies to `const`.

```
console.log(age);

const age = 29;

// ReferenceError
```

## **5. Hoisting with Function Declarations**

Function declarations can be called before they appear in the code.

```
greet();

function greet() {
  console.log("Hello Kishan!");
}

// Output:
// Hello Kishan!
```

JavaScript makes the function declaration available during the creation phase.

## **6. Hoisting with Function Expressions**

Function expressions assigned to variables behave according to the variable declaration.

**Using&#x20;**`var`**:**

```
greet();

var greet = function () {
  console.log("Hello Kishan!");
};

// TypeError: greet is not a function
```

**Using&#x20;**`let`**:**

```
greet();

let greet = function () {
  console.log("Hello Kishan!");
};

// ReferenceError
```

## **7. Difference Between&#x20;**`var`**,&#x20;**`let`**, and&#x20;**`const`**&#x20;Hoisting**

| Declaration          | Hoisted? | Initial Value      | Before Declaration  |
| -------------------- | -------- | ------------------ | ------------------- |
| `var`                | Yes      | `undefined`        | Returns `undefined` |
| `let`                | Yes      | Uninitialized      | ReferenceError      |
| `const`              | Yes      | Uninitialized      | ReferenceError      |
| Function declaration | Yes      | Function available | Can be called       |

## **8. Practice Example**

Try to predict the output:

```
console.log(a);
var a = 10;

console.log(b);
let b = 20;

function showMessage() {
  console.log("Welcome Kishan");
}

showMessage();
```

**Remember:** The code stops at `console.log(b)` because accessing `b` before its declaration causes a `ReferenceError`.

## **9. Common Mistakes**

- Thinking `let` and `const` are not hoisted.
- Thinking JavaScript physically moves declarations to the top.
- Assuming `var`, `let`, and `const` behave the same way.
- Confusing `undefined` with `ReferenceError`.
- Confusing function declarations with function expressions.

## **10. Interview Questions**

1. What is hoisting in JavaScript?
2. What are the creation and execution phases?
3. Are `let` and `const` hoisted?
4. What is the Temporal Dead Zone?
5. What is the difference between function declaration and function expression?
6. Why does `var` return `undefined` before initialization?

## **11. Quick Revision**

- Hoisting is related to JavaScript's declaration setup.
- `var` is initialized with `undefined`.
- `let` and `const` remain uninitialized until their declaration executes.
- Accessing `let` or `const` before declaration causes `ReferenceError`.
- Function declarations can be called before their definition.
- Function expressions cannot be used before their variable is initialized.

## **12. Cheat Sheet**

| Concept              | Remember                                           |
| -------------------- | -------------------------------------------------- |
| Hoisting             | Declaration setup before execution                 |
| Creation Phase       | Memory bindings are created                        |
| Execution Phase      | Code runs line by line                             |
| `var`                | Hoisted with `undefined`                           |
| `let`                | Hoisted but in TDZ                                 |
| `const`              | Hoisted but in TDZ                                 |
| Function Declaration | Can be called before definition                    |
| Function Expression  | Depends on variable declaration                    |
| TDZ                  | Access before initialization causes ReferenceError |

**One-line revision:**

> `var` gives `undefined`, `let` and `const` give `ReferenceError` before declaration, and function declarations can be called before definition.

