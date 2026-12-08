# **Part 21: Scope Chain and Lexical Scoping in JavaScript**

## **1. What is Scope in JavaScript?**

**Scope** defines where a variable or function can be accessed in JavaScript.

JavaScript has three main types of scope:

1. Global Scope
2. Function Scope
3. Block Scope

### **Global Scope**

A variable declared outside all functions and blocks has global scope.

```
let name = "Kishan";

function greet() {
  console.log(name);
}

greet();
```

**Output:**

```
Kishan
```

The `name` variable can be accessed inside the function.

### **Function Scope**

Variables declared inside a function are accessible only within that function.

```
function greet() {
  let message = "Hello Kishan";

  console.log(message);
}

greet();

console.log(message); // Error
```

**Output:**

```
Hello Kishan
ReferenceError
```

### **Block Scope**

Variables declared using `let` and `const` inside a block `{}` are accessible only within that block.

```
if (true) {
  let age = 29;
  const city = "Bengaluru";

  console.log(age);
  console.log(city);
}

console.log(age); // Error
```

**Output:**

```
29
Bengaluru
ReferenceError
```

## **2. What is Lexical Scoping?**

**Lexical Scoping** means that a function can access variables from the scope where it was defined.

An inner function can access variables from its outer function, but the outer function cannot access variables declared inside the inner function.

```
let a = "Hello";

function first() {
  let b = " Kishan";

  function second() {
    let c = " Welcome";

    console.log(a + b + c);
  }

  second();

  console.log(a + b);
}

first();
```

**Output:**

```
Hello Kishan Welcome
Hello Kishan
```

**Explanation:**

- `second()` can access `a`, `b`, and `c`.
- `first()` can access `a` and `b`.
- `first()` cannot access `c`.

## **3. What is the Scope Chain?**

The **Scope Chain** is the process JavaScript uses to find a variable.

When JavaScript cannot find a variable in the current scope, it checks the outer scope. It continues checking until it finds the variable or reaches the global scope.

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
```

**Output:**

```
60
```

JavaScript searches for variables in this order:

```
second() Scope
      ↓
first() Scope
      ↓
Global Scope
```

If a variable is not found in any accessible scope, JavaScript throws a `ReferenceError`.

## **4. Scope Chain Example**

```
let name = "Kishan";

function outer() {
  let age = 29;

  function inner() {
    let city = "Bengaluru";

    console.log(name);
    console.log(age);
    console.log(city);
  }

  inner();
}

outer();
```

**Output:**

```
Kishan
29
Bengaluru
```

The inner function can access variables from all its outer scopes.

## **5. Important Rules**

- Inner functions can access outer function variables.
- Outer functions cannot access inner function variables.
- JavaScript follows lexical scoping.
- Variables are searched from the current scope towards the outer scope.
- If a variable is not found, JavaScript throws a `ReferenceError`.
- Scope is determined by where a function is written, not where it is called.

## **6. Practice Questions**

1. What is scope in JavaScript?
2. What is the difference between global and function scope?
3. What is block scope?
4. What is lexical scoping?
5. What is the scope chain?
6. Can an inner function access its outer function variables?
7. Can an outer function access inner function variables?

### **Practice Code**

Predict the output:

```
let x = 10;

function first() {
  let y = 20;

  function second() {
    let z = 30;

    console.log(x + y + z);
  }

  second();
}

first();
```

## **7. Interview Questions**

**Q1. What is lexical scoping?**

Lexical scoping means a function can access variables based on where it is defined in the code.

**Q2. What is the scope chain?**

The scope chain is the mechanism JavaScript uses to find variables in the current and outer scopes.

**Q3. Can an inner function access global variables?**

Yes. Inner functions can access variables from their outer scopes, including global scope.

**Q4. Can an outer function access inner function variables?**

No. Variables declared inside an inner function are not accessible from the outer function.

## **8. Quick Revision**

| Concept         | Meaning                                               |
| --------------- | ----------------------------------------------------- |
| Global Scope    | Accessible throughout the relevant global environment |
| Function Scope  | Accessible inside the function                        |
| Block Scope     | Accessible inside the block                           |
| Lexical Scoping | Scope depends on where code is written                |
| Scope Chain     | Searches for variables in outer scopes                |

## **9. Cheat Sheet**

```
// Global Scope
let name = "Kishan";

// Function Scope
function greet() {
  let age = 29;
  console.log(name, age);
}

// Block Scope
if (true) {
  let city = "Bengaluru";
}

// Lexical Scoping
let a = 10;

function outer() {
  let b = 20;

  function inner() {
    let c = 30;

    console.log(a + b + c);
  }

  inner();
}

outer();

// Scope Chain:
// Inner Scope → Outer Scope → Global Scope
```

**Remember:**

- Scope = Where variables can be accessed.
- Lexical Scoping = Where a function is written determines its accessible outer scopes.
- Scope Chain = How JavaScript searches for variables.

