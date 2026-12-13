# Chapter 08: Recursion Problem Set

## Introduction

In the previous chapter, we learned:

- What recursion is.
- Base cases and recursive calls.
- How the call stack works.
- Stack unwinding.
- Helper Method Recursion.
- Pure Recursion.

Now, let's apply these concepts to practical coding problems.

### Problems Covered

1. `power()` – Calculate the power of a number.
2. `factorial()` – Calculate the factorial of a number.
3. `productOfArray()` – Calculate the product of array elements.
4. `recursiveRange()` – Calculate the sum of numbers from 0 to n.
5. `fib()` – Find the nth Fibonacci number.

---

## 1. power()

### Problem Statement

Write a function called `power` that accepts a base and an exponent.

The function should return the base raised to the given exponent.

It should behave like JavaScript's `Math.pow()` for non-negative integer exponents.

### Examples

```javascript
power(2, 0); // 1
power(2, 2); // 4
power(2, 4); // 16
power(3, 3); // 27
```

### Approach

We can solve this problem using recursion.

**Base Case:**

If the exponent is 0, return 1.

Any non-zero number raised to the power 0 equals 1.

**Recursive Case:**

Multiply the base by the result of the same function with the exponent reduced by 1.

### Solution

```javascript
function power(base, exponent) {
  // Base case
  if (exponent === 0) {
    return 1;
  }

  // Recursive case
  return base * power(base, exponent - 1);
}

console.log(power(2, 0)); // 1
console.log(power(2, 2)); // 4
console.log(power(2, 4)); // 16
console.log(power(3, 3)); // 27
```

### Dry Run: power(2, 4)

```text
power(2, 4)
= 2 * power(2, 3)

= 2 * 2 * power(2, 2)

= 2 * 2 * 2 * power(2, 1)

= 2 * 2 * 2 * 2 * power(2, 0)

= 2 * 2 * 2 * 2 * 1

= 16
```

### Complexity Analysis

- **Time Complexity:** O(n), where n is the exponent.
- **Space Complexity:** O(n), due to recursive call stack depth.

### Key Takeaways

- The base case is `exponent === 0`.
- Each recursive call reduces the exponent.
- The result is calculated while the call stack unwinds.

---

## 2. factorial()

### Problem Statement

Write a function called `factorial` that accepts a number and returns its factorial.

Factorial is the product of an integer and all positive integers below it.

### Mathematical Examples

```text
0! = 1

1! = 1

2! = 2 × 1 = 2

4! = 4 × 3 × 2 × 1 = 24

5! = 5 × 4 × 3 × 2 × 1 = 120
```

### Approach

**Base Case:**

If the number is 0 or 1, return 1.

**Recursive Case:**

Multiply the current number by the factorial of the previous number.

### Solution

```javascript
function factorial(num) {
  // Handle invalid negative input
  if (num < 0) {
    throw new RangeError("Factorial is not defined for negative integers");
  }

  // Base case
  if (num === 0 || num === 1) {
    return 1;
  }

  // Recursive case
  return num * factorial(num - 1);
}

console.log(factorial(0)); // 1
console.log(factorial(1)); // 1
console.log(factorial(2)); // 2
console.log(factorial(4)); // 24
console.log(factorial(7)); // 5040
```

### Dry Run: factorial(4)

**Recursive calls:**

```text
factorial(4)
= 4 * factorial(3)

factorial(3)
= 3 * factorial(2)

factorial(2)
= 2 * factorial(1)

factorial(1)
= 1
```

**Stack unwinding:**

```text
factorial(1) = 1

factorial(2) = 2 * 1
             = 2

factorial(3) = 3 * 2
             = 6

factorial(4) = 4 * 6
             = 24
```

**Final Answer:**

```javascript
factorial(4); // 24
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(n), due to recursive calls.

### Important Notes

- Factorial of 0 is always 1.
- Factorial of 1 is 1.
- Negative integers are not valid factorial inputs.
- This implementation is intended for non-negative integer inputs.

---

## 3. productOfArray()

### Problem Statement

Write a function called `productOfArray` that accepts an array of numbers and returns the product of all elements.

### Examples

```javascript
productOfArray([1, 2, 3]); // 6

productOfArray([1, 2, 3, 10]); // 60

productOfArray([2, 4, 6]); // 48

productOfArray([]); // 1
```

### Approach

We can solve this problem by multiplying the first element by the product of the remaining elements.

**Base Case:**

If the array is empty, return 1.

Why 1?

Because multiplying by 1 does not change the result. It is the multiplicative identity.

**Recursive Case:**

Multiply the first element by the result of the recursive call on the remaining array.

### Solution 1: Using slice()

```javascript
function productOfArray(arr) {
  // Base case
  if (arr.length === 0) {
    return 1;
  }

  // Recursive case
  return arr[0] * productOfArray(arr.slice(1));
}

console.log(productOfArray([1, 2, 3])); // 6

console.log(productOfArray([1, 2, 3, 10])); // 60

console.log(productOfArray([2, 4, 6])); // 48
```

### Dry Run

Input:

```javascript
productOfArray([1, 2, 3]);
```

**Recursive calls:**

```text
productOfArray([1, 2, 3])
= 1 * productOfArray([2, 3])

= 1 * 2 * productOfArray([3])

= 1 * 2 * 3 * productOfArray([])

= 1 * 2 * 3 * 1

= 6
```

### Solution 2: Using an Index

Instead of creating a new array with `slice()` on every call, we can use an index.

```javascript
function productOfArray(arr, index = 0) {
  // Base case
  if (index >= arr.length) {
    return 1;
  }

  // Recursive case
  return arr[index] * productOfArray(arr, index + 1);
}

console.log(productOfArray([1, 2, 3])); // 6

console.log(productOfArray([1, 2, 3, 10])); // 60
```

### Complexity Analysis

For the index-based solution:

- **Time Complexity:** O(n).
- **Space Complexity:** O(n), due to recursive call stack depth.

For the `slice()` solution, creating sliced arrays also takes time and memory. Its overall work can be O(n²) because each call copies the remaining elements.

### Key Takeaways

- The base case is an empty array.
- The recursive function processes one element at a time.
- The index-based approach avoids repeatedly copying array slices.
- The empty array returns 1 because it is the multiplicative identity.

---

## 4. recursiveRange()

### Problem Statement

Write a function called `recursiveRange` that accepts a number and returns the sum of all numbers from 0 to that number.

### Examples

```javascript
recursiveRange(6); // 21

recursiveRange(10); // 55

recursiveRange(5); // 15

recursiveRange(0); // 0
```

### Mathematical Explanation

For example:

```text
recursiveRange(6)

= 6 + 5 + 4 + 3 + 2 + 1 + 0

= 21
```

### Approach

**Base Case:**

When the number becomes 0, return 0.

**Recursive Case:**

Add the current number to the result of the recursive call with the number reduced by 1.

### Solution

```javascript
function recursiveRange(num) {
  // Base case
  if (num === 0) {
    return 0;
  }

  // Recursive case
  return num + recursiveRange(num - 1);
}

console.log(recursiveRange(6)); // 21

console.log(recursiveRange(10)); // 55

console.log(recursiveRange(5)); // 15

console.log(recursiveRange(0)); // 0
```

### Dry Run: recursiveRange(6)

**Recursive calls:**

```text
recursiveRange(6)
= 6 + recursiveRange(5)

= 6 + 5 + recursiveRange(4)

= 6 + 5 + 4 + recursiveRange(3)

= 6 + 5 + 4 + 3 + recursiveRange(2)

= 6 + 5 + 4 + 3 + 2 + recursiveRange(1)

= 6 + 5 + 4 + 3 + 2 + 1 + recursiveRange(0)
```

**Base case:**

```text
recursiveRange(0) = 0
```

**Final calculation:**

```text
6 + 5 + 4 + 3 + 2 + 1 + 0 = 21
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(n), due to recursive call stack depth.

### Key Takeaways

- The base case is `num === 0`.
- Each call reduces the number by 1.
- The function adds the current number to the recursive result.
- The solution calculates the sum from 0 to n.

---

## 5. fib()

### Problem Statement

Write a recursive function called `fib` that accepts a number and returns the nth number in the Fibonacci sequence.

### What Is the Fibonacci Sequence?

The Fibonacci sequence is a series of numbers in which each number is the sum of the previous two numbers.

The sequence starts with:

```text
1, 1, 2, 3, 5, 8, 13, 21, 34, 55, ...
```

### Fibonacci Sequence Table

| Position (n) | Fibonacci value |
|---:|---:|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 5 |
| 6 | 8 |
| 7 | 13 |
| 8 | 21 |
| 9 | 34 |
| 10 | 55 |

### Mathematical Formula

```text
fib(1) = 1

fib(2) = 1

fib(n) = fib(n - 1) + fib(n - 2)
```

### Solution 1: Simple Recursion

```javascript
function fib(n) {
  // Base case
  if (n <= 2) {
    return 1;
  }

  // Recursive case
  return fib(n - 1) + fib(n - 2);
}

console.log(fib(1)); // 1
console.log(fib(2)); // 1
console.log(fib(3)); // 2
console.log(fib(4)); // 3
console.log(fib(5)); // 5
console.log(fib(6)); // 8
console.log(fib(10)); // 55
```

### Dry Run: fib(5)

```text
fib(5)
= fib(4) + fib(3)

fib(4)
= fib(3) + fib(2)

fib(3)
= fib(2) + fib(1)

fib(2) = 1
fib(1) = 1
```

**Resolving the calls:**

```text
fib(3) = 1 + 1 = 2

fib(4) = 2 + 1 = 3

fib(5) = 3 + 2 = 5
```

**Final Answer:**

```javascript
fib(5); // 5
```

### Understanding the Recursion Tree

```text
                 fib(5)
               /        \
           fib(4)       fib(3)
          /     \       /    \
      fib(3)  fib(2) fib(2) fib(1)
      /   \
  fib(2) fib(1)
```

Notice that the same calculations are repeated.

For example, `fib(3)` is calculated more than once.

This makes the simple recursive solution inefficient for larger inputs.

### Complexity Analysis: Simple Recursion

- **Time Complexity:** O(2ⁿ) as a simple upper bound.
- **Space Complexity:** O(n), due to maximum recursive call depth.

### Solution 2: Recursion with Previous Values

The source material also introduces an approach that carries previously calculated Fibonacci values and an index through recursive calls.

```javascript
function fib(num, prev1Num = 1, prev2Num = 1, index = 3) {
  if (num === 1 || num === 2) {
    return 1;
  }

  if (num === index) {
    return prev1Num + prev2Num;
  }

  return fib(
    num,
    prev1Num + prev2Num,
    prev1Num,
    index + 1
  );
}

console.log(fib(1)); // 1
console.log(fib(2)); // 1
console.log(fib(3)); // 2
console.log(fib(4)); // 3
console.log(fib(5)); // 5
console.log(fib(6)); // 8
console.log(fib(10)); // 55
```

### How Solution 2 Works

For `fib(5)`:

| Index | Previous value 1 | Previous value 2 | New value |
|---:|---:|---:|---:|
| 3 | 1 | 1 | 2 |
| 4 | 2 | 1 | 3 |
| 5 | 3 | 2 | 5 |

The function carries the previous two Fibonacci values instead of recalculating the entire sequence.

### Complexity Analysis: Solution 2

- **Time Complexity:** O(n).
- **Space Complexity:** O(n), because it still uses recursive calls.

**Important:** An iterative loop can reduce the auxiliary space to O(1), but this chapter focuses on the recursive approaches.

---

## 6. Quick Revision Table

| Problem | Base Case | Recursive Operation |
|---|---|---|
| power() | exponent = 0 | base × power(base, exponent - 1) |
| factorial() | num = 0 or 1 | num × factorial(num - 1) |
| productOfArray() | empty array | first element × remaining product |
| recursiveRange() | num = 0 | num + recursiveRange(num - 1) |
| fib() | n = 1 or 2 | fib(n - 1) + fib(n - 2) |

---

## 7. Common Mistakes to Avoid

### Mistake 1: Missing the Base Case

Without a base case, the function continues calling itself.

### Mistake 2: Not Changing the Input

Every recursive call must move toward the stopping condition.

### Mistake 3: Forgetting the Return Statement

The recursive result must be returned when the calling function needs it.

### Mistake 4: Using the Wrong Base Case

Examples:

- `power()` should return 1 when the exponent is 0.
- `factorial()` should return 1 when the input is 0 or 1.
- `productOfArray()` should return 1 for an empty array.
- `recursiveRange()` should return 0 when the input is 0.
- `fib()` should return 1 for positions 1 and 2.

### Mistake 5: Ignoring Performance

A recursive solution may be correct but inefficient.

The simple Fibonacci solution repeats calculations. Always consider whether previously calculated results can be reused.

---

## 8. Practice Exercises

Try implementing these problems without checking the solutions.

### Beginner Level

1. Write a recursive function to calculate the sum of an array.
2. Write a recursive function to count the number of elements in an array.
3. Write a recursive function to calculate the square of a number using multiplication.
4. Write a recursive function to print numbers from n to 1.

### Intermediate Level

5. Write a recursive function to find the maximum number in an array.
6. Write a recursive function to check whether an array contains a particular value.
7. Write a recursive function to calculate the sum of digits of a number.
8. Write a recursive function to count the number of digits in a number.

---

## 9. Chapter Summary

In this chapter, we solved five recursion problems:

- `power()` – Calculate the power of a number.
- `factorial()` – Calculate factorial.
- `productOfArray()` – Multiply all array elements.
- `recursiveRange()` – Calculate the sum from 0 to n.
- `fib()` – Find the nth Fibonacci number.

### Important Concepts

- Base cases.
- Recursive calls.
- Return values.
- Call stack.
- Stack unwinding.
- Time complexity.
- Space complexity.
- Repeated calculations in recursion.

### Self-Assessment Checklist

- [ ] I can calculate powers using recursion.
- [ ] I understand factorial recursion.
- [ ] I can calculate the product of array elements recursively.
- [ ] I can calculate the sum from 0 to n.
- [ ] I understand the Fibonacci sequence.
- [ ] I can explain why simple recursive Fibonacci is inefficient.
- [ ] I can identify base cases and recursive cases.
- [ ] I can analyze basic recursive time and space complexity.

