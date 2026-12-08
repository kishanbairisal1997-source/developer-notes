# **Part 21: Scope Chain and Lexical Scoping in JavaScript**

## **1. What is Scope?**

Scope defines where a variable or function can be accessed in JavaScript.

JavaScript has three main types of scope:

1. **Global Scope:** Accessible throughout the program.
2. **Function Scope:** Accessible inside the function where it is declared.
3. **Block Scope:** Accessible inside the `{ }` block where it is declared using `let` or `const`.

```
let name = "Kishan"; // Global Scope

function greet() {
  let message = "Hello"; // Function Scope

  if (true) {
    let age = 29; // Block Scope
    console.log(age);
  }

  console.log(message);
}

greet();

console.log(name);
```

## **2. What is Lexical Scoping?**

Lexical scoping means an inner function can access variables from its outer function based on where the function is written.

**Important:** Inner functions can access outer variables, but outer functions cannot access variables declared inside inner functions.

```
let a = "Hello Kishan";

function first() {
  let b = " How are you?";

  function second() {
    let c = " I am fine.";

    console.log(a + b + c);
  }

  second();

  console.log(a + b);
}

first();
```

**Output:**

```
Hello Kishan How are you? I am fine.
Hello Kishan How are you?
```

## **3. What is Scope Chain?**

The scope chain is the process JavaScript uses to find a variable.

When JavaScript cannot find a variable in the current scope, it searches in the outer scope.

It continues searching until it finds the variable or reaches the global scope.

```
let name = "Kishan";

function first() {
  let age = 29;

  function second() {
    let city = "Bengaluru";

    console.log(name);
    console.log(age);
    console.log(city);
  }

  second();
}

first();
```

**Output:**

```
Kishan
29
Bengaluru
```

JavaScript searches in this order:

1. Current scope (`second`)
2. Outer scope (`first`)
3. Global scope

## **4. Understanding Scope Chain with an Example**

```
let a = 10;

function first() {
  let b = 20;

  function second() {
    let c = 30;

    console.log(a + b + c);
  }

  second();
}

first();

// Output: 60
```

JavaScript finds:

- `c` inside `second()`.
- `b` inside `first()`.
- `a` inside the global scope.

## **5. Important Rules**

- Inner functions can access outer function variables.
- Outer functions cannot access inner function variables.
- JavaScript searches for variables through the scope chain.
- Scope is determined by where functions are written, not where they are called.
- Variables declared with `let` and `const` have block scope.
- Variables declared with `var` have function scope.

## **6. Common Mistakes**

- Confusing scope chain with the call stack.
- Thinking outer functions can access inner function variables.
- Thinking scope depends on where a function is called.
- Assuming `var` has block scope.
- Forgetting that JavaScript searches outer scopes when a variable is not found locally.

## **7. Interview Questions**

1. What is scope in JavaScript?
2. What are the three main types of scope?
3. What is lexical scoping?
4. What is a scope chain?
5. Can an inner function access outer function variables?
6. Can an outer function access inner function variables?
7. What is the difference between function scope and block scope?
8. Does JavaScript scope depend on where a function is declared or called?

## **8. Quick Revision**

- Scope defines where variables can be accessed.
- Global scope is accessible throughout the program.
- Function scope belongs to a function.
- Block scope belongs to a `{ }` block.
- Lexical scoping allows inner functions to access outer variables.
- Scope chain searches for variables from inner scope to outer scope.
- Outer functions cannot directly access inner function variables.

## **9. Cheat Sheet**

| Concept         | Remember                                |
| --------------- | --------------------------------------- |
| Scope           | Where variables can be accessed         |
| Global Scope    | Accessible throughout the program       |
| Function Scope  | Accessible inside a function            |
| Block Scope     | Accessible inside `{ }`                 |
| Lexical Scoping | Inner function accesses outer variables |
| Scope Chain     | Searches variables in outer scopes      |
| Inner Function  | Can access outer variables              |
| Outer Function  | Cannot access inner variables           |
| `var`           | Function scoped                         |
| `let` / `const` | Block scoped                            |

**One-line revision:**

> Lexical scoping defines variable access based on where functions are written, and the scope chain helps JavaScript find variables by searching from the current scope to outer scopes.

