Add this file to your existing GitHub folder:

**00-Execution-Context-and-Call-Stack.md**

Below are your notes in a clean, attractive GitHub Markdown format, with brief explanations, memory tables, code examples and execution flow.

# JavaScript – Execution Context & Call Stack

## 1. What is Execution Context?

Everything in JavaScript happens inside an **Execution Context**.

An Execution Context is an environment where JavaScript code is executed.

It has two main components:

| Memory Component                | Code Component            |
| ------------------------------- | ------------------------- |
| Stores variables and functions. | Executes JavaScript code. |
| Key-value pairs.                | One statement at a time.  |
| Variable Environment.           | Thread of Execution.      |

### Example

```
var a = 10;

function greet() {
    console.log("Hello Kishan");
}
```

**Memory Component:**

```
a      : 10
greet  : Function definition
```

**Code Component:** Executes code from top to bottom.

---

## 2. JavaScript Is Single-Threaded & Synchronous

- **Single-Threaded:** Executes one piece of JavaScript code at a time on its main thread.
- **Synchronous:** Executes code one statement at a time in sequence.

### Example

```
console.log("First");
console.log("Second");
console.log("Third");
```

**Output:**

```
First
Second
Third
```

**Explanation:** JavaScript executes the first statement, then the second, and finally the third.

---

## 3. Phases of Execution Context

Whenever JavaScript starts executing a script, a **Global Execution Context (GEC)** is created.

It has two phases:

### A. Memory Creation Phase

- Variables declared with `var` are initialized with `undefined`.
- Functions store their complete definition.
- Memory is allocated before code execution.

### B. Code Execution Phase

- Code executes line by line.
- Variables receive their actual values.
- Functions execute when they are called.

---

## 4. Understanding Execution Context with Example

```
var n = 2;

function square(num) {
    var ans = num * num;
    return ans;
}

var square2 = square(n);
var square4 = square(4);
```

### Step 1: Global Memory Creation Phase

JavaScript allocates memory for variables and functions.

| Variable | Initial Value       |
| -------- | ------------------- |
| n        | undefined           |
| square   | Function definition |
| square2  | undefined           |
| square4  | undefined           |

### Step 2: Global Code Execution Phase

```
var n = 2;
```

Now `n` becomes `2`.

### Step 3: First Function Call

```
var square2 = square(n);
```

When `square(n)` is called, a new **Function Execution Context** is created.

**Memory Creation Phase:**

| Variable | Initial Value |
| -------- | ------------- |
| num      | undefined     |
| ans      | undefined     |

**Code Execution Phase:**

- `num` receives `2`.
- `ans = 2 * 2`.
- `ans` becomes `4`.
- `return ans` returns `4`.

Now the function execution context is removed, and `square2` becomes `4`.

### Step 4: Second Function Call

```
var square4 = square(4);
```

Again, a new Function Execution Context is created.

**Memory Creation Phase:**

| Variable | Initial Value |
| -------- | ------------- |
| num      | undefined     |
| ans      | undefined     |

**Code Execution Phase:**

- `num` receives `4`.
- `ans = 4 * 4`.
- `ans` becomes `16`.
- `return ans` returns `16`.

The function execution context is removed, and `square4` becomes `16`.

### Step 5: Final Global Memory

| Variable | Final Value         |
| -------- | ------------------- |
| n        | 2                   |
| square   | Function definition |
| square2  | 4                   |
| square4  | 16                  |

**Output:**

```
console.log(square2); // 4
console.log(square4); // 16
```

**Remember:** Every function call creates a new Function Execution Context. Once the function completes, its execution context is removed from the Call Stack.

---

## 5. What is Call Stack?

Call Stack is a mechanism JavaScript uses to manage Execution Contexts.

It follows **LIFO (Last In, First Out)**.

### How Call Stack Works

1. Global Execution Context is pushed onto the stack.
2. When a function is called, its Execution Context is pushed onto the stack.
3. When a function completes, its Execution Context is popped.
4. Finally, Global Execution Context is removed when the script finishes.

### Example

```
function first() {
    console.log("First");
}

function second() {
    first();
    console.log("Second");
}

second();
```

### Call Stack Execution

**Step 1: Global Execution Context**

```
|----------------|
| Global Context |
|----------------|
```

**Step 2: second() is called**

```
|----------------|
| second()       |
|----------------|
| Global Context |
|----------------|
```

**Step 3: first() is called**

```
|----------------|
| first()        |
|----------------|
| second()       |
|----------------|
| Global Context |
|----------------|
```

**Step 4: first() completes and is removed**

```
|----------------|
| second()       |
|----------------|
| Global Context |
|----------------|
```

**Step 5: second() completes and is removed**

```
|----------------|
| Global Context |
|----------------|
```

**Step 6:** Global Execution Context is removed when the script finishes.

### Output

```
First
Second
```

**Remember:** The last function pushed onto the stack is the first one removed.

---

## 6. Other Names of Call Stack

Call Stack is also known as:

- Execution Context Stack
- Program Stack
- Control Stack
- Runtime Stack
- Machine Stack

---

## 7. Important Points to Remember

- Everything in JavaScript executes inside an Execution Context.
- Execution Context has Memory and Code components.
- JavaScript executes code on a single main thread.
- Execution Context has two phases: Memory Creation and Code Execution.
- `var` variables get `undefined` initially.
- Function declarations store their complete definition.
- Every function invocation creates a new Function Execution Context.
- Call Stack follows LIFO (Last In, First Out).
- Completed function execution contexts are removed from the Call Stack.

---

## 8. Interview Questions

**Q1. What is Execution Context?**

An environment where JavaScript code is evaluated and executed.

**Q2. What are the two components of Execution Context?**

Memory Component and Code Component.

**Q3. What are the two phases of Execution Context?**

Memory Creation Phase and Code Execution Phase.

**Q4. What is Call Stack?**

A mechanism used to manage Execution Contexts.

**Q5. What is LIFO?**

Last In, First Out.

**Q6. What happens when a function is called?**

A new Function Execution Context is created and pushed onto the Call Stack.

---

**Author:** Kishan Bairisal
