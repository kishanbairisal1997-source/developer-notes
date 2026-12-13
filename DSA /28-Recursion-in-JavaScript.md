
# Part 28 – Recursion in JavaScript

## 1. What is Recursion?

Recursion is a programming technique in which a function calls itself to solve a problem.

Instead of solving the entire problem at once, recursion breaks it into smaller subproblems until a stopping condition is reached.

### Example

```javascript
function countDown(number) {
    if (number === 0) {
        console.log("Done!");
        return;
    }

    console.log(number);

    countDown(number - 1);
}

countDown(5);
```

Output:

```text
5
4
3
2
1
Done!
```

### Explanation

1. The function starts with 5.
2. It prints 5 and calls itself with 4.
3. It prints 4 and calls itself with 3.
4. This continues until the number becomes 0.
5. The function stops when the base condition is satisfied.

**Important:** Every recursive function must have a proper stopping condition to avoid infinite recursion.

---

## 2. Two Important Parts of Recursion

Every basic recursive function has two important parts.

### A. Base Case

The Base Case is the condition that stops recursion.

Without a base case, the function may keep calling itself until the JavaScript engine throws a stack overflow error.

### B. Recursive Case

The Recursive Case is the part where the function calls itself with a smaller or simpler input.

### Example

```javascript
function printNumber(number) {
    // Base Case
    if (number === 0) {
        return;
    }

    // Recursive Case
    console.log(number);

    printNumber(number - 1);
}

printNumber(5);
```

Here:

```text
Base Case:
number === 0

Recursive Case:
printNumber(number - 1)
```

---

## 3. How Recursion Works Internally

JavaScript uses a Call Stack to manage function execution.

When a function calls another function, the new function is placed on the Call Stack.

When a function finishes, it is removed from the stack.

Recursive functions work in the same way.

### Example

```javascript
function show(number) {
    if (number === 0) {
        return;
    }

    console.log(number);

    show(number - 1);
}

show(3);
```

### Calling Phase

The recursive calls happen in this order:

```text
show(3)
   ↓
show(2)
   ↓
show(1)
   ↓
show(0)
```

### Call Stack

```text
Top
---------
show(0)
show(1)
show(2)
show(3)
---------
Bottom
```

When `show(0)` returns, the function calls unwind.

### Returning Phase

```text
show(0) returns
   ↓
show(1) returns
   ↓
show(2) returns
   ↓
show(3) returns
```

**Remember:** Recursive calls are pushed onto the Call Stack and removed when they return.

---

## 4. Understanding Recursion With a Dry Run

### Example

```javascript
function calculate(number) {
    if (number === 1) {
        return 1;
    }

    return number + calculate(number - 1);
}

console.log(calculate(4));
```

Output:

```text
10
```

### Step-by-Step Execution

```text
calculate(4)
= 4 + calculate(3)

= 4 + 3 + calculate(2)

= 4 + 3 + 2 + calculate(1)

= 4 + 3 + 2 + 1

= 10
```

### Call Stack Expansion

```text
calculate(4)
calculate(3)
calculate(2)
calculate(1)
```

### Returning Values

```text
calculate(1) = 1

calculate(2) = 2 + 1 = 3

calculate(3) = 3 + 3 = 6

calculate(4) = 4 + 6 = 10
```

This process is called Stack Unwinding.

---

## 5. Factorial Using Recursion

### What is Factorial?

The factorial of a positive integer is the product of all positive integers from 1 to that number.

It is represented using `!`.

### Formula

```text
n! = n × (n - 1) × (n - 2) × ... × 1

0! = 1
1! = 1
```

### Example

```text
5! = 5 × 4 × 3 × 2 × 1

5! = 120
```

### Implementation

```javascript
function factorial(number) {
    if (number === 0 || number === 1) {
        return 1;
    }

    return number * factorial(number - 1);
}

console.log(factorial(5));
// 120
```

### Dry Run

```text
factorial(5)
= 5 × factorial(4)

= 5 × 4 × factorial(3)

= 5 × 4 × 3 × factorial(2)

= 5 × 4 × 3 × 2 × factorial(1)

= 5 × 4 × 3 × 2 × 1

= 120
```

**Time Complexity:** O(n).

**Space Complexity:** O(n) because of recursive call stack usage.

---

## 6. Sum of Natural Numbers Using Recursion

### Problem

Find the sum of all natural numbers from 1 to n.

### Example

```text
n = 5

Sum = 1 + 2 + 3 + 4 + 5

Output = 15
```

### Implementation

```javascript
function sumOfNumbers(number) {
    if (number === 0) {
        return 0;
    }

    return number + sumOfNumbers(number - 1);
}

console.log(sumOfNumbers(5));
// 15
```

### Explanation

```text
sumOfNumbers(5)
= 5 + sumOfNumbers(4)

= 5 + 4 + sumOfNumbers(3)

= 5 + 4 + 3 + sumOfNumbers(2)

= 5 + 4 + 3 + 2 + sumOfNumbers(1)

= 5 + 4 + 3 + 2 + 1 + 0

= 15
```

**Time Complexity:** O(n).

**Space Complexity:** O(n).

---

## 7. Fibonacci Series Using Recursion

### What is Fibonacci Series?

The Fibonacci Series is a sequence in which every number is the sum of the previous two numbers.

### Formula

```text
F(n) = F(n - 1) + F(n - 2)

F(0) = 0

F(1) = 1
```

### Example

```text
0, 1, 1, 2, 3, 5, 8, 13, 21
```

### Implementation

```javascript
function fibonacci(number) {
    if (number === 0) {
        return 0;
    }

    if (number === 1) {
        return 1;
    }

    return fibonacci(number - 1) + fibonacci(number - 2);
}

console.log(fibonacci(6));
// 8
```

### Dry Run

```text
fibonacci(4)

= fibonacci(3) + fibonacci(2)

= [fibonacci(2) + fibonacci(1)]
  + [fibonacci(1) + fibonacci(0)]

= [1 + 1] + [1 + 0]

= 2 + 1

= 3
```

### Complexity

| Complexity | Value |
|---|---|
| Time | O(2^n) upper bound |
| Space | O(n) |

**Important:** The basic recursive Fibonacci solution is inefficient because it recalculates the same values multiple times.

We will optimize this later using Memoization and Dynamic Programming.

---

## 8. Reverse a String Using Recursion

### Problem

Reverse a string without using the built-in reverse method.

### Example

```text
Input: "Kishan"

Output: "nahsiK"
```

### Implementation

```javascript
function reverseString(str) {
    if (str.length <= 1) {
        return str;
    }

    return reverseString(str.slice(1)) + str[0];
}

console.log(reverseString("Kishan"));
// nahsiK
```

### Explanation

```text
reverseString("Kishan")

= reverseString("ishan") + "K"

= reverseString("shan") + "i" + "K"

= reverseString("han") + "s" + "i" + "K"

= reverseString("an") + "h" + "s" + "i" + "K"

= reverseString("n") + "a" + "h" + "s" + "i" + "K"

= "nahsiK"
```

**Time Complexity:** O(n²) for this implementation because string slicing and concatenation can take additional time.

**Space Complexity:** O(n) recursive call depth, excluding temporary string allocations.

---

## 9. Check Whether a String Is a Palindrome

### What is a Palindrome?

A Palindrome is a word, number, or string that reads the same forward and backward.

### Examples

```text
madam → Palindrome

level → Palindrome

hello → Not a Palindrome
```

### Implementation

```javascript
function isPalindrome(str) {
    if (str.length <= 1) {
        return true;
    }

    if (str[0] !== str[str.length - 1]) {
        return false;
    }

    return isPalindrome(str.slice(1, -1));
}

console.log(isPalindrome("madam"));
// true

console.log(isPalindrome("hello"));
// false
```

**Time Complexity:** O(n²) for this slicing-based implementation.

**Space Complexity:** O(n) recursive call depth, excluding temporary strings.

---

## 10. Find the Sum of Array Elements Using Recursion

### Problem

Find the sum of all elements in an array using recursion.

### Example

```javascript
const numbers = [10, 20, 30, 40];

Output: 100
```

### Implementation

```javascript
function arraySum(arr, index = 0) {
    if (index === arr.length) {
        return 0;
    }

    return arr[index] + arraySum(arr, index + 1);
}

console.log(arraySum([10, 20, 30, 40]));
// 100
```

### Explanation

```text
arraySum([10, 20, 30, 40], 0)

= 10 + arraySum(arr, 1)

= 10 + 20 + arraySum(arr, 2)

= 10 + 20 + 30 + arraySum(arr, 3)

= 10 + 20 + 30 + 40 + arraySum(arr, 4)

= 100
```

**Time Complexity:** O(n).

**Space Complexity:** O(n).

---

## 11. Find the Maximum Element in an Array Using Recursion

### Problem

Find the largest number in an array.

### Example

```javascript
const numbers = [10, 45, 20, 80, 30];

Output: 80
```

### Implementation

```javascript
function findMaximum(arr, index = 0) {
    if (index === arr.length - 1) {
        return arr[index];
    }

    const maximumOfRest = findMaximum(arr, index + 1);

    return Math.max(arr[index], maximumOfRest);
}

console.log(findMaximum([10, 45, 20, 80, 30]));
// 80
```

**Time Complexity:** O(n).

**Space Complexity:** O(n).

Note: This implementation assumes the array is non-empty.

---

## 12. Count Digits Using Recursion

### Problem

Count the number of digits in a positive integer.

### Example

```text
Input: 12345

Output: 5
```

### Implementation

```javascript
function countDigits(number) {
    number = Math.floor(Math.abs(number));

    if (number < 10) {
        return 1;
    }

    return 1 + countDigits(Math.floor(number / 10));
}

console.log(countDigits(12345));
// 5
```

**Time Complexity:** O(log n).

**Space Complexity:** O(log n).

Note: This implementation treats zero as one digit.

---

## 13. Calculate Power Using Recursion

### Problem

Calculate the value of a number raised to a power.

### Example

```text
Base = 2

Exponent = 4

Result = 2 × 2 × 2 × 2

Result = 16
```

### Basic Recursive Implementation

```javascript
function power(base, exponent) {
    if (exponent === 0) {
        return 1;
    }

    return base * power(base, exponent - 1);
}

console.log(power(2, 4));
// 16
```

**Time Complexity:** O(n), where n is the exponent.

**Space Complexity:** O(n).

This basic version assumes a non-negative integer exponent.

### Optimized Approach: Exponentiation by Squaring

```javascript
function fastPower(base, exponent) {
    if (exponent === 0) {
        return 1;
    }

    const half = fastPower(base, Math.floor(exponent / 2));

    if (exponent % 2 === 0) {
        return half * half;
    }

    return base * half * half;
}

console.log(fastPower(2, 10));
// 1024
```

**Time Complexity:** O(log n).

**Space Complexity:** O(log n).

---

## 14. Recursion vs Iteration

Both Recursion and Iteration can solve repetitive problems.

However, they work differently.

### Iteration

Iteration uses loops such as:

- for
- while
- do...while

Example:

```javascript
function factorial(number) {
    let result = 1;

    for (let i = 1; i <= number; i++) {
        result *= i;
    }

    return result;
}

console.log(factorial(5));
// 120
```

### Recursion

Recursion uses a function that calls itself.

```javascript
function factorial(number) {
    if (number <= 1) {
        return 1;
    }

    return number * factorial(number - 1);
}

console.log(factorial(5));
// 120
```

### Comparison

| Feature | Recursion | Iteration |
|---|---|---|
| Approach | Function calls itself | Uses loops |
| Termination | Base Case | Loop condition |
| Memory | Uses Call Stack | Usually less auxiliary memory |
| Readability | Often elegant for recursive problems | Often simpler for repetitive tasks |
| Performance | Function-call overhead | Usually lower overhead |
| Risk | Stack overflow | Infinite loop |

---

## 15. What is Stack Overflow in Recursion?

Stack Overflow happens when too many function calls are placed on the Call Stack.

JavaScript engines have a finite call stack limit.

### Example

```javascript
function infiniteRecursion() {
    infiniteRecursion();
}

infiniteRecursion();
```

This function has no base case.

Eventually, JavaScript throws an error similar to:

```text
RangeError: Maximum call stack size exceeded
```

### How to Avoid It

1. Always define a base case.
2. Make sure every recursive call moves toward the base case.
3. Avoid unnecessary recursive calls.
4. Use iteration for very deep or large repetitive operations.
5. Use memoization when recursive calculations repeat work.

---

## 16. What is Tail Recursion?

Tail Recursion occurs when the recursive function call is the final operation performed by the function.

### Normal Recursion

```javascript
function factorial(number) {
    if (number <= 1) {
        return 1;
    }

    return number * factorial(number - 1);
}
```

The multiplication happens after the recursive call returns.

### Tail-Recursive Style

```javascript
function factorialTail(number, accumulator = 1) {
    if (number <= 1) {
        return accumulator;
    }

    return factorialTail(number - 1, number * accumulator);
}

console.log(factorialTail(5));
// 120
```

The recursive call is the final operation.

**Important:** JavaScript does not provide reliable proper tail-call optimization across common engines. Tail-recursive JavaScript functions can still cause stack overflow.

---

## 17. What is Memoization?

Memoization is an optimization technique that stores previously calculated results so they can be reused.

It is especially useful when a recursive problem contains repeated subproblems.

### Example: Fibonacci Without Memoization

```javascript
function fibonacci(number) {
    if (number <= 1) {
        return number;
    }

    return fibonacci(number - 1) + fibonacci(number - 2);
}

console.log(fibonacci(6));
// 8
```

This solution recalculates many values.

### Fibonacci With Memoization

```javascript
function fibonacci(number, memo = {}) {
    if (number <= 1) {
        return number;
    }

    if (memo[number] !== undefined) {
        return memo[number];
    }

    memo[number] =
        fibonacci(number - 1, memo) +
        fibonacci(number - 2, memo);

    return memo[number];
}

console.log(fibonacci(6));
// 8
```

### Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Basic Recursion | O(2^n) upper bound | O(n) |
| Memoization | O(n) | O(n) |

Memoization avoids repeated calculations.

We will explore Dynamic Programming in a later chapter.

---

## 18. Important Recursion Patterns

Learn to recognize these common patterns.

### Pattern 1: Reduce the Input

```javascript
function solve(number) {
    if (number === 0) {
        return;
    }

    solve(number - 1);
}
```

Used in:

- Countdown.
- Factorial.
- Sum of natural numbers.

### Pattern 2: Process an Array

```javascript
function processArray(arr, index = 0) {
    if (index === arr.length) {
        return;
    }

    console.log(arr[index]);

    processArray(arr, index + 1);
}
```

Used in:

- Array traversal.
- Array sum.
- Finding maximum element.

### Pattern 3: Divide the Problem

```javascript
function fastPower(base, exponent) {
    if (exponent === 0) {
        return 1;
    }

    const half = fastPower(base, Math.floor(exponent / 2));

    return exponent % 2 === 0
        ? half * half
        : base * half * half;
}
```

Used in:

- Binary search.
- Merge sort.
- Quick sort.
- Exponentiation by squaring.

### Pattern 4: Multiple Recursive Calls

```javascript
function fibonacci(number) {
    if (number <= 1) {
        return number;
    }

    return fibonacci(number - 1) + fibonacci(number - 2);
}
```

Used in:

- Fibonacci.
- Tree traversal.
- Backtracking.
- Combinatorial problems.

---

## 19. Time and Space Complexity of Recursion

| Problem | Time Complexity | Space Complexity |
|---|---|---|
| Countdown | O(n) | O(n) |
| Factorial | O(n) | O(n) |
| Sum of Numbers | O(n) | O(n) |
| Fibonacci (Basic) | O(2^n) upper bound | O(n) |
| Array Sum | O(n) | O(n) |
| Find Maximum | O(n) | O(n) |
| Count Digits | O(log n) | O(log n) |
| Basic Power | O(n) | O(n) |
| Fast Power | O(log n) | O(log n) |
| Reverse String (Slicing) | O(n²) | O(n) call depth |

**Remember:** Recursive Space Complexity usually includes the maximum number of active function calls on the Call Stack.

---

## 20. Important Interview Questions

### Q1. What is Recursion?

Recursion is a technique where a function calls itself to solve smaller versions of a problem.

### Q2. What is a Base Case?

A Base Case is the stopping condition that prevents infinite recursive calls.

### Q3. What is a Recursive Case?

A Recursive Case is the part of a function that calls itself with a smaller or simpler input.

### Q4. What is Stack Unwinding?

Stack Unwinding is the process of returning from recursive function calls after reaching the base case.

### Q5. What happens if a recursive function has no Base Case?

It may continue calling itself until a stack overflow error occurs.

### Q6. What is the Call Stack?

The Call Stack is a memory structure that manages active function calls and their execution contexts.

### Q7. What is Tail Recursion?

Tail Recursion occurs when the recursive function call is the final operation in the function.

### Q8. What is Memoization?

Memoization stores previously calculated results to avoid repeating expensive calculations.

### Q9. What is the difference between Recursion and Iteration?

Recursion uses function calls, while iteration uses loops.

### Q10. Why can recursion consume more memory?

Each active recursive call requires a stack frame in the Call Stack.

### Q11. What is the time complexity of recursive factorial?

O(n).

### Q12. Why is basic recursive Fibonacci inefficient?

Because it recalculates the same Fibonacci values multiple times.

---

## 21. Practice Problems

Try solving these problems yourself before checking any solutions.

### Beginner Level

1. Print numbers from 1 to N using recursion.
2. Print numbers from N to 1 using recursion.
3. Find the factorial of a number.
4. Find the sum of natural numbers.
5. Find the sum of array elements.
6. Count the digits of a number.
7. Reverse a string using recursion.
8. Check whether a string is a palindrome.

### Intermediate Level

9. Find the maximum element in an array.
10. Find the minimum element in an array.
11. Calculate power using recursion.
12. Generate the Fibonacci sequence.
13. Check whether an array is sorted.
14. Find the first occurrence of an element in an array.
15. Find the last occurrence of an element in an array.
16. Implement Binary Search recursively.

### Advanced Level

17. Generate all subsets of an array.
18. Generate all permutations of a string.
19. Solve the Tower of Hanoi problem.
20. Solve the N-Queens problem.
21. Generate valid parentheses.
22. Solve a maze using backtracking.

---

## 22. Key Takeaways

- Recursion is when a function calls itself.
- Every recursive function needs a Base Case.
- The Recursive Case moves toward the Base Case.
- JavaScript manages recursive calls using the Call Stack.
- Stack Unwinding happens when recursive calls return.
- Recursion is useful for trees, graphs, sorting, and backtracking.
- Memoization avoids repeated calculations.
- Recursive solutions can use more stack memory than iterative solutions.
- Basic Fibonacci recursion is inefficient.
- Always analyze both time and space complexity.

---

## 23. Quick Revision

### Factorial

```javascript
function factorial(n) {
    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

console.log(factorial(5));
// 120
```

### Sum of Natural Numbers

```javascript
function sum(n) {
    if (n === 0) {
        return 0;
    }

    return n + sum(n - 1);
}

console.log(sum(5));
// 15
```

### Fibonacci

```javascript
function fibonacci(n) {
    if (n <= 1) {
        return n;
    }

    return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(6));
// 8
```

### Reverse String

```javascript
function reverseString(str) {
    if (str.length <= 1) {
        return str;
    }

    return reverseString(str.slice(1)) + str[0];
}

console.log(reverseString("Kishan"));
// nahsiK
```

### Important Terminology

| Term | Meaning |
|---|---|
| Recursion | Function calling itself |
| Base Case | Stopping condition |
| Recursive Case | Function calls itself |
| Call Stack | Manages function calls |
| Stack Unwinding | Returning from recursive calls |
| Stack Overflow | Call Stack limit exceeded |
| Tail Recursion | Recursive call is the final operation |
| Memoization | Stores previous results |
| Iteration | Repeating operations using loops |

---
