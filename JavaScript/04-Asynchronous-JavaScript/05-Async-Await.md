# **Part 05: Async and Await in JavaScript**

## **1. What is Async/Await?**

`async` and `await` are modern JavaScript features used to handle asynchronous operations.

They make Promise-based code easier to read and understand.

**Simple meaning:**

- `async` makes a function return a Promise.
- `await` waits for a Promise to settle before continuing inside the async function.

## **2. What is async?**

The `async` keyword is used before a function.

An async function always returns a Promise.

```
async function greet() {
  return "Hello Kishan!";
}

greet().then((result) => {
  console.log(result);
});
```

**Output:**

```
Hello Kishan!
```

Even though we return a normal string, JavaScript wraps it in a fulfilled Promise.

## **3. What is await?**

The `await` keyword pauses execution inside an async function until the awaited Promise settles.

```
const myPromise = new Promise((resolve) => {
  setTimeout(() => {
    resolve("Data received!");
  }, 2000);
});

async function getData() {
  const result = await myPromise;
  console.log(result);
}

getData();
```

**Output after 2 seconds:**

```
Data received!
```

**Important:** `await` does not block the entire JavaScript thread. Other work can continue while the Promise is pending.

## **4. Async/Await vs Promise**

Using `.then()`:

```
function getData() {
  return Promise.resolve("Hello Kishan!");
}

getData().then((result) => {
  console.log(result);
});
```

Using `async/await`:

```
function getData() {
  return Promise.resolve("Hello Kishan!");
}

async function showData() {
  const result = await getData();
  console.log(result);
}

showData();
```

Both examples produce the same output.

## **5. Error Handling with try...catch**

We use `try...catch` to handle errors when using `await`.

```
const getData = () => {
  return new Promise((resolve, reject) => {
    reject("Unable to fetch data!");
  });
};

async function showData() {
  try {
    const result = await getData();
    console.log(result);
  } catch (error) {
    console.log(error);
  }
}

showData();
```

**Output:**

```
Unable to fetch data!
```

- `try` contains code that may fail.
- `catch` handles the error.

## **6. Using finally**

The `finally` block runs after the `try` or `catch` block finishes.

```
async function getUser() {
  try {
    console.log("Fetching user...");
    throw new Error("Request failed");
  } catch (error) {
    console.log(error.message);
  } finally {
    console.log("Request completed");
  }
}

getUser();
```

**Output:**

```
Fetching user...
Request failed
Request completed
```

## **7. Multiple Await Operations**

You can use multiple `await` statements inside an async function.

```
const getUser = () => Promise.resolve("Kishan");

const getAge = () => Promise.resolve(29);

async function getDetails() {
  const name = await getUser();
  const age = await getAge();

  console.log(name, age);
}

getDetails();
```

**Output:**

```
Kishan 29
```

**Note:** These operations run sequentially because the second is awaited after the first.

## **8. Run Promises in Parallel**

If operations are independent, use `Promise.all()` to run them concurrently.

```
const getUser = () =>
  new Promise((resolve) => {
    setTimeout(() => resolve("Kishan"), 2000);
  });

const getProducts = () =>
  new Promise((resolve) => {
    setTimeout(() => resolve(["Mobile", "Laptop"]), 2000);
  });

async function getDetails() {
  const [user, products] = await Promise.all([
    getUser(),
    getProducts()
  ]);

  console.log(user);
  console.log(products);
}

getDetails();
```

Both operations run at the same time.

**Output after approximately 2 seconds:**

```
Kishan
["Mobile", "Laptop"]
```

## **9. Real-World Example: Fetch API**

The Fetch API returns a Promise.

```
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.log(error.message);
  }
}

getUsers();
```

**Understanding:**

1. `fetch()` sends an HTTP request.
2. `await` waits for the response.
3. `response.ok` checks the HTTP status.
4. `response.json()` reads and parses the response body.
5. `catch` handles errors.

**Important:** Fetch does not automatically reject for HTTP errors such as 404 or 500. Check `response.ok`.

## **10. React Native Usage**

Async/await is commonly used when calling APIs in React Native.

```
const getUsers = async () => {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
};
```

You can call `getUsers()` from an event handler or a suitable effect.

## **11. Common Mistakes**

- Using `await` outside an async function in ordinary scripts.
- Forgetting to handle errors.
- Forgetting that an async function always returns a Promise.
- Using sequential `await` when independent operations could run together.
- Forgetting to check `response.ok` when using Fetch.
- Thinking `await` blocks the entire application.

## **12. Practice Questions**

1. What is the purpose of `async`?
2. What does `await` do?
3. Does an async function always return a Promise?
4. Why do we use `try...catch`?
5. What is the difference between sequential await and `Promise.all()`?
6. Does `await` block the JavaScript main thread?

**Practice Task:** Create an async function that fetches user data and handles both success and failure using `try...catch`.

## **13. Interview Questions**

**Q1. What is async/await?**

A modern syntax for working with Promises in a cleaner and more readable way.

**Q2. Does an async function return a Promise?**

Yes. It always returns a Promise.

**Q3. Can we use await without async?**

In normal scripts, `await` must be inside an async function. JavaScript also supports top-level await in modules.

**Q4. What is the purpose of try...catch?**

It handles errors from awaited Promises and other synchronous errors inside the `try` block.

**Q5. How do you execute multiple API calls concurrently?**

Use `Promise.all()` with multiple Promises.

## **14. Quick Revision**

| Keyword         | Meaning                           |
| --------------- | --------------------------------- |
| `async`         | Makes a function return a Promise |
| `await`         | Waits for a Promise to settle     |
| `try`           | Contains code that may fail       |
| `catch`         | Handles errors                    |
| `finally`       | Runs after try/catch              |
| `Promise.all()` | Waits for all Promises to fulfill |

## **15. Cheat Sheet**

```
// Async function
async function greet() {
  return "Hello Kishan!";
}

// Await
async function getData() {
  const result = await Promise.resolve("Success");
  console.log(result);
}

// Error handling
async function fetchData() {
  try {
    const response = await fetch("API_URL");

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const data = await response.json();
    console.log(data);

  } catch (error) {
    console.log(error.message);

  } finally {
    console.log("Finished");
  }
}

// Parallel execution
async function getDetails() {
  const [user, products] = await Promise.all([
    getUser(),
    getProducts()
  ]);
}
```

**Remember:**

- `async` = Returns a Promise.
- `await` = Waits for Promise settlement.
- `try...catch` = Error handling.
- `Promise.all()` = Concurrent execution of independent operations.
