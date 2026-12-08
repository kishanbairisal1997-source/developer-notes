# **Part 14: The&#x20;**`this`**&#x20;Keyword in JavaScript**

## **1. What is&#x20;**`this`**&#x20;in JavaScript?**

The `this` keyword refers to the current execution context.

Its value depends on **how a function is called**.

Example:

```
const kishan = {
  name: "Kishan",
  age: 29,

  getData() {
    console.log(this.name);
    console.log(this.age);
  }
};

kishan.getData();
```

**Output:**

```
Kishan
29
```

Here, `this` refers to the `kishan` object.

## **2.&#x20;**`this`**&#x20;in the Global Context**

In a browser, when `this` is used at the top level of a classic script, it refers to the global `window` object.

```
console.log(this);
```

**Output:** The browser's `Window` object.

Note: In JavaScript modules, top-level `this` is `undefined`.

## **3.&#x20;**`this`**&#x20;Inside a Regular Function**

In a regular function, `this` depends on how the function is called.

```
function showData() {
  console.log(this);
}

showData();
```

In a browser's non-strict classic script, `this` refers to the global object.

In strict mode, `this` is `undefined`.

## **4.&#x20;**`this`**&#x20;Inside an Object Method**

When a method is called using an object, `this` refers to the object before the dot.

```
const kishan = {
  name: "Kishan",

  getName() {
    console.log(this.name);
  }
};

kishan.getName();
```

**Output:**

```
Kishan
```

## **5.&#x20;**`this`**&#x20;with Arrow Functions**

Arrow functions do not have their own `this`.

They use `this` from their surrounding scope.

**Example:**

```
const kishan = {
  name: "Kishan",

  getName: () => {
    console.log(this.name);
  }
};

kishan.getName();
```

Here, `this` does not refer to the `kishan` object.

**Correct approach:**

```
const kishan = {
  name: "Kishan",

  getName() {
    console.log(this.name);
  }
};

kishan.getName();
```

## **6.&#x20;**`this`**&#x20;with Nested Objects**

```
const kishan = {
  name: {
    firstName: "Kishan",
    lastName: "Bairisal"
  },

  age: 29,

  getData() {
    console.log(
      `My name is ${this.name.firstName} ${this.name.lastName}`
    );
  }
};

kishan.getData();
```

**Output:**

```
My name is Kishan Bairisal
```

## **7.&#x20;**`this`**&#x20;with the call() Method**

The `call()` method allows us to call a function with a specific `this` value.

**Syntax:**

```
functionName.call(thisValue, arg1, arg2);
```

**Example:**

```
const kishan = {
  name: "Kishan"
};

function getName() {
  console.log(this.name);
}

getName.call(kishan);
```

**Output:**

```
Kishan
```

Here, `call()` sets `this` to the `kishan` object.

## **8.&#x20;**`this`**&#x20;with the apply() Method**

The `apply()` method works like `call()`, but arguments are passed as an array.

```
const kishan = {
  name: "Kishan"
};

function getDetails(age, profession) {
  console.log(this.name, age, profession);
}

getDetails.apply(kishan, [29, "React Native Developer"]);
```

**Output:**

```
Kishan 29 React Native Developer
```

## **9.&#x20;**`this`**&#x20;with the bind() Method**

The `bind()` method creates a new function with a fixed `this` value.

It does not execute the function immediately.

```
const kishan = {
  name: "Kishan"
};

function getName() {
  console.log(this.name);
}

const newFunction = getName.bind(kishan);

newFunction();
```

**Output:**

```
Kishan
```

## **10. Difference Between call(), apply() and bind()**

| Method    | Purpose                    | Arguments            |
| --------- | -------------------------- | -------------------- |
| `call()`  | Calls function immediately | Individual arguments |
| `apply()` | Calls function immediately | Array of arguments   |
| `bind()`  | Returns a new function     | Individual arguments |

## **11. Practice Challenges**

1. Create an object with name and age properties. Access them using `this`.
2. Create a regular function and call it using `call()`.
3. Pass multiple arguments using `apply()`.
4. Create a new function using `bind()`.
5. Create an object method using an arrow function and understand why its `this` behaves differently.

## **12. Interview Questions**

1. What is the `this` keyword in JavaScript?
2. How does `this` behave in the global context?
3. What does `this` refer to inside an object method?
4. How does `this` behave inside a regular function?
5. Why do arrow functions not have their own `this`?
6. What is the difference between `call()` and `apply()`?
7. What is the purpose of `bind()`?
8. Does `bind()` execute a function immediately?
9. How does strict mode affect `this` in regular function calls?
10. How is `this` determined in JavaScript?

## **13. Quick Revision**

- `this` refers to the current execution context.
- Its value depends on how a function is called.
- In an object method, `this` usually refers to the calling object.
- Regular function `this` depends on the call.
- Arrow functions inherit `this` from their surrounding scope.
- `call()` invokes a function with a specified `this`.
- `apply()` works like `call()` but accepts arguments as an array.
- `bind()` returns a new function with a fixed `this`.

## **14. Cheat Sheet**

| Concept        | Purpose                                                 |
| -------------- | ------------------------------------------------------- |
| `this`         | Current execution context                               |
| `this.name`    | Access current context's name                           |
| `call()`       | Call with specified `this`                              |
| `apply()`      | Call with specified `this` and array arguments          |
| `bind()`       | Create a function with fixed `this`                     |
| Arrow function | Inherits `this` from surrounding scope                  |
| Strict mode    | Regular standalone function call has `this = undefined` |

**Remember:**

```
const kishan = {
  name: "Kishan"
};

function greet(age) {
  console.log(`My name is ${this.name} and my age is ${age}`);
}

// call()
greet.call(kishan, 29);

// apply()
greet.apply(kishan, [29]);

// bind()
const greetKishan = greet.bind(kishan, 29);
greetKishan();
```
