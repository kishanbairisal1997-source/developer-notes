# **Part 22: Closures in JavaScript**

## **1. What is a Closure?**

A **Closure** is created when an inner function remembers and can access variables from its outer function, even after the outer function has finished executing.

In simple words:

A closure allows a function to remember its outer scope.

## **2. Basic Closure Example**

```
function outer() {
  let message = "Hello Kishan";

  function inner() {
    console.log(message);
  }

  inner();
}

outer();
```

**Output:**

```
Hello Kishan
```

**Explanation:**

- `outer()` creates the variable `message`.
- `inner()` accesses the `message` variable.
- The inner function remembers its outer scope.

## **3. Returning an Inner Function**

A closure becomes easier to understand when we return an inner function.

```
function outer() {
  let message = "Hello Kishan";

  function inner() {
    console.log(message);
  }

  return inner;
}

const result = outer();

result();
```

**Output:**

```
Hello Kishan
```

**Explanation:**

1. `outer()` executes.
2. It creates the `message` variable.
3. It returns the `inner` function.
4. `outer()` finishes execution.
5. `result()` calls the returned function.
6. The function still remembers `message`.

This is a closure.

## **4. Closure with Parameters**

```
const outerFun = (a) => {
  let b = 10;

  const innerFun = () => {
    let sum = a + b;

    console.log(`Sum is ${sum}`);
  };

  return innerFun;
};

const result = outerFun(5);

result();
```

**Output:**

```
Sum is 15
```

The inner function remembers both `a` and `b`.

## **5. Practical Example: Counter**

Closures are useful for maintaining private data.

```
function createCounter() {
  let count = 0;

  return function () {
    count++;
    console.log(count);
  };
}

const counter = createCounter();

counter();
counter();
counter();
```

**Output:**

```
1
2
3
```

**Explanation:**

- `count` is created inside `createCounter()`.
- The returned function remembers `count`.
- Each call updates the same variable.
- Other code cannot directly access `count`.

## **6. Why Do We Use Closures?**

Closures are useful for:

1. Maintaining private variables.
2. Creating counters.
3. Preserving data between function calls.
4. Creating function factories.
5. Managing callbacks and event handlers.

## **7. Closure and Lexical Scoping**

Closures are based on lexical scoping.

```
function outer() {
  let name = "Kishan";

  function inner() {
    console.log(name);
  }

  return inner;
}

const myFunction = outer();

myFunction();
```

**Output:**

```
Kishan
```

The inner function remembers the variable from the scope where it was created.

## **8. Common Mistakes**

- A closure does not simply copy a variable's value; it retains access to its binding.
- The outer function does not need to remain active for a closure to access its variables.
- Closures can keep data in memory while they remain reachable.
- Returning a function alone does not explain everything; the important part is that it retains access to its lexical environment.

## **9. Practice Questions**

1. What is a closure in JavaScript?
2. How does a closure remember outer variables?
3. Can a closure access variables after the outer function finishes?
4. Why are closures useful?
5. How can closures help create private variables?

### **Practice Code**

Predict the output:

```
function outer() {
  let x = 10;

  return function () {
    x += 5;
    console.log(x);
  };
}

const result = outer();

result();
result();
result();
```

## **10. Interview Questions**

**Q1. What is a closure?**

A closure is a function together with access to its surrounding lexical environment.

**Q2. Why do we use closures?**

To preserve data, create private variables, and maintain state between function calls.

**Q3. Does a closure work after the outer function finishes?**

Yes. The inner function can still access variables from its outer scope.

**Q4. Give a real-world example of a closure.**

A counter function that remembers its count between calls.

## **11. Quick Revision**

| Concept           | Meaning                                         |
| ----------------- | ----------------------------------------------- |
| Closure           | Function with access to its lexical environment |
| Inner Function    | Can access outer variables                      |
| Returned Function | Can retain access to outer variables            |
| Private Data      | Data kept inside a function scope               |
| Counter           | Common closure example                          |

## **12. Cheat Sheet**

```
// Basic Closure
function outer() {
  let name = "Kishan";

  return function inner() {
    console.log(name);
  };
}

const result = outer();

result(); // Kishan


// Counter Using Closure
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

**Remember:**

- Closure = Function + Lexical Environment.
- Inner functions remember outer variables.
- Closures preserve access to data after the outer function finishes.
- Closures are useful for private data and state management.
