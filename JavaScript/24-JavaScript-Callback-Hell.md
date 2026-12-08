# **Part 24: Callback Hell in JavaScript**

## **1. What is Callback Hell?**

**Callback Hell** happens when multiple callback functions are nested inside each other, making code difficult to read, understand, and maintain.

It commonly occurs when handling multiple asynchronous operations.

In simple words:

When callbacks keep nesting inside callbacks, the code becomes difficult to manage.

## **2. Basic Callback Example**

```
function greet(name, callback) {
  console.log(`Hello ${name}`);

  callback();
}

function welcome() {
  console.log("Welcome to JavaScript!");
}

greet("Kishan", welcome);
```

**Output:**

```
Hello Kishan
Welcome to JavaScript!
```

Here, `welcome` is passed as a callback function.

## **3. Example of Callback Hell**

Imagine we have six tasks. Each task should execute after the previous task is completed.

```
setTimeout(() => {
  console.log("1. Task completed");

  setTimeout(() => {
    console.log("2. Task completed");

    setTimeout(() => {
      console.log("3. Task completed");

      setTimeout(() => {
        console.log("4. Task completed");

      }, 1000);

    }, 1000);

  }, 1000);

}, 1000);
```

**Output (after each delay):**

```
1. Task completed
2. Task completed
3. Task completed
4. Task completed
```

Each callback is nested inside another callback.

This creates a pyramid-like structure.

## **4. Why is Callback Hell a Problem?**

1. Code becomes difficult to read.
2. Debugging becomes harder.
3. Error handling becomes complicated.
4. Code becomes difficult to maintain.
5. Deep nesting makes code less organized.

## **5. How to Avoid Callback Hell?**

JavaScript provides better ways to handle asynchronous operations.

### **1. Use Named Functions**

Instead of writing all callbacks inside one another, use separate functions.

```
function taskFour() {
  console.log("Task 4 completed");
}

function taskThree() {
  console.log("Task 3 completed");

  setTimeout(taskFour, 1000);
}

function taskTwo() {
  console.log("Task 2 completed");

  setTimeout(taskThree, 1000);
}

function taskOne() {
  console.log("Task 1 completed");

  setTimeout(taskTwo, 1000);
}

setTimeout(taskOne, 1000);
```

This makes the code easier to read.

### **2. Use Promises**

Promises provide a cleaner way to handle asynchronous operations.

```
const task = (message) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log(message);
      resolve();
    }, 1000);
  });
};

task("Task 1 completed")
  .then(() => task("Task 2 completed"))
  .then(() => task("Task 3 completed"))
  .then(() => task("Task 4 completed"));
```

### **3. Use Async/Await**

Async/await makes asynchronous code look more like synchronous code.

```
const task = (message) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log(message);
      resolve();
    }, 1000);
  });
};

async function executeTasks() {
  await task("Task 1 completed");
  await task("Task 2 completed");
  await task("Task 3 completed");
  await task("Task 4 completed");
}

executeTasks();
```

**Output:**

```
Task 1 completed
Task 2 completed
Task 3 completed
Task 4 completed
```

## **6. Callback Hell vs Promises vs Async/Await**

| Callback Hell                 | Promises           | Async/Await              |
| ----------------------------- | ------------------ | ------------------------ |
| Deep nesting                  | `.then()` chaining | Sequential-looking code  |
| Difficult to read             | Easier to manage   | Usually easier to read   |
| Error handling can be complex | `.catch()`         | `try...catch`            |
| Uses callbacks                | Uses Promises      | Uses Promises internally |

## **7. Real-World React Native Example**

Imagine an application that needs to:

1. Get user details.
2. Get the user's orders.
3. Get payment details.

Using async/await:

```
async function getUserData() {
  try {
    const user = await getUser();
    const orders = await getOrders(user.id);
    const payments = await getPayments(user.id);

    console.log(user, orders, payments);
  } catch (error) {
    console.log("Something went wrong:", error);
  }
}
```

Each operation waits for the previous one to finish.

*Note: `getUser`, `getOrders`, and `getPayments` represent asynchronous functions that return Promises.*

## **8. Common Mistakes**

- Callback functions are not bad by themselves.
- Callback Hell happens because of excessive nested callbacks.
- Promises and async/await help organize asynchronous code.
- Use `try...catch` with async/await for error handling.
- Use `Promise.all()` when independent asynchronous tasks can run together.

## **9. Practice Questions**

1. What is Callback Hell?
2. Why does Callback Hell happen?
3. What is callback nesting?
4. How can we avoid Callback Hell?
5. What is the difference between callbacks and Promises?
6. How does async/await improve readability?
7. What is the purpose of `try...catch`?

### **Practice Task**

Create three asynchronous tasks using `setTimeout()`:

- Task 1: Download data.
- Task 2: Process data.
- Task 3: Display data.

First implement them using nested callbacks, then rewrite using Promises and async/await.

## **10. Interview Questions**

**Q1. What is Callback Hell?**

Callback Hell is a situation where multiple nested callbacks make asynchronous code difficult to read and maintain.

**Q2. How can you avoid Callback Hell?**

Use named functions, Promises, and async/await.

**Q3. Are callbacks always bad?**

No. Callbacks are useful for handling events and asynchronous operations. Excessive nesting creates Callback Hell.

**Q4. What is the best alternative to Callback Hell?**

Promises and async/await are commonly used alternatives.

## **11. Quick Revision**

| Concept         | Meaning                                          |
| --------------- | ------------------------------------------------ |
| Callback        | Function passed to another function              |
| Callback Hell   | Deeply nested callbacks                          |
| Nested Callback | Callback inside another callback                 |
| Promise         | Object representing future completion or failure |
| Async/Await     | Cleaner syntax for working with Promises         |
| Try/Catch       | Handles errors                                   |

## **12. Cheat Sheet**

```
// Callback
function greet(callback) {
  callback();
}

greet(() => console.log("Hello Kishan"));


// Promise
const task = () => {
  return new Promise((resolve) => {
    resolve("Task completed");
  });
};

task().then((result) => console.log(result));


// Async/Await
async function runTask() {
  try {
    const result = await task();
    console.log(result);
  } catch (error) {
    console.log(error);
  }
}

runTask();
```

**Remember:**

- Callback Hell = Too many nested callbacks.
- Promises help organize asynchronous operations.
- Async/await improves readability.
- Use `try...catch` to handle errors.

