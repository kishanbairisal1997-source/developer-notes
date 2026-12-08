# **Part 19: Event Loop in JavaScript**

## **1. What is the Event Loop?**

The **Event Loop** is a mechanism that manages the execution of synchronous and asynchronous JavaScript code.

It helps JavaScript execute asynchronous callbacks after the current synchronous code finishes.

## **2. Important Components**

| Component      | Meaning                                                                 |
| -------------- | ----------------------------------------------------------------------- |
| Call Stack     | Executes JavaScript functions                                           |
| Web APIs       | Handle browser features like timers and events                          |
| Callback Queue | Stores callbacks waiting to execute                                     |
| Event Loop     | Checks whether the Call Stack is empty and schedules eligible callbacks |

## **3. How Does the Event Loop Work?**

1. JavaScript executes synchronous code in the Call Stack.
2. Asynchronous operations are handled by browser APIs or runtime APIs.
3. When an asynchronous operation completes, its callback becomes eligible to run.
4. The Event Loop waits until the Call Stack is empty.
5. The callback is moved to the Call Stack and executed.

## **4. Example Using setTimeout()**

```
console.log("Start");

setTimeout(() => {
  console.log("Kishan");
}, 2000);

console.log("End");
```

**Output:**

```
Start
End
Kishan
```

**Explanation:**

- `Start` executes first.
- `setTimeout()` schedules its callback.
- `End` executes without waiting for the timer.
- After the timer finishes, the callback becomes eligible.
- The callback runs when the Call Stack is available.

## **5. Another Example**

```
console.log("1");

setTimeout(() => {
  console.log("2");
}, 0);

console.log("3");
```

**Output:**

```
1
3
2
```

**Why?**

Even with `0` milliseconds, the callback does not execute immediately. It runs after the current synchronous code finishes.

## **6. Important: Microtask and Macrotask Queues**

JavaScript uses different queues for asynchronous callbacks.

- **Microtask queue:** Promise callbacks and `queueMicrotask()`.
- **Task queue (often called macrotask queue):** `setTimeout()` and many browser events.

Microtasks are processed before the next task, after the current synchronous execution finishes.

```
console.log("Start");

setTimeout(() => {
  console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

**Output:**

```
Start
End
Promise
Timeout
```

## **7. Event Loop Flow**

```
JavaScript Code
      |
      v
  Call Stack
      |
      v
Synchronous Code
      |
      v
Async Operation
      |
      v
Callback Queue / Microtask Queue
      |
      v
   Event Loop
      |
      v
Call Stack is Empty?
      |
      v
Execute Eligible Callback
```

## **8. Practice Challenges**

1. Predict the output of the `setTimeout()` examples.
2. Write a program using `setTimeout()` with `0` milliseconds.
3. Compare the execution order of Promise and `setTimeout()`.
4. Explain how the Event Loop works in your own words.

## **9. Interview Questions**

**Q1. What is the Event Loop?**

It coordinates asynchronous callbacks and helps execute them when the Call Stack is available.

**Q2. What is the Call Stack?**

A structure that tracks function execution.

**Q3. What are Web APIs?**

Browser-provided features such as timers, DOM events, and network requests.

**Q4. Does&#x20;**`setTimeout(fn, 0)`**&#x20;execute immediately?**

No. It schedules a callback to run after the current synchronous code finishes.

**Q5. Which runs first: Promise or setTimeout?**

A Promise's `.then()` callback normally runs before a `setTimeout()` callback when both are scheduled during the same synchronous execution.

## **10. Quick Revision**

- Event Loop manages asynchronous callback execution.
- Call Stack executes JavaScript functions.
- Web APIs handle browser operations.
- Callback Queue stores eligible task callbacks.
- Microtasks run before the next task.
- `setTimeout()` does not execute immediately, even with `0` milliseconds.

## **11. Cheat Sheet**

| Term            | Meaning                        |
| --------------- | ------------------------------ |
| Event Loop      | Coordinates callback execution |
| Call Stack      | Executes functions             |
| Web APIs        | Handle browser operations      |
| Callback Queue  | Holds task callbacks           |
| Microtask Queue | Holds Promise callbacks        |
| `setTimeout()`  | Schedules a task callback      |
| Promise         | Uses the microtask queue       |

**Remember:** The Event Loop helps JavaScript handle asynchronous operations without blocking the main execution flow.

