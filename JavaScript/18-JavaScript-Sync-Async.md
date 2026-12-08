# **Part 18: Synchronous and Asynchronous JavaScript**

## **1. What is Synchronous JavaScript?**

Synchronous JavaScript executes code **one line at a time**.

Each operation waits for the previous operation to finish.

```
const fun2 = () => {
  console.log("Function 2 is called");
};

const fun1 = () => {
  console.log("Function 1 is called");

  fun2();

  console.log("Function 1 is called Again");
};

fun1();
```

**Output:**

```
Function 1 is called
Function 2 is called
Function 1 is called Again
```

**Remember:** Synchronous code follows a sequence. The next operation waits until the current operation finishes.

## **2. What is Asynchronous JavaScript?**

Asynchronous JavaScript allows some operations to complete later without blocking the rest of the JavaScript code.

For example:

- API requests
- Timers
- File operations in Node.js
- Database operations

### **Example using setTimeout()**

```
const fun2 = () => {
  setTimeout(() => {
    console.log("Function 2 is called");
  }, 2000);
};

const fun1 = () => {
  console.log("Function 1 is called");

  fun2();

  console.log("Function 1 is called Again");
};

fun1();
```

**Output:**

```
Function 1 is called
Function 1 is called Again
Function 2 is called
```

**Why?**

- `fun1()` starts executing.
- `fun2()` schedules a timer.
- JavaScript continues executing the next line.
- After the timer finishes, its callback becomes eligible to run.

## **3. Difference Between Synchronous and Asynchronous**

| Synchronous                   | Asynchronous                        |
| ----------------------------- | ----------------------------------- |
| Executes step by step         | Allows tasks to complete later      |
| Next operation waits          | Other code can continue             |
| Can block execution           | Helps avoid blocking during waiting |
| Example: normal function call | Example: `setTimeout()`             |

## **4. Real-Life Example**

Imagine Kishan is ordering food.

**Synchronous:**

- Place an order.
- Wait until the food is prepared.
- Only then do the next task.

**Asynchronous:**

- Place an order.
- Continue doing other work.
- Receive the food when it is ready.

## **5. Important Note**

JavaScript is single-threaded in its main execution model. Asynchronous behavior is supported through browser or Node.js APIs and the event loop.

Asynchronous does not mean JavaScript executes every task simultaneously.

## **6. Practice Challenges**

1. Write a synchronous program with three functions and observe the output order.
2. Use `setTimeout()` to print a message after 3 seconds.
3. Call two functions where one uses `setTimeout()`.
4. Predict the output before running the asynchronous example.

## **7. Interview Questions**

**Q1. What is synchronous JavaScript?**

JavaScript execution where each operation waits for the previous operation to finish.

**Q2. What is asynchronous JavaScript?**

JavaScript behavior that allows certain operations to complete later while other code continues executing.

**Q3. Is JavaScript single-threaded?**

JavaScript's main execution thread is single-threaded.

**Q4. Give examples of asynchronous operations.**

`setTimeout()`, API requests, and asynchronous file operations.

**Q5. Does setTimeout block JavaScript execution?**

No. It schedules a callback to run after the specified delay, allowing the remaining synchronous code to continue.

## **8. Quick Revision**

- Synchronous = Executes step by step.
- Asynchronous = Allows other code to continue while waiting.
- `setTimeout()` schedules a callback.
- JavaScript's main execution thread is single-threaded.
- The event loop helps coordinate asynchronous callbacks.

## **9. Cheat Sheet**

| Concept        | Meaning                            |
| -------------- | ---------------------------------- |
| Synchronous    | Executes in sequence               |
| Asynchronous   | Completes tasks later              |
| Blocking       | Prevents further code from running |
| Non-blocking   | Allows other code to continue      |
| `setTimeout()` | Schedules a callback after a delay |
| Event Loop     | Coordinates asynchronous callbacks |

**Remember:** Synchronous code waits. Asynchronous operations allow JavaScript to continue working while waiting for a result.

