# **Part 05: Currying in JavaScript**

## **1. What is Currying?**

**Currying** is a technique in JavaScript where a function with multiple arguments is converted into a sequence of functions, each taking one argument at a time.

In simple words:

Instead of passing all arguments at once, we pass them one by one.

## **2. Normal Function Example**

```
function sum(a, b, c) {
  return a + b + c;
}

console.log(sum(5, 3, 8));
```

**Output:**

```
16
```

Here, all three arguments are passed together.

## **3. Currying Example**

```
const sum = (a) => {
  return (b) => {
    return (c) => {
      return a + b + c;
    };
  };
};

console.log(sum(5)(3)(8));
```

**Output:**

```
16
```

**Explanation:**

1. `sum(5)` receives the first argument.
2. It returns another function.
3. `(3)` passes the second argument.
4. It returns another function.
5. `(8)` passes the third argument.
6. The final function returns the sum.

## **4. Short Syntax Using Arrow Functions**

```
const sum = (a) => (b) => (c) => a + b + c;

console.log(sum(5)(3)(8));
```

**Output:**

```
16
```

This is a shorter way to write a curried function.

## **5. Practical Example**

Suppose we want to create a function that adds a fixed amount to different numbers.

```
const add = (a) => {
  return (b) => {
    return a + b;
  };
};

const addTen = add(10);

console.log(addTen(5));
console.log(addTen(20));
console.log(addTen(30));
```

**Output:**

```
15
30
40
```

**Explanation:**

- `add(10)` creates a function that remembers `10`.
- `addTen` can now add 10 to any number.
- We can reuse this function multiple times.

## **6. Currying vs Normal Function**

| Normal Function                   | Curried Function                   |
| --------------------------------- | ---------------------------------- |
| Takes multiple arguments together | Takes arguments one at a time      |
| `sum(5, 3)`                       | `sum(5)(3)`                        |
| One function call                 | Multiple function calls            |
| Simple calculations               | Reusable and specialized functions |

## **7. Why Do We Use Currying?**

1. Code reusability.
2. Creating reusable functions with fixed values.
3. Function composition.
4. Writing flexible functions.
5. Useful in functional programming.

## **8. Common Mistakes**

- Currying is not the same as partial application.
- A curried function returns another function until all required arguments are received.
- Remember to call each returned function using parentheses.
- Currying is useful when it improves readability, but it is not required for every function.

## **9. Practice Questions**

1. What is currying in JavaScript?
2. What is the difference between normal functions and curried functions?
3. Why do we use currying?
4. What does `sum(5)(3)(8)` mean?
5. How can currying improve code reusability?

### **Practice Code**

Convert this normal function into a curried function:

```
function multiply(a, b, c) {
  return a * b * c;
}

console.log(multiply(2, 3, 4));
```

Expected output:

```
24
```

## **10. Interview Questions**

**Q1. What is currying?**

Currying transforms a function with multiple arguments into a sequence of functions that each take one argument.

**Q2. What is the benefit of currying?**

It helps create reusable and specialized functions.

**Q3. What is the difference between currying and partial application?**

Currying transforms a multi-argument function into nested single-argument functions. Partial application fixes some arguments of a function to create another function.

## **11. Quick Revision**

| Term              | Meaning                                                  |
| ----------------- | -------------------------------------------------------- |
| Currying          | Converts a multi-argument function into nested functions |
| Curried Function  | Function that returns another function                   |
| Reusability       | Create specialized functions                             |
| Function Chaining | Calling returned functions one after another             |

## **12. Cheat Sheet**

```
// Normal Function
function sum(a, b, c) {
  return a + b + c;
}

console.log(sum(5, 3, 8)); // 16


// Curried Function
const add = (a) => (b) => (c) => a + b + c;

console.log(add(5)(3)(8)); // 16


// Reusable Function
const addTen = (a) => a + 10;

console.log(addTen(5));  // 15
console.log(addTen(20)); // 30
```

**Remember:**

- Currying means passing arguments one by one.
- A curried function returns another function.
- Syntax: `sum(5)(3)(8)`.
- Currying helps create reusable functions.
