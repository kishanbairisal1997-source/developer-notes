# Chapter 07: Recursion

## 1. What Is Recursion?

**Recursion** is a programming technique in which a function calls itself to solve a problem.

Instead of solving the entire problem at once, recursion breaks it into smaller subproblems until it reaches a condition where no further function call is required.

### Key Components of Recursion

Every recursive function needs two important components:

1. **Base Case:** The condition that stops the recursive calls.
2. **Recursive Case:** The part where the function calls itself with a modified input.

### Basic Structure

```javascript
function recursiveFunction(input) {
  // Base case
  if (/* stopping condition */) {
    return;
  }

  // Recursive case
  recursiveFunction(/* modified input */);
}
```

**Remember:** A recursive function must make progress toward its base case. Otherwise, it can continue indefinitely and cause a stack overflow.

---

## 2. Understanding the Call Stack

The **call stack** is a JavaScript mechanism that tracks function execution.

It follows the LIFO principle:

**LIFO = Last In, First Out**

This means the last function added to the stack is the first one to finish and be removed.

### How the Call Stack Works

1. **Function Invocation:** A function call is added to the top of the stack.
2. **Execution:** The function executes its code.
3. **Nested Function Call:** If another function is called, it is added on top.
4. **Completion:** When a function finishes, it is removed from the stack.
5. **Return:** Execution resumes in the previous function.

### Example

```javascript
function wakeUp() {
  takeShower();
  eatBreakfast();

  console.log("Ready to go to work!");
}

function takeShower() {
  return "Showering";
}

function eatBreakfast() {
  const meal = cookFood();
  return `Eating ${meal}`;
}

function cookFood() {
  const items = ["eggs", "toast", "protein shake"];
  return items[0];
}

wakeUp();
```

**Output:**

```text
Ready to go to work!
```

### Execution Flow

```text
wakeUp()
   |
   |---- takeShower()
   |       |
   |       └── Returns and gets removed
   |
   |---- eatBreakfast()
   |       |
   |       └── cookFood()
   |              |
   |              └── Returns "eggs"
   |
   └── Prints "Ready to go to work!"
```

### Call Stack in Recursive Functions

Recursive functions repeatedly call themselves. Each call creates another stack frame.

For example:

```javascript
function recurse(n) {
  if (n === 0) return;

  recurse(n - 1);
}

recurse(3);
```

The calls are added in this order:

```text
recurse(3)
recurse(2)
recurse(1)
recurse(0)
```

When `recurse(0)` reaches the base case, the function returns. The previous calls then complete and are removed from the stack.

This process is called **stack unwinding**.

---

## 3. Our First Recursive Function: Countdown

Let's understand recursion using a simple countdown example.

**Problem:** Print numbers from the given number down to 1, followed by `"All done!"`.

### Iterative Approach

```javascript
function countdown(num) {
  for (let i = num; i > 0; i--) {
    console.log(i);
  }

  console.log("All done!");
}

countdown(5);
```

**Output:**

```text
5
4
3
2
1
All done!
```

### Recursive Approach

```javascript
function countdown(num) {
  if (num <= 0) {
    console.log("All done!");
    return;
  }

  console.log(num);

  countdown(num - 1);
}

countdown(5);
```

**Output:**

```text
5
4
3
2
1
All done!
```

### Understanding the Code

**Base Case:**

```javascript
if (num <= 0) {
  console.log("All done!");
  return;
}
```

When `num` becomes 0 or less, recursion stops.

**Recursive Call:**

```javascript
countdown(num - 1);
```

Every recursive call reduces the number by 1, moving toward the base case.

### Step-by-Step Execution

For `countdown(3)`:

| Function call | Action |
|---|---|
| `countdown(3)` | Prints 3 |
| `countdown(2)` | Prints 2 |
| `countdown(1)` | Prints 1 |
| `countdown(0)` | Prints All done! |

### Important Points

- The base case prevents infinite recursion.
- The recursive call must modify the input.
- The `return` statement stops execution at the base case.
- The call stack manages the recursive function calls.

---

## 4. Our Second Recursive Function: someRange()

### Problem

Write a function that calculates the sum of all positive integers from 1 to the given number.

For example:

```text
someRange(3) = 3 + 2 + 1 = 6
someRange(4) = 4 + 3 + 2 + 1 = 10
someRange(5) = 5 + 4 + 3 + 2 + 1 = 15
```

### Recursive Solution

```javascript
function someRange(num) {
  if (num === 1) {
    return 1;
  }

  return num + someRange(num - 1);
}

console.log(someRange(3)); // 6
console.log(someRange(4)); // 10
console.log(someRange(5)); // 15
```

### Understanding the Code

**Base Case:**

```javascript
if (num === 1) {
  return 1;
}
```

When the number becomes 1, the function returns 1 and stops calling itself.

**Recursive Case:**

```javascript
return num + someRange(num - 1);
```

The current number is added to the result of the recursive call with a smaller number.

### Step-by-Step Execution: someRange(3)

**Function calls:**

```text
someRange(3)
  3 + someRange(2)

someRange(2)
  2 + someRange(1)

someRange(1)
  Returns 1
```

**Stack unwinding:**

```text
someRange(1) = 1

someRange(2) = 2 + 1
             = 3

someRange(3) = 3 + 3
             = 6
```

**Final Answer:**

```javascript
someRange(3); // 6
```

### General Formula

```text
someRange(n) = n + (n - 1) + ... + 1
```

---

## 5. Writing Factorial Iteratively

### What Is Factorial?

Factorial is represented by the symbol `!`.

The factorial of a positive integer is the product of all positive integers from that number down to 1.

For example:

```text
4! = 4 × 3 × 2 × 1 = 24

5! = 5 × 4 × 3 × 2 × 1 = 120
```

Also:

```text
0! = 1
1! = 1
```

### Iterative Solution

```javascript
function factorial(num) {
  let total = 1;

  for (let i = num; i > 1; i--) {
    total *= i;
  }

  return total;
}

console.log(factorial(3)); // 6
console.log(factorial(4)); // 24
console.log(factorial(5)); // 120
```

### Understanding the Code

1. Initialize `total = 1`.
2. Start the loop from the given number.
3. Multiply `total` by the current value of `i`.
4. Decrease `i` until it reaches 1.
5. Return the final result.

### Example Walkthrough: factorial(3)

| Iteration | i | total |
|---|---:|---:|
| Initial | - | 1 |
| First | 3 | 3 |
| Second | 2 | 6 |
| End | 1 | 6 |

**Final result:** `6`

---

## 6. Writing Factorial Recursively

Now let's solve the same factorial problem using recursion.

### Recursive Solution

```javascript
function factorial(num) {
  if (num === 0 || num === 1) {
    return 1;
  }

  return num * factorial(num - 1);
}

console.log(factorial(3)); // 6
console.log(factorial(5)); // 120
console.log(factorial(7)); // 5040
```

### Understanding the Code

**Base Case:**

```javascript
if (num === 0 || num === 1) {
  return 1;
}
```

Factorial of both 0 and 1 is 1.

**Recursive Case:**

```javascript
return num * factorial(num - 1);
```

The current number is multiplied by the factorial of the previous number.

### Example Walkthrough: factorial(5)

**Call stack grows:**

```text
factorial(5) = 5 × factorial(4)

factorial(4) = 4 × factorial(3)

factorial(3) = 3 × factorial(2)

factorial(2) = 2 × factorial(1)

factorial(1) = 1
```

**Call stack resolves:**

```text
factorial(1) = 1

factorial(2) = 2 × 1
             = 2

factorial(3) = 3 × 2
             = 6

factorial(4) = 4 × 6
             = 24

factorial(5) = 5 × 24
             = 120
```

**Final result:**

```javascript
factorial(5); // 120
```

### Iterative vs Recursive Factorial

| Aspect | Iterative | Recursive |
|---|---|---|
| Approach | Uses loops | Calls itself |
| Code | Uses a loop variable | Uses a recursive call |
| Readability | Often easier for beginners | Can be concise |
| Performance | Usually less call overhead | Uses call stack memory |
| Memory | Usually O(1) auxiliary space | O(n) call stack space |

Both approaches solve the same problem. Recursion is useful when a problem naturally breaks into smaller versions of itself.

---

## 7. Common Recursion Pitfalls

Understanding common mistakes helps you write correct recursive functions.

### Pitfall 1: Missing or Incorrect Base Case

**Problem:** Without a proper base case, recursion keeps running until the call stack overflows.

Incorrect example:

```javascript
function factorial(num) {
  return num * factorial(num - 1);
}

factorial(2);
```

There is no stopping condition.

**Possible error:**

```text
Maximum call stack size exceeded
```

**Correct approach:**

```javascript
function factorial(num) {
  if (num === 0 || num === 1) {
    return 1;
  }

  return num * factorial(num - 1);
}
```

### Pitfall 2: Forgetting to Return

The recursive result must be returned when the caller needs that value.

Incorrect example:

```javascript
function factorial(num) {
  if (num === 1) {
    console.log(1);
  }

  return num * factorial(num - 1);
}
```

The base case logs a value but does not return it, so the recursion does not stop.

**Correct approach:**

```javascript
function factorial(num) {
  if (num === 1) {
    return 1;
  }

  return num * factorial(num - 1);
}
```

### Pitfall 3: Not Modifying the Input

Every recursive call must move closer to the base case.

Incorrect example:

```javascript
function factorial(num) {
  return num * factorial(num);
}
```

The input never changes.

**Correct approach:**

```javascript
function factorial(num) {
  if (num === 1) {
    return 1;
  }

  return num * factorial(num - 1);
}
```

### Pitfall 4: Incorrect Base Case Logic

The base case must actually stop execution.

Incorrect example:

```javascript
function factorial(num) {
  if (num === 1) {
    console.log(1);
  }

  return num * factorial(num - 1);
}
```

The function continues because it does not return from the base case.

**Correct approach:**

```javascript
function factorial(num) {
  if (num === 1) {
    return 1;
  }

  return num * factorial(num - 1);
}
```

### Recursion Debugging Checklist

- Is there a base case?
- Does the base case return the correct result?
- Does every recursive call make progress?
- Is the recursive result returned when needed?
- Does the function handle valid input correctly?
- Could the recursion exceed the JavaScript call stack?

---

## 8. Helper Method Recursion

### What Is Helper Method Recursion?

Helper Method Recursion is a pattern in which we define:

1. An outer function that initializes variables.
2. An inner helper function that performs recursive calls.

It is especially useful when we need to collect or accumulate results, such as building an array.

### Basic Pattern

```javascript
function outerFunction(params) {
  const result = [];

  function helperFunction(params) {
    // Base case

    // Recursive logic
    helperFunction(smallerParams);
  }

  helperFunction(initialParams);

  return result;
}
```

### Why Do We Need a Helper Function?

Consider a function that collects odd numbers from an array.

If the result array is created inside the recursive function, it is reinitialized with every call.

Incorrect example:

```javascript
function collectOddValues(nums) {
  let result = [];

  if (nums.length === 0) {
    return result;
  }

  if (nums[0] % 2 !== 0) {
    result.push(nums[0]);
  }

  return collectOddValues(nums.slice(1));
}
```

The values collected in one call are not carried into the next call.

### Correct Solution: Helper Method Recursion

```javascript
function collectOddValues(nums) {
  const result = [];

  function helper(inputArray) {
    // Base case
    if (inputArray.length === 0) {
      return;
    }

    // Check whether the first number is odd
    if (inputArray[0] % 2 !== 0) {
      result.push(inputArray[0]);
    }

    // Recursive call with the remaining array
    helper(inputArray.slice(1));
  }

  helper(nums);

  return result;
}

console.log(collectOddValues([1, 2, 3, 4, 5]));
// [1, 3, 5]
```

### Understanding the Code

**Outer Function:**

```javascript
const result = [];
```

Creates the result array once. It is shared by all helper calls.

**Helper Function:**

```javascript
function helper(inputArray) {
```

Handles the recursive logic.

**Base Case:**

```javascript
if (inputArray.length === 0) {
  return;
}
```

Stops when there are no elements left.

**Check for Odd Values:**

```javascript
if (inputArray[0] % 2 !== 0) {
  result.push(inputArray[0]);
}
```

Adds the first element if it is odd.

**Recursive Call:**

```javascript
helper(inputArray.slice(1));
```

Processes the remaining elements.

### Execution Example

Input:

```javascript
[1, 2, 3, 4, 5]
```

Processing:

```text
1 → Odd → Add to result
2 → Even → Skip
3 → Odd → Add to result
4 → Even → Skip
5 → Odd → Add to result
[] → Base case
```

Final result:

```javascript
[1, 3, 5]
```

### Key Takeaways

- The outer function initializes the result array.
- The helper function handles recursion.
- The same result array is shared across recursive calls.
- This pattern is useful when accumulating data.

---

## 9. Pure Recursion

### What Is Pure Recursion?

Pure Recursion is a technique where the recursive function is completely self-contained.

It does not depend on:

- External result variables.
- Nested helper functions.
- Variables maintained outside the recursive function.

Instead, the function builds and returns the result through recursive calls.

### Example: Collect Odd Values

```javascript
function collectOddValues(arr) {
  let newArray = [];

  // Base case
  if (arr.length === 0) {
    return newArray;
  }

  // Check whether the first value is odd
  if (arr[0] % 2 !== 0) {
    newArray.push(arr[0]);
  }

  // Combine current result with the recursive result
  newArray = newArray.concat(
    collectOddValues(arr.slice(1))
  );

  return newArray;
}

console.log(collectOddValues([1, 2, 3, 4, 5]));
// [1, 3, 5]
```

### Understanding the Code

**Step 1: Initialize a new array**

```javascript
let newArray = [];
```

Each recursive call creates its own local result array.

**Step 2: Base Case**

```javascript
if (arr.length === 0) {
  return newArray;
}
```

Returns an empty array when there are no elements left.

**Step 3: Check the First Element**

```javascript
if (arr[0] % 2 !== 0) {
  newArray.push(arr[0]);
}
```

If the first element is odd, add it to the local array.

**Step 4: Recursive Call and Concatenation**

```javascript
newArray = newArray.concat(
  collectOddValues(arr.slice(1))
);
```

Processes the remaining array and combines the returned values.

**Step 5: Return the Result**

```javascript
return newArray;
```

Returns the combined array.

### Example Walkthrough

Input:

```javascript
[1, 2, 3, 4, 5]
```

Each call processes the first element:

| Call | First element | Local result |
|---|---:|---|
| 1 | 1 | [1] |
| 2 | 2 | [] |
| 3 | 3 | [3] |
| 4 | 4 | [] |
| 5 | 5 | [5] |
| 6 | None | [] |

### Building the Result During Stack Unwinding

```text
Call 6 returns []

Call 5 returns [5] + []
              = [5]

Call 4 returns [] + [5]
              = [5]

Call 3 returns [3] + [5]
              = [3, 5]

Call 2 returns [] + [3, 5]
              = [3, 5]

Call 1 returns [1] + [3, 5]
              = [1, 3, 5]
```

Final output:

```javascript
[1, 3, 5]
```

### Helper Method Recursion vs Pure Recursion

| Helper Method Recursion | Pure Recursion |
|---|---|
| Uses an outer result variable | Builds the result inside the function |
| Uses a nested helper function | Uses a single recursive function |
| Shared result array | Each call creates a local array |
| Often easier to understand for accumulation | Can be concise but harder to trace |

### Advantages of Pure Recursion

- No external result variable is required.
- The function is self-contained.
- Results are built through returned values.
- It encourages understanding how recursive calls resolve.

---

## 10. Recursion Complexity

Time and space complexity depend on the recursive algorithm.

### Examples

| Function | Time Complexity | Auxiliary Space |
|---|---|---|
| countdown(n) | O(n) | O(n) |
| someRange(n) | O(n) | O(n) |
| factorial(n) | O(n) | O(n) |

Why is recursive auxiliary space O(n) in these examples?

Because each recursive call adds a new function frame to the call stack, and the maximum depth is proportional to `n`.

**Important:** The pure recursion array example also creates and concatenates arrays. Its total time and memory costs are higher than simply counting the recursive calls; do not assume it has the same practical cost as the helper method approach.

---

## 11. Interview Questions

### Q1. What is recursion?

Recursion is a technique in which a function calls itself to solve smaller versions of a problem.

### Q2. What is a base case?

A base case is the stopping condition that prevents further recursive calls.

### Q3. What happens if a recursive function has no base case?

It continues making function calls until the call stack overflows.

### Q4. What is stack unwinding?

Stack unwinding is the process in which recursive calls return and are removed from the call stack after the base case is reached.

### Q5. What is the difference between recursion and iteration?

Iteration uses loops such as `for` and `while`, while recursion uses function calls to repeat a process.

### Q6. What is helper method recursion?

It is a pattern where an outer function initializes variables and an inner helper function performs recursive calls.

### Q7. What is pure recursion?

Pure recursion solves a problem using a self-contained recursive function without external helper methods or shared result variables.

### Q8. What is a stack overflow?

A stack overflow occurs when the call stack exceeds its available capacity, often because of excessive or infinite recursive calls.

### Q9. Is recursion always better than iteration?

No. Recursion can make some problems easier to express, but iteration often avoids function-call overhead and uses less auxiliary memory.

### Q10. What is the role of the return statement in recursion?

It returns the result to the previous function call and allows the recursive calls to resolve.

---

## 12. Practice Exercises

Try solving these problems without looking at the solutions first.

### Beginner

1. Write a recursive function to print numbers from 10 to 1.
2. Write a recursive function to calculate the sum of numbers from 1 to `n`.
3. Write a recursive function to calculate the factorial of a number.
4. Write a recursive function to print each character of a string.

### Intermediate

5. Write a recursive function to collect all odd numbers from an array.
6. Write a recursive function to calculate the power of a number.
7. Write a recursive function to reverse a string.
8. Write a recursive function to check whether a string is a palindrome.

### Challenge

9. Write a recursive function to find the maximum value in an array.
10. Write a recursive function to calculate the sum of all numbers in an array.

---

## 13. Chapter Summary

In this chapter, we learned:

- What recursion is and how recursive functions work.
- The importance of base cases and recursive cases.
- How the JavaScript call stack works.
- How stack unwinding resolves recursive calls.
- Countdown using iteration and recursion.
- Calculating a range sum using `someRange()`.
- Factorial using iterative and recursive approaches.
- Common recursion mistakes and how to avoid them.
- Helper Method Recursion.
- Pure Recursion.
- Basic time and space complexity of recursive functions.

### Golden Rules of Recursion

1. Always define a base case.
2. Make sure every recursive call progresses toward the base case.
3. Return the correct value when the result is needed.
4. Understand how the call stack grows and unwinds.
5. Watch out for stack overflow and unnecessary memory usage.

### Self-Assessment Checklist

- [ ] I understand what recursion is.
- [ ] I can identify a base case.
- [ ] I can write a simple recursive function.
- [ ] I understand the call stack and stack unwinding.
- [ ] I can calculate factorial using recursion.
- [ ] I understand helper method recursion.
- [ ] I understand pure recursion.
- [ ] I can identify common recursion mistakes.
- [ ] I can analyze basic recursive time and space complexity.
