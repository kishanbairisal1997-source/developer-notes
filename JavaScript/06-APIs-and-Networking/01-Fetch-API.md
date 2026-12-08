# **Part 27: Fetch API and HTTP Requests in JavaScript**

## **1. What is Fetch API?**

The **Fetch API** is used to send HTTP requests from JavaScript and communicate with servers.

We commonly use it to:

- Get data from an API.
- Send data to a server.
- Update existing data.
- Delete data from a server.

**Example:** Getting user details from a backend API.

## **2. Basic Fetch Syntax**

```
fetch(url)
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.log(error));
```

- `fetch()` sends the HTTP request.
- `response.json()` converts the response body into JavaScript data.
- `.then()` handles the successful Promise result.
- `.catch()` handles network-level errors.

## **3. GET Request**

A GET request is used to retrieve data from a server.

```
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.log(error));
```

**Output:** An array containing user information.

## **4. Using Async/Await with Fetch**

We can also use `async/await` to write cleaner asynchronous code.

```
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log("Error:", error);
  }
}

getUsers();
```

## **5. Check HTTP Response Status**

Important: `fetch()` does not reject its Promise for HTTP errors such as `404` or `500`.

Use `response.ok` to check whether the HTTP response indicates success.

```
async function getUsers() {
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
}

getUsers();
```

## **6. POST Request**

A POST request is used to send new data to a server.

```
async function createUser() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          name: "Kishan",
          email: "kishan@example.com",
        }),
      }
    );

    if (!response.ok) {
      throw new Error("Failed to create user");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}

createUser();
```

**Important concepts:**

- `method`: Specifies the HTTP method.
- `headers`: Provides additional request information.
- `body`: Contains the data sent to the server.
- `JSON.stringify()`: Converts a JavaScript object into a JSON string.

## **7. Other HTTP Methods**

| Method | Purpose               |
| ------ | --------------------- |
| GET    | Retrieve data         |
| POST   | Create new data       |
| PUT    | Replace existing data |
| PATCH  | Partially update data |
| DELETE | Delete data           |

Example of DELETE:

```
async function deleteUser() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users/1",
    {
      method: "DELETE",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to delete user");
  }

  console.log("User deleted");
}
```

## **8. Fetch API in React Native**

React Native supports the Fetch API. We can use it to communicate with backend APIs.

```
const getUsers = async () => {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Something went wrong");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.log(error.message);
  }
};
```

**Production tip:** In React Native applications, handle loading, error, empty and success states when displaying API data.

## **9. Common Mistakes**

1. Forgetting to use `await` with `response.json()`.
2. Not checking `response.ok`.
3. Forgetting `JSON.stringify()` when sending JSON data.
4. Not handling network errors with `try/catch`.
5. Hardcoding API URLs throughout the application.

## **10. Practice Questions**

1. What is the Fetch API?
2. What is the default HTTP method of `fetch()`?
3. What does `response.json()` do?
4. What is the difference between GET and POST?
5. Why do we use `JSON.stringify()`?
6. What is the purpose of `response.ok`?
7. How do you handle errors using async/await?

## **11. Interview Questions**

**Q1. Does Fetch API return a Promise?**

Yes. `fetch()` returns a Promise.

**Q2. Does Fetch reject on a 404 error?**

No. We must check `response.ok` or `response.status`.

**Q3. What is the difference between PUT and PATCH?**

- PUT generally replaces the complete resource.
- PATCH updates selected parts of a resource.

**Q4. Why do we use headers?**

Headers provide additional information, such as content type and authorization tokens.

## **12. Quick Revision**

- Fetch API communicates with backend servers.
- `fetch()` sends HTTP requests.
- GET retrieves data.
- POST creates data.
- PUT replaces data.
- PATCH partially updates data.
- DELETE removes data.
- `response.json()` parses JSON response data.
- `response.ok` checks HTTP success status.
- `try/catch` handles rejected Promises and thrown errors.

## **13. Cheat Sheet**

| Task                   | Syntax                               |
| ---------------------- | ------------------------------------ |
| GET request            | `fetch(url)`                         |
| POST request           | `method: "POST"`                     |
| PUT request            | `method: "PUT"`                      |
| PATCH request          | `method: "PATCH"`                    |
| DELETE request         | `method: "DELETE"`                   |
| JSON headers           | `"Content-Type": "application/json"` |
| Convert object to JSON | `JSON.stringify(data)`               |
| Parse JSON response    | `await response.json()`              |
| Check success          | `response.ok`                        |
| Handle errors          | `try/catch`                          |

