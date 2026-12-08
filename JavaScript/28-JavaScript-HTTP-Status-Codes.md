# **Part 28: HTTP Status Codes and API Error Handling in JavaScript**

## **1. What are HTTP Status Codes?**

HTTP status codes are numbers returned by a server to tell us the result of an HTTP request.

For example:

- Was the request successful?
- Was the requested data not found?
- Did the server encounter an error?

## **2. Types of HTTP Status Codes**

HTTP status codes are divided into five categories.

| Range | Category      | Meaning                  |
| ----- | ------------- | ------------------------ |
| 1xx   | Informational | Request received         |
| 2xx   | Success       | Request successful       |
| 3xx   | Redirection   | Further action required  |
| 4xx   | Client Error  | Problem with the request |
| 5xx   | Server Error  | Problem on the server    |

## **3. Important HTTP Status Codes**

### **Success Codes (2xx)**

| Code | Meaning    |
| ---- | ---------- |
| 200  | OK         |
| 201  | Created    |
| 202  | Accepted   |
| 204  | No Content |

### **Client Error Codes (4xx)**

| Code | Meaning               |
| ---- | --------------------- |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 405  | Method Not Allowed    |
| 409  | Conflict              |
| 422  | Unprocessable Content |
| 429  | Too Many Requests     |

### **Server Error Codes (5xx)**

| Code | Meaning               |
| ---- | --------------------- |
| 500  | Internal Server Error |
| 501  | Not Implemented       |
| 502  | Bad Gateway           |
| 503  | Service Unavailable   |
| 504  | Gateway Timeout       |

## **4. How to Check Status Codes**

We can use `response.status` to get the HTTP status code.

```
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response.status);

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}

getUsers();
```

**Important properties:**

- `response.status`: Returns the HTTP status code.
- `response.ok`: Returns `true` for status codes from 200 to 299.
- `response.statusText`: Returns the status message when provided by the server.

## **5. Handling Different Errors**

We can handle different HTTP errors using conditions.

```
async function getUser() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users/1"
    );

    if (response.status === 404) {
      throw new Error("User not found");
    }

    if (!response.ok) {
      throw new Error("Something went wrong");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log("Error:", error.message);
  }
}

getUser();
```

## **6. Types of API Errors**

When working with APIs, we commonly handle these situations:

| Error Type           | Example                       |
| -------------------- | ----------------------------- |
| Network Error        | No internet connection        |
| Client Error         | Invalid request               |
| Authentication Error | Invalid or expired token      |
| Authorization Error  | User does not have permission |
| Server Error         | Backend failure               |
| Parsing Error        | Invalid JSON response         |

**Note:** A failed HTTP response and a network error are different situations.

## **7. Handling API Errors in React Native**

In React Native, we should manage loading, success and error states.

```
const getUsers = async () => {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    const data = await response.json();

    console.log("Users:", data);
  } catch (error) {
    console.log("API Error:", error.message);
  }
};
```

For a real application, display a useful error message to the user instead of only logging it.

## **8. Common Mistakes**

1. Assuming every `fetch()` response is successful.
2. Not checking `response.ok`.
3. Confusing `401 Unauthorized` with `403 Forbidden`.
4. Treating network errors and HTTP errors as the same.
5. Showing technical error messages directly to users.
6. Ignoring loading and error states.

## **9. Practice Questions**

1. What are HTTP status codes?
2. What is the difference between 2xx and 4xx?
3. What does status code 200 mean?
4. What is the difference between 401 and 403?
5. What does 404 mean?
6. What does 500 mean?
7. What is the difference between `response.status` and `response.ok`?
8. Why should we handle API errors?

## **10. Interview Questions**

**Q1. What is the difference between 401 and 403?**

- 401: Authentication is missing or invalid.
- 403: The server understands the request but refuses access.

**Q2. What is the difference between 400 and 500?**

- 400: Problem with the client request.
- 500: Internal server problem.

**Q3. Does Fetch throw an error for a 404 response?**

No. Fetch resolves with a Response object. Check `response.ok` or `response.status`.

**Q4. What is a network error?**

A network error occurs when the request cannot successfully communicate with the server, for example, due to a connection failure.

## **11. Quick Revision**

- HTTP status codes describe the result of an HTTP request.
- 2xx means success.
- 3xx means redirection.
- 4xx means client error.
- 5xx means server error.
- `response.status` gives the status code.
- `response.ok` checks whether the status is between 200 and 299.
- Always handle API errors properly.

## **12. Cheat Sheet**

| Status | Meaning               |
| ------ | --------------------- |
| 200    | OK                    |
| 201    | Created               |
| 204    | No Content            |
| 400    | Bad Request           |
| 401    | Unauthorized          |
| 403    | Forbidden             |
| 404    | Not Found             |
| 409    | Conflict              |
| 422    | Unprocessable Content |
| 429    | Too Many Requests     |
| 500    | Internal Server Error |
| 502    | Bad Gateway           |
| 503    | Service Unavailable   |
| 504    | Gateway Timeout       |

**JavaScript checks:**

```
response.status; // HTTP status code

response.ok; // true or false

response.statusText; // Status message
```
