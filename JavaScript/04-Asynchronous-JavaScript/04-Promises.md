# **Part 04: Promises in JavaScript**

A **Promise** is an object that represents the eventual success or failure of an asynchronous operation.

For example, when Kishan requests data from an API, the response may take some time. A Promise helps manage that future result.

## **1. Why Do We Need Promises?**

Before Promises, developers often used nested callbacks to handle asynchronous operations.

Promises help us:

- Avoid deeply nested callbacks.
- Handle asynchronous results.
- Manage errors easily.
- Write cleaner code.

## **2. Three States of a Promise**

A Promise has three states:

| State     | Meaning                          |
| --------- | -------------------------------- |
| Pending   | Operation is still running       |
| Fulfilled | Operation completed successfully |
| Rejected  | Operation failed                 |

**Promise lifecycle**

**Pending**

Operation is in progress

**Fulfilled**

Success

**Rejected**

Failure

A settled Promise is either fulfilled or rejected. It cannot change its state again.

## **3. Promise Syntax**

We create a Promise using the `new Promise()` constructor.

```
const promise = new Promise((resolve, reject) => {
  // Asynchronous operation

  resolve("Success");
  // reject("Something went wrong");
});
```

- `resolve()` — marks the Promise as fulfilled.
- `reject()` — marks the Promise as rejected.

**Note:** Usually, you call either `resolve()` or `reject()` depending on the result.

## **4. Simple Promise Example**

```
const myPromise = new Promise((resolve, reject) => {
  let success = true;

  if (success) {
    resolve("Task completed successfully!");
  } else {
    reject("Task failed!");
  }
});

console.log(myPromise);
```

The Promise is fulfilled with the success message.

## **5. Handling Promises**

We commonly use three methods:

### **A. then()**

The `.then()` method runs when a Promise is fulfilled.

```
const promise = new Promise((resolve) => {
  resolve("Hello Kishan!");
});

promise.then((result) => {
  console.log(result);
});
```

**Output:**

```
Hello Kishan!
```

### **B. catch()**

The `.catch()` method handles a rejected Promise.

```
const promise = new Promise((resolve, reject) => {
  reject("Something went wrong!");
});

promise.catch((error) => {
  console.log(error);
});
```

**Output:**

```
Something went wrong!
```

### **C. finally()**

The `.finally()` method runs when the Promise settles, whether fulfilled or rejected.

```
const promise = new Promise((resolve) => {
  resolve("Data loaded");
});

promise
  .then((result) => console.log(result))
  .finally(() => console.log("Operation finished"));
```

**Output:**

```
Data loaded
Operation finished
```

## **6. Promise Chaining**

Promise chaining means connecting multiple `.then()` methods.

The next `.then()` receives the value returned by the previous `.then()`.

```
Promise.resolve(10)
  .then((value) => {
    console.log(value);
    return value * 2;
  })
  .then((value) => {
    console.log(value);
    return value + 5;
  })
  .then((value) => {
    console.log(value);
  })
  .catch((error) => {
    console.log(error);
  });
```

**Output:**

```
10
20
25
```

## **7. Real-World Example Using setTimeout()**

```
const getData = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Data received successfully!");
  }, 2000);
});

getData
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

**Output after 2 seconds:**

```
Data received successfully!
```

Here, `setTimeout()` simulates an asynchronous operation.

## **8. Promise Methods**

JavaScript provides useful static Promise methods.

| Method                 | Purpose                                                   |
| ---------------------- | --------------------------------------------------------- |
| `Promise.all()`        | Waits for all Promises to fulfill; rejects if one rejects |
| `Promise.allSettled()` | Waits for all Promises to settle                          |
| `Promise.race()`       | Settles with the first settled Promise                    |
| `Promise.any()`        | Fulfills with the first fulfilled Promise                 |

Example:

```
const p1 = Promise.resolve("Task 1");
const p2 = Promise.resolve("Task 2");
const p3 = Promise.resolve("Task 3");

Promise.all([p1, p2, p3])
  .then((results) => {
    console.log(results);
  });
```

**Output:**

```
["Task 1", "Task 2", "Task 3"]
```

## **9. Common Mistakes**

- Forgetting to return a value when chaining `.then()`.
- Forgetting to handle rejected Promises.
- Calling `resolve()` does not mean the asynchronous operation itself has finished unless you call it at the correct time.
- Confusing `Promise.all()` with `Promise.allSettled()`.
- Thinking `.finally()` receives the Promise result. It does not receive the fulfillment value or rejection reason as an argument.

## **10. Practice Questions**

1. What is a Promise in JavaScript?
2. What are the three states of a Promise?
3. What is the difference between `resolve()` and `reject()`?
4. What is the purpose of `.then()`?
5. Why do we use `.catch()`?
6. What is Promise chaining?
7. What is the difference between `Promise.all()` and `Promise.allSettled()`?

**Practice Task:** Create three Promises for downloading user data, fetching orders, and fetching products. Use `Promise.all()` to handle their results together.

## **11. Interview Questions**

**Q1. What is a Promise?**

A Promise is an object representing the eventual completion or failure of an asynchronous operation.

**Q2. Can a Promise change its state after fulfillment?**

No. Once settled, its state cannot change.

**Q3. What is Promise chaining?**

Connecting multiple `.then()` methods to execute asynchronous operations in sequence.

**Q4. What happens when one Promise rejects inside&#x20;**`Promise.all()`**?**

The returned Promise rejects with that rejection reason. Other operations are not automatically cancelled.

**Q5. What is the difference between&#x20;**`.then()`**&#x20;and&#x20;**`.catch()`**?**

- `.then()` handles fulfillment and can also handle rejection when given a second callback.
- `.catch()` handles rejection.

## **12. Quick Revision**

| Concept          | Meaning                           |
| ---------------- | --------------------------------- |
| Promise          | Represents a future result        |
| Pending          | Still running                     |
| Fulfilled        | Successfully completed            |
| Rejected         | Failed                            |
| `resolve()`      | Fulfill a Promise                 |
| `reject()`       | Reject a Promise                  |
| `.then()`        | Handle fulfillment                |
| `.catch()`       | Handle rejection                  |
| `.finally()`     | Run after settlement              |
| Promise chaining | Connect multiple Promise handlers |

## **13. Cheat Sheet**

```
// Create a Promise
const promise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Success!");
  } else {
    reject("Failed!");
  }
});

// Handle Promise
promise
  .then((result) => console.log(result))
  .catch((error) => console.log(error))
  .finally(() => console.log("Finished"));


// Promise chaining
Promise.resolve(10)
  .then((value) => value * 2)
  .then((value) => console.log(value));


// Promise.all()
Promise.all([
  Promise.resolve("Task 1"),
  Promise.resolve("Task 2")
]).then((results) => console.log(results));
```

**Remember:**

- Promise = Future result.
- `resolve()` = Success.
- `reject()` = Failure.
- `.then()` = Handle success.
- `.catch()` = Handle errors.
- `.finally()` = Runs after settlement.
- `Promise.all()` = Wait for all Promises to fulfill.

