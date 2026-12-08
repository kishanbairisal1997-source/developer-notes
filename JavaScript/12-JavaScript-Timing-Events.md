# **Part 12: JavaScript Timing Events**

## **1. What are Timing Events?**

JavaScript Timing Events allow us to execute code after a specific time or repeatedly after fixed time intervals.

These methods are provided by the browser's `window` object.

There are four important methods:

1. `setTimeout()`
2. `clearTimeout()`
3. `setInterval()`
4. `clearInterval()`

## **2. setTimeout()**

`setTimeout()` executes a function **once after a specified delay**.

**Syntax:**

```
setTimeout(function, milliseconds);
```

**Example:**

```
function sayHello() {
  console.log("Hello Kishan!");
}

setTimeout(sayHello, 3000);
```

**Output:** After approximately 3 seconds:

```
Hello Kishan!
```

We can also use an arrow function:

```
setTimeout(() => {
  console.log("Welcome Kishan!");
}, 2000);
```

## **3. clearTimeout()**

`clearTimeout()` cancels a timeout before its callback executes.

**Example:**

```
function sayHello() {
  console.log("Hello Kishan!");
}

const timer = setTimeout(sayHello, 5000);

// Cancel the timeout
clearTimeout(timer);
```

**Output:** Nothing will be printed because the timeout is cancelled before execution.

## **4. setInterval()**

`setInterval()` executes a function repeatedly after a specified time interval.

**Syntax:**

```
setInterval(function, milliseconds);
```

**Example:**

```
let count = 1;

setInterval(() => {
  console.log(count);
  count++;
}, 1000);
```

**Output:**

```
1
2
3
4
5
...
```

The function runs repeatedly, approximately every second.

## **5. clearInterval()**

`clearInterval()` stops a running interval.

**Example:**

```
let count = 1;

const timer = setInterval(() => {
  console.log(count);

  count++;

  if (count > 5) {
    clearInterval(timer);
  }
}, 1000);
```

**Output:**

```
1
2
3
4
5
```

The interval stops after printing 5.

## **6. Difference Between setTimeout() and setInterval()**

| setTimeout()                  | setInterval()                              |
| ----------------------------- | ------------------------------------------ |
| Executes once                 | Executes repeatedly                        |
| Runs after a specified delay  | Runs repeatedly after a specified interval |
| Cancel using `clearTimeout()` | Cancel using `clearInterval()`             |

## **7. Important Points**

- Time is measured in milliseconds.
- `1000` milliseconds = 1 second.
- Both methods return a timer ID.
- Use the returned ID to cancel the timer.
- The specified delay is not guaranteed to be exact. JavaScript may execute the callback later depending on browser activity and the event loop.

**Example:**

```
// 2 seconds
setTimeout(() => {
  console.log("Hello");
}, 2000);

// 5 seconds
setTimeout(() => {
  console.log("Welcome");
}, 5000);
```

## **8. Practice Challenges**

1. Print `Hello Kishan` after 3 seconds using `setTimeout()`.
2. Print numbers from 1 to 10 using `setInterval()`.
3. Stop an interval after 5 seconds.
4. Create a countdown timer from 10 to 1.
5. Cancel a timeout using `clearTimeout()` before it executes.

## **9. Interview Questions**

1. What are JavaScript Timing Events?
2. What is `setTimeout()`?
3. What is `setInterval()`?
4. What is the difference between `setTimeout()` and `setInterval()`?
5. How do you stop a timeout?
6. How do you stop an interval?
7. What is the unit of time used in these methods?
8. Are timing callbacks executed at exactly the specified time?
9. What does `setTimeout()` return?
10. Can we use arrow functions inside `setTimeout()`?

## **10. Quick Revision**

- Timing Events execute code after a delay or repeatedly.
- `setTimeout()` executes a function once.
- `clearTimeout()` cancels a timeout.
- `setInterval()` executes a function repeatedly.
- `clearInterval()` stops an interval.
- `1000 milliseconds = 1 second`.

## **11. Cheat Sheet**

| Method            | Purpose                    | Example                 |
| ----------------- | -------------------------- | ----------------------- |
| `setTimeout()`    | Execute once after a delay | `setTimeout(fn, 2000)`  |
| `clearTimeout()`  | Cancel a timeout           | `clearTimeout(id)`      |
| `setInterval()`   | Execute repeatedly         | `setInterval(fn, 1000)` |
| `clearInterval()` | Stop an interval           | `clearInterval(id)`     |

**Remember:**

```
// Execute once
const timeoutId = setTimeout(() => {
  console.log("Hello Kishan");
}, 2000);

// Cancel timeout
clearTimeout(timeoutId);

// Execute repeatedly
const intervalId = setInterval(() => {
  console.log("Hello Kishan");
}, 1000);

// Stop interval
clearInterval(intervalId);
```
