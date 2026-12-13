# Chapter 02: Big O Notation

## 1. Introduction to Big O Notation

Big O Notation is a mathematical way to describe how an algorithm's performance changes as the input size increases.

It helps us understand:

- How much time an algorithm takes.
- How much memory an algorithm uses.
- How efficiently an algorithm handles large inputs.
- Which solution performs better when multiple solutions solve the same problem.

### Definition

Big O Notation describes the growth rate of an algorithm's time or space requirements in relation to its input size.

**Example:**

Imagine two functions that calculate the sum of numbers from 1 to `n`.

Both functions produce the same result, but their performance is different.

```javascript
// Solution 1: Using a loop
function addUpToFirst(n) {
  let total = 0;

  for (let i = 1; i <= n; i++) {
    total += i;
  }

  return total;
}

// Solution 2: Using a mathematical formula
function addUpToSecond(n) {
  return (n * (n + 1)) / 2;
}

console.log(addUpToFirst(3));  // 6
console.log(addUpToSecond(3)); // 6
```

**Performance analysis:**

| Solution | Approach | Time Complexity |
|---|---|---|
| `addUpToFirst()` | Loop | O(n) |
| `addUpToSecond()` | Mathematical formula | O(1) |

**Explanation:**

- The first solution performs more operations as `n` increases.
- The second solution performs a fixed number of operations.
- Therefore, the second solution has better time complexity.

**Important:** Big O focuses on the general growth pattern, not the exact execution time in milliseconds.

---

## 2. Why Do We Need Big O Notation?

There can be multiple ways to solve the same programming problem.

Big O helps us compare those solutions based on their efficiency.

### Main Reasons

1. **Performance Analysis:** Understand how an algorithm behaves as input grows.
2. **Optimization:** Identify inefficient code and improve it.
3. **Scalability:** Understand whether an application can handle large datasets.
4. **Problem Solving:** Choose a better approach among multiple solutions.
5. **Technical Interviews:** Explain the efficiency of your code.

### Real-World Example

Imagine an e-commerce application containing:

- 100 products
- 10,000 products
- 1,000,000 products

A solution that works well with 100 products may become slow when handling one million products.

Big O helps us understand how an algorithm scales with increasing data.

---

## 3. Understanding Input Size (n)

In Big O Notation, `n` generally represents the size of the input.

For example:

```javascript
const numbers = [10, 20, 30, 40, 50];

console.log(numbers.length); // 5
```

Here:

```text
n = 5
```

If the array contains 100 elements:

```text
n = 100
```

If the array contains 1,000 elements:

```text
n = 1000
```

As input size increases, the number of operations may also increase.

---

## 4. Time Complexity

Time Complexity describes how the number of operations performed by an algorithm grows as the input size increases.

It does not measure the exact execution time in seconds.

### Common Time Complexities

| Complexity | Name | Performance |
|---|---|---|
| O(1) | Constant Time | Excellent |
| O(log n) | Logarithmic Time | Very Good |
| O(n) | Linear Time | Good |
| O(n log n) | Linearithmic Time | Moderate |
| O(n²) | Quadratic Time | Slow for large inputs |
| O(2ⁿ) | Exponential Time | Very Slow for large inputs |

### Growth Visualization

The following visualization compares how common time complexities grow as input size increases.

<LearningViz type_id="BIG_O_TIME_COMPLEXITY" />

**Remember:** The slower the growth rate, the more scalable the algorithm generally is.

---

## 5. Common Big O Complexities with JavaScript Examples

### 5.1 O(1) – Constant Time

Constant Time means the number of operations does not depend on the input size.

**Example:**

```javascript
function getFirstElement(arr) {
  return arr[0];
}

console.log(getFirstElement([10, 20, 30, 40]));

// Output: 10
```

**Explanation:**

- The function accesses only the first element.
- It does not matter whether the array contains 4 or 10,000 elements.
- The operation remains constant.

**Time Complexity:** O(1)

**Real-world example:** Accessing a product by its ID from a key-based lookup object.

### 5.2 O(n) – Linear Time

Linear Time means the number of operations increases proportionally with the input size.

**Example:**

```javascript
function printNumbers(arr) {
  for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
  }
}

printNumbers([10, 20, 30, 40]);
```

**Explanation:**

If the array contains:

- 4 elements → 4 iterations.
- 100 elements → 100 iterations.
- 1,000 elements → 1,000 iterations.

The number of operations grows with `n`.

**Time Complexity:** O(n)

**Real-world example:** Displaying or processing every product in a product list.

### 5.3 O(n²) – Quadratic Time

Quadratic Time usually occurs when one loop runs inside another loop, and both depend on the same input size.

**Example:**

```javascript
function printAllPairs(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j);
    }
  }
}

printAllPairs(3);
```

**Explanation:**

For `n = 3`:

- Outer loop runs 3 times.
- Inner loop runs 3 times for every outer iteration.
- Total operations = 3 × 3 = 9.

For `n = 100`:

- Total operations = 100 × 100 = 10,000.

**Time Complexity:** O(n²)

**Real-world example:** Comparing every product with every other product in a collection.

### 5.4 O(log n) – Logarithmic Time

Logarithmic Time means the input size is reduced by a constant factor during each step.

A common example is Binary Search.

**Example:**

```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) {
      return mid;
    }

    if (arr[mid] < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return -1;
}

const numbers = [10, 20, 30, 40, 50, 60, 70];

console.log(binarySearch(numbers, 50));

// Output: 4
```

**Explanation:**

- Binary Search works on sorted data.
- It checks the middle element.
- It eliminates half of the remaining search space after each unsuccessful comparison.
- It continues until the target is found or no elements remain.

**Time Complexity:** O(log n)

**Example of logarithmic reduction:**

```text
n = 8

8 → 4 → 2 → 1

Number of divisions = 3

log₂(8) = 3
```

**Real-world example:** Searching for an item in a sorted collection using Binary Search.

### 5.5 O(n log n) – Linearithmic Time

Linearithmic Time commonly appears in efficient sorting algorithms.

Examples include:

- Merge Sort
- Quick Sort (average case)

**Example:**

```javascript
const numbers = [8, 3, 5, 1, 9, 2];

numbers.sort((a, b) => a - b);

console.log(numbers);

// Output: [1, 2, 3, 5, 8, 9]
```

**Explanation:**

Efficient sorting algorithms often divide the problem into smaller parts and process those parts.

Their growth is commonly expressed as O(n log n).

**Time Complexity:**

- Merge Sort: O(n log n).
- Quick Sort: O(n log n) average case, O(n²) worst case.

**Real-world example:** Sorting products by price or rating.

### 5.6 O(2ⁿ) – Exponential Time

Exponential Time means the number of operations can double when the input size increases by one.

A common example is a recursive solution that explores two branches at every step.

**Example:**

```javascript
function fibonacci(n) {
  if (n <= 1) {
    return n;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(5));

// Output: 5
```

**Explanation:**

- Each function call can create two additional recursive calls.
- Many calculations are repeated.
- The number of calls grows rapidly as `n` increases.

**Time Complexity:** O(2ⁿ) as a common upper-bound description.

**Real-world example:** Some brute-force solutions that explore every possible combination.

---

## 6. Understanding Big O Through Loops

Loops are one of the easiest ways to identify time complexity.

### Example 1: Single Loop

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }
}
```

The loop runs `n` times.

**Time Complexity:** O(n)

### Example 2: Two Separate Loops

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }

  for (let j = 0; j < n; j++) {
    console.log(j);
  }
}
```

The first loop runs `n` times, and the second loop also runs `n` times.

Total operations:

```text
n + n = 2n
```

After removing the constant:

**Time Complexity:** O(n)

### Example 3: Nested Loops

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j);
    }
  }
}
```

Total operations:

```text
n × n = n²
```

**Time Complexity:** O(n²)

### Example 4: Loop That Divides Input

```javascript
function example(n) {
  while (n > 1) {
    n = Math.floor(n / 2);
  }
}
```

The input is divided by 2 during every iteration.

**Time Complexity:** O(log n)

---

## 7. Important Examples: Add Up to First and Add Up to Second

This is an important comparison from the course.

### Solution 1: Using a Loop

```javascript
function addUpToFirst(n) {
  let total = 0;

  for (let i = 1; i <= n; i++) {
    total += i;
  }

  return total;
}

console.log(addUpToFirst(3));

// Output: 6
```

**Explanation:**

For `n = 3`:

| Iteration | Calculation | Total |
|---|---|---:|
| 1 | 0 + 1 | 1 |
| 2 | 1 + 2 | 3 |
| 3 | 3 + 3 | 6 |

The loop executes `n` times.

**Time Complexity:** O(n)

### Solution 2: Using a Mathematical Formula

```javascript
function addUpToSecond(n) {
  return (n * (n + 1)) / 2;
}

console.log(addUpToSecond(3));

// Output: 6
```

**Explanation:**

This solution uses the formula:

```text
Sum = n × (n + 1) / 2
```

It performs a fixed number of arithmetic operations.

**Time Complexity:** O(1)

### Comparison

| Factor | Loop Approach | Formula Approach |
|---|---|---|
| Approach | Iteration | Mathematics |
| Operations | Increase with n | Remain constant |
| Time Complexity | O(n) | O(1) |
| Scalability | Less efficient | More efficient |

**Conclusion:** Both solutions return the same output, but the mathematical formula has better time complexity.

---

## 8. Simplifying Big O Expressions

When calculating Big O, we focus on the dominant term.

We ignore constants and smaller terms because they become less significant as input size grows.

### Rule 1: Ignore Constants

```text
O(2n) = O(n)

O(5n) = O(n)

O(100n) = O(n)
```

**Explanation:** Constant multipliers do not change the growth category.

### Rule 2: Ignore Smaller Terms

```text
O(n + 10) = O(n)

O(n² + n) = O(n²)

O(n² + 5n + 8) = O(n²)
```

**Explanation:** The largest-growing term dominates the expression.

### Rule 3: Separate Loops Are Added

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }

  for (let j = 0; j < n; j++) {
    console.log(j);
  }
}
```

Complexity:

```text
O(n + n)

O(2n)

O(n)
```

### Rule 4: Nested Loops Are Multiplied

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j);
    }
  }
}
```

Complexity:

```text
O(n × n)

O(n²)
```

### Rule 5: Different Input Sizes

```javascript
function example(arr1, arr2) {
  for (let i = 0; i < arr1.length; i++) {
    console.log(arr1[i]);
  }

  for (let j = 0; j < arr2.length; j++) {
    console.log(arr2[j]);
  }
}
```

Let:

- `n` = length of `arr1`
- `m` = length of `arr2`

Complexity:

```text
O(n + m)
```

Do not simplify this to O(n), because the two input sizes are independent.

---

## 9. Special Examples: At Least Five and At Most Five

### Example 1: Log at Least Five

```javascript
function logAtLeastFive(n) {
  for (let i = 1; i <= Math.max(5, n); i++) {
    console.log(i);
  }
}

logAtLeastFive(3);
```

If `n = 3`, the function logs:

```text
1
2
3
4
5
```

If `n = 10`, it logs:

```text
1
2
3
...
10
```

**Time Complexity:** O(n)

The loop grows with `n`. The minimum of five iterations does not change the overall growth rate.

### Example 2: Log at Most Five

```javascript
function logAtMostFive(n) {
  for (let i = 1; i <= Math.min(5, n); i++) {
    console.log(i);
  }
}

logAtMostFive(10);
```

Output:

```text
1
2
3
4
5
```

The loop executes at most five times, regardless of how large `n` becomes.

**Time Complexity:** O(1)

---

## 10. Time Complexity Rules of Thumb

| Operation | Typical Time Complexity |
|---|---|
| Addition | O(1) |
| Subtraction | O(1) |
| Multiplication | O(1) |
| Division | O(1) |
| Variable assignment | O(1) |
| Array access by index | O(1) |
| Object property access by key | O(1) |
| Single loop over n elements | O(n) |
| Nested loops over n elements | O(n²) |
| Binary Search | O(log n) |

**Important:** These are common algorithm-analysis assumptions. The complexity of a complete operation can also depend on the work performed inside it.

---

## 11. Space Complexity

Space Complexity describes how much additional memory an algorithm needs as the input size increases.

It is also expressed using Big O notation.

### What is Auxiliary Space?

Auxiliary Space refers to the extra memory used by an algorithm, excluding the input itself.

When analyzing auxiliary space, we focus on the additional memory created by the algorithm.

### Common Space Complexities

| Complexity | Meaning |
|---|---|
| O(1) | Constant additional space |
| O(n) | Additional space grows linearly |
| O(n²) | Additional space grows quadratically |

### Example 1: Constant Space – O(1)

```javascript
function sum(arr) {
  let total = 0;

  for (let i = 0; i < arr.length; i++) {
    total += arr[i];
  }

  return total;
}

console.log(sum([10, 20, 30]));

// Output: 60
```

**Space Analysis:**

- `total` uses one variable.
- `i` uses one variable.
- No additional array or object is created.
- The additional memory remains constant as the input grows.

**Auxiliary Space Complexity:** O(1)

### Example 2: Linear Space – O(n)

```javascript
function double(arr) {
  const newArray = [];

  for (let i = 0; i < arr.length; i++) {
    newArray.push(arr[i] * 2);
  }

  return newArray;
}

console.log(double([10, 20, 30]));

// Output: [20, 40, 60]
```

**Space Analysis:**

- A new array is created.
- Each input element produces one new element.
- The new array grows as the input size increases.

**Auxiliary Space Complexity:** O(n)

### Example 3: Object Space – O(n)

```javascript
function createUserMap(users) {
  const userMap = {};

  for (const user of users) {
    userMap[user.id] = user.name;
  }

  return userMap;
}
```

**Space Analysis:**

- A new object is created.
- Each user adds a key-value pair.
- The object grows with the number of users.

**Auxiliary Space Complexity:** O(n)

---

## 12. Space Complexity Rules of Thumb

### Primitive Values

Numbers, booleans, `null`, and `undefined` are generally treated as constant-space values in basic Big O analysis.

```javascript
const age = 29;
const isDeveloper = true;
const result = null;
```

**Space Complexity:** O(1)

### Strings

A string containing `n` characters generally requires O(n) space.

```javascript
const name = "Kishan Bairisal";
```

**Space Complexity:** O(n), where n is the string length.

### Arrays

An array containing `n` elements requires O(n) space.

```javascript
const numbers = [10, 20, 30, 40, 50];
```

**Space Complexity:** O(n)

### Objects

An object containing `n` properties requires O(n) space.

```javascript
const user = {
  id: 1,
  name: "Kishan",
  role: "React Native Developer",
};
```

**Space Complexity:** O(n), where n is the number of properties.

### Loops

A loop does not automatically increase space complexity.

```javascript
function printNumbers(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }
}
```

The loop uses a fixed number of variables.

**Space Complexity:** O(1)

---

## 13. Understanding Logarithms

Logarithms are important for understanding algorithms with O(log n) time complexity.

### What is a Logarithm?

A logarithm is the inverse of exponentiation.

Example:

```text
2³ = 8

log₂(8) = 3
```

This means:

How many times must we multiply 2 by itself to get 8?

Answer: 3 times.

### Common Logarithmic Bases

| Type | Example |
|---|---|
| Binary Logarithm | log₂(16) = 4 |
| Base 10 Logarithm | log₁₀(100) = 2 |
| Natural Logarithm | logₑ |

### Logarithms in Big O

In algorithm analysis, binary logarithms are common, but the base is usually omitted.

For Big O analysis:

```text
O(log₂ n) = O(log n)
```

The growth rate is the important part.

### Example 1: n = 8

```text
8 → 4 → 2 → 1

Divided by 2 three times.

log₂(8) = 3
```

### Example 2: n = 16

```text
16 → 8 → 4 → 2 → 1

Divided by 2 four times.

log₂(16) = 4
```

### Example 3: n = 32

```text
32 → 16 → 8 → 4 → 2 → 1

Divided by 2 five times.

log₂(32) = 5
```

**Key Point:** Logarithmic algorithms are efficient for large inputs because the remaining problem size decreases quickly.

### Where Are Logarithms Used?

- Binary Search
- Merge Sort
- Quick Sort (average-case analysis)
- Divide-and-conquer algorithms
- Some recursive algorithms

---

## 14. Comparing Time and Space Complexity

Time Complexity and Space Complexity measure different aspects of algorithm performance.

| Factor | Time Complexity | Space Complexity |
|---|---|---|
| Measures | Growth in operations | Growth in memory usage |
| Focus | Execution work | Memory requirements |
| Example | O(n) | O(n) |
| Goal | Reduce unnecessary operations | Reduce unnecessary memory |

### Example: Two Solutions

```javascript
// Solution 1: Uses constant additional space
function doubleValues(arr) {
  let total = 0;

  for (let i = 0; i < arr.length; i++) {
    total += arr[i] * 2;
  }

  return total;
}

// Solution 2: Creates a new array
function doubleArray(arr) {
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    result.push(arr[i] * 2);
  }

  return result;
}
```

| Function | Time Complexity | Auxiliary Space |
|---|---|---|
| `doubleValues()` | O(n) | O(1) |
| `doubleArray()` | O(n) | O(n) |

Both functions process all elements, but the second function creates additional memory.

---

## 15. Practical DSA Example in React Native

Consider a React Native application displaying a list of products.

### Example 1: Searching for a Product

```javascript
const products = [
  { id: 1, name: "Mobile" },
  { id: 2, name: "Laptop" },
  { id: 3, name: "Tablet" },
];

function findProduct(products, productId) {
  return products.find(product => product.id === productId);
}

const result = findProduct(products, 2);

console.log(result);

// Output: { id: 2, name: "Laptop" }
```

**Time Complexity:** O(n) in the worst case.

The `find()` method may need to check every element.

### Example 2: Filtering Products

```javascript
function filterProducts(products, searchText) {
  return products.filter(product =>
    product.name.toLowerCase().includes(searchText.toLowerCase())
  );
}

console.log(filterProducts(products, "mob"));
```

**Time Complexity:** O(n) under the usual assumption that each string comparison takes bounded time.

**Auxiliary Space:** O(n) in the worst case because `filter()` creates a new array.

### Example 3: Direct Object Lookup

```javascript
const productMap = {
  1: "Mobile",
  2: "Laptop",
  3: "Tablet",
};

function getProduct(productId) {
  return productMap[productId];
}

console.log(getProduct(2));

// Output: Laptop
```

**Average Time Complexity:** O(1)

Direct key-based object lookup is typically constant time.

**Learning:** Choosing the right data structure can improve application performance.

---

## 16. Important Interview Questions

### Q1. What is Big O Notation?

Big O Notation describes how the time or space requirements of an algorithm grow as the input size increases.

### Q2. Why is Big O important?

It helps developers compare algorithms, understand scalability, and optimize code.

### Q3. What is Time Complexity?

Time Complexity describes how the number of operations performed by an algorithm grows with input size.

### Q4. What is Space Complexity?

Space Complexity describes how memory requirements grow as the input size increases.

### Q5. What is the difference between O(1) and O(n)?

- O(1): The number of operations remains constant.
- O(n): The number of operations grows proportionally with input size.

### Q6. What is O(n²)?

O(n²) is quadratic time complexity. It commonly appears when two loops iterate over the same input size.

### Q7. What is O(log n)?

O(log n) is logarithmic time complexity. The problem size is reduced by a constant factor during each step.

### Q8. Why is Binary Search O(log n)?

Binary Search eliminates half of the remaining search space after each comparison.

### Q9. What is the difference between O(n) and O(n²)?

O(n) grows linearly, while O(n²) grows quadratically. O(n²) becomes much less efficient for large inputs.

### Q10. What is auxiliary space?

Auxiliary space is the additional memory used by an algorithm, excluding the input.

### Q11. What is the time complexity of a nested loop?

If both loops execute `n` times, the time complexity is O(n²).

### Q12. What is the time complexity of two separate loops?

If both loops execute `n` times, the total complexity is O(n + n), which simplifies to O(n).

### Q13. What is the time complexity of accessing an array element by index?

O(1), because direct index access is typically constant time.

### Q14. What is the time complexity of Merge Sort?

O(n log n).

### Q15. What is the average and worst-case time complexity of Quick Sort?

- Average case: O(n log n).
- Worst case: O(n²).

---

## 17. Practice Questions

Try solving these questions without looking at the answers.

### Question 1

Find the time complexity:

```javascript
function example(n) {
  console.log(n);
}
```

### Question 2

Find the time complexity:

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }
}
```

### Question 3

Find the time complexity:

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j);
    }
  }
}
```

### Question 4

Find the time complexity:

```javascript
function example(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }

  for (let j = 0; j < n; j++) {
    console.log(j);
  }
}
```

### Question 5

Find the time complexity:

```javascript
function example(n) {
  while (n > 1) {
    n = Math.floor(n / 2);
  }
}
```

### Question 6

Find the space complexity:

```javascript
function example(arr) {
  let total = 0;

  for (let i = 0; i < arr.length; i++) {
    total += arr[i];
  }

  return total;
}
```

### Question 7

Find the space complexity:

```javascript
function example(arr) {
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    result.push(arr[i] * 2);
  }

  return result;
}
```

### Question 8

Simplify the following expression:

```text
O(5n + 10)
```

### Question 9

Simplify the following expression:

```text
O(n² + 3n + 10)
```

### Question 10

What is the time complexity of Binary Search?

---

## 18. Practice Answers

| Question | Answer |
|---|---|
| 1 | O(1) |
| 2 | O(n) |
| 3 | O(n²) |
| 4 | O(n) |
| 5 | O(log n) |
| 6 | O(1) auxiliary space |
| 7 | O(n) auxiliary space |
| 8 | O(n) |
| 9 | O(n²) |
| 10 | O(log n) |

---

## 19. Chapter Summary

### Important Concepts

- Big O describes algorithm growth as input size increases.
- Time Complexity measures the growth in operations.
- Space Complexity measures the growth in memory usage.
- O(1) represents constant time.
- O(log n) represents logarithmic time.
- O(n) represents linear time.
- O(n log n) represents linearithmic time.
- O(n²) represents quadratic time.
- O(2ⁿ) represents exponential time.
- Separate loops are added.
- Nested loops are multiplied.
- Constants and smaller terms are ignored when simplifying.
- Binary Search is a common example of O(log n).
- Auxiliary Space measures additional memory used by an algorithm.

### Key Rules to Remember

```text
O(2n)       → O(n)

O(n + 10)   → O(n)

O(n + n)    → O(n)

O(n × n)    → O(n²)

O(n² + n)   → O(n²)
```

### Final Learning Goal

Before moving to the next chapter, make sure you can:

- Identify time complexity from JavaScript code.
- Identify space complexity from JavaScript code.
- Analyze single and nested loops.
- Simplify Big O expressions.
- Explain the difference between O(1), O(log n), O(n), and O(n²).
- Compare two solutions to the same problem.

---
