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
























