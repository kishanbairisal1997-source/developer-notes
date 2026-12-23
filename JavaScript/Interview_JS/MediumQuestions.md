###  Medium label JS inteview Quetions

## 1. What are Arrow Functions?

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

## Q.2 What is the difference between `var`, `let`, and `const`?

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

**Q.3 How many ways can you create an object in JavaScript?**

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

## Q.4 What is the use of Promises in JavaScript?

**Definition:** A Promise is an object used to handle asynchronous operations in JavaScript. It represents a result that may be available now, later, or fail.

### Promise States

1. **Pending:** Operation is still running.
2. **Fulfilled:** Operation completed successfully.
3. **Rejected:** Operation failed.

*Settled* means the Promise is either fulfilled or rejected.

### Creating a Promise

```
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Operation successful!");
  } else {
    reject("Operation failed!");
  }
});
```

### Handling a Promise

- **`then()`** – Handles the successful result.
- **`catch()`** – Handles errors.
- **`finally()`** – Runs whether the Promise succeeds or fails.

```
myPromise
  .then(result => console.log(result))
  .catch(error => console.log(error))
  .finally(() => console.log("Completed"));
```

### Real-World Example

Promises are commonly used for:

- Fetching data from APIs.
- Server requests.
- Reading files.
- Handling timers.

**Remember:** A Promise helps handle asynchronous operations without deeply nested callbacks.

Here are simplified, interview-ready JavaScript notes with short definitions and examples. I've also corrected a few technical inaccuracies.

# JavaScript Interview Questions – Part 7

## Q.7 What are Classes in JavaScript?

**Definition:** Classes are templates used to create objects with properties and methods. They were introduced in ES6.

```
class Student {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  getDetails() {
    return this.name + " - " + this.age;
  }
}

const student = new Student("Kishan", 29);
console.log(student.getDetails()); // Kishan - 29
```

**Remember:**

- `class` – Defines a class.
- `constructor()` – Initializes object properties.
- `new` – Creates an object.
- `extends` – Inherits from another class.

## Q.8 What are Generator Functions?

**Definition:** Generator functions can pause execution and resume from where they stopped using the `yield` keyword.

```
function* generateNumbers() {
  yield 10;
  yield 20;
  yield 30;
}

const generator = generateNumbers();

console.log(generator.next()); // { value: 10, done: false }
console.log(generator.next()); // { value: 20, done: false }
console.log(generator.next()); // { value: 30, done: false }
console.log(generator.next()); // { value: undefined, done: true }
```

**Remember:**

- Declared using `function*`.
- `yield` pauses execution.
- `next()` resumes execution.
- Returns a Generator object.

## Q.9 What is WeakSet in JavaScript?

**Definition:** WeakSet is a collection that stores only unique objects using weak references.

```
const obj = { name: "Kishan" };

const weakSet = new WeakSet();

weakSet.add(obj);

console.log(weakSet.has(obj)); // true
```

**Remember:**

- Stores only objects.
- Does not prevent unused objects from being garbage collected.
- Main methods: `add()`, `has()`, `delete()`.
- Cannot be iterated.

## Q.10 Why do we use Callbacks?

**Definition:** A callback is a function passed as an argument to another function and executed when called.

```
function greet(name) {
  console.log("Hello " + name);
}

function processUser(callback) {
  callback("Kishan");
}

processUser(greet); // Hello Kishan
```

**Remember:** Callbacks are commonly used for event handling and asynchronous operations.

## Q.11 What is WeakMap in JavaScript?

**Definition:** WeakMap stores key-value pairs where keys must be objects (or non-registered symbols in supported modern JavaScript environments).

```
const user = { name: "Kishan" };

const weakMap = new WeakMap();

weakMap.set(user, 29);

console.log(weakMap.get(user)); // 29
```

**Remember:**

- Keys must be objects or supported non-registered symbols.
- Values can be any data type.
- Allows keys to be garbage collected when no longer referenced.
- Main methods: `set()`, `get()`, `has()`, `delete()`.

## Q.12 What is Destructuring in JavaScript?

**Definition:** Destructuring is a way to extract values from arrays or properties from objects into variables.

### Object Destructuring

```
const person = {
  name: "Kishan",
  age: 29
};

const { name, age } = person;

console.log(name); // Kishan
console.log(age);  // 29
```

### Array Destructuring

```
const numbers = [10, 20, 30];

const [first, second, third] = numbers;

console.log(first);  // 10
console.log(second); // 20
console.log(third);  // 30
```

**Remember:** Object destructuring uses `{}` and array destructuring uses `[]`.

## Q.13 What is the difference between Prototypal and Classical Inheritance?

**Prototypal Inheritance:** Objects inherit properties and methods directly from other objects through the prototype chain.

**Classical Inheritance:** Classes inherit properties and methods from other classes.

```
// Prototypal inheritance
const parent = {
  greet() {
    console.log("Hello");
  }
};

const child = Object.create(parent);
child.greet(); // Hello
```

```
// Class inheritance
class Animal {
  eat() {
    console.log("Eating");
  }
}

class Dog extends Animal {}

const dog = new Dog();
dog.eat(); // Eating
```

**Remember:** JavaScript uses prototypal inheritance. Classes provide a cleaner syntax for working with it.

## Q.14 What is Temporal Dead Zone (TDZ)?

**Definition:** Temporal Dead Zone is the period between entering a scope and initializing a `let` or `const` variable. Accessing the variable during this period causes a ReferenceError.

```
console.log(name); // ReferenceError

let name = "Kishan";
```

**Remember:** `let` and `const` cannot be accessed before initialization.

## Q.15 What are JavaScript Design Patterns?

**Definition:** Design patterns are reusable solutions to common software design problems.

### Three Main Categories

1. **Creational:** Deals with object creation.
2. **Structural:** Deals with organizing objects and classes.
3. **Behavioral:** Deals with communication between objects.

**Examples:** Singleton, Factory, Observer, and Module patterns.

## Q.16 Is JavaScript Pass-by-Value or Pass-by-Reference?

**Definition:** JavaScript is pass-by-value. When an object is passed to a function, the value passed is a reference to that object.

```
const person = { name: "Kishan" };

function updatePerson(obj) {
  obj.name = "Rahul";
}

updatePerson(person);

console.log(person.name); // Rahul
```

**Remember:**

- Primitive values are passed by value.
- Object references are also passed by value.
- Changing an object's properties inside a function can affect the original object.

## Q.17 What is the difference between Async/Await and Generators?

| Async/Await                           | Generators                                     |
| ------------------------------------- | ---------------------------------------------- |
| Uses `async` and `await`.             | Uses `function*` and `yield`.                  |
| Designed for asynchronous operations. | Can pause and resume execution.                |
| Async functions return Promises.      | Generator functions return Generator objects.  |
| Uses `try...catch` for errors.        | Uses `try...catch` or other iterator handling. |

**Remember:** Async/Await simplifies asynchronous code, while Generators provide control over execution.

## Q.18 What are the Primitive Data Types in JavaScript?

**Definition:** Primitive data types represent single values and are immutable.

JavaScript has 7 primitive data types:

1. **String:** Text – `"Hello"`
2. **Number:** Numeric values – `100`
3. **Boolean:** `true` or `false`
4. **Undefined:** A variable declared but not assigned a value.
5. **Null:** An intentional absence of a value.
6. **BigInt:** Large integers – `123n`
7. **Symbol:** Unique identifiers – `Symbol("id")`

## Q.19 What is the use of Deferred Scripts in JavaScript?

**Definition:** The `defer` attribute tells the browser to download a script while parsing HTML and execute it after HTML parsing is complete.

```
<script src="app.js" defer></script>
```

**Remember:**

- Downloads without blocking HTML parsing.
- Executes after HTML parsing.
- Deferred scripts execute in document order.

## Q.20 What is Lexical Scoping in JavaScript?

**Definition:** Lexical scoping means a function can access variables from the scope where it was defined.

```
const name = "Kishan";

function greet() {
  console.log(name);
}

greet(); // Kishan
```

**Remember:** A function's access to variables depends on where it is defined, not where it is called.

## Q.21 What is the purpose of the following JavaScript code?

```
var scope = "global scope";

function check() {
  var scope = "local scope";

  function f() {
    return scope;
  }

  return f;
}

const result = check();

console.log(result()); // local scope
```

**Explanation:**

- `scope` is first declared in the global scope.
- `check()` declares another `scope` variable locally.
- Function `f()` accesses the local `scope` because of lexical scoping.
- `check()` returns `f`, and calling it prints `"local scope"`.

**Remember:** This example demonstrates both lexical scoping and closures.

Fix class examples and inheritance wordingAdd practical React Native callback examples






















