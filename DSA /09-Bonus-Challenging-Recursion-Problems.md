# Chapter 09: Bonus Challenging Recursion Problems

## 1. Introduction

In this chapter, we will solve four challenging problems using recursion.

These problems help us understand how recursion works with:

- Strings
- Arrays
- Callback functions
- Nested arrays

### Prerequisites

Before starting, understand:

- Functions and return statements
- Arrays and strings
- Array methods such as `slice()` and `concat()`
- Callback functions
- Recursion and base cases

---

# 2. Problem 01 – reverse()

## Problem Statement

Write a recursive function called `reverse()` that accepts a string and returns a new string in reverse order.

### Examples

```javascript
reverse("awesome"); // "emosewa"
reverse("rithmschool"); // "loohcsmhtir"
reverse("hello"); // "olleh"
```

## Solution

```javascript
function reverse(str) {
  // Base Case
  if (str.length <= 1) {
    return str;
  }

  // Recursive Call
  return reverse(str.slice(1)) + str[0];
}

console.log(reverse("awesome")); // "emosewa"
```

## Understanding the Solution

Consider this input:

```javascript
reverse("cat");
```

The function works as follows:

1. Take the first character: `"c"`.
2. Pass the remaining string `"at"` to the recursive function.
3. Continue until only one character remains.
4. Add the removed characters back in reverse order.

### Dry Run

```text
reverse("cat")
    reverse("at") + "c"
        reverse("t") + "a" + "c"
            "t" + "a" + "c"

Result: "tac"
```

### Complexity Analysis

- Time Complexity: O(n²) with repeated string slicing and concatenation in typical JavaScript implementations.
- Space Complexity: O(n) recursion depth, excluding temporary string allocations.

---

# 3. Problem 02 – isPalindrome()

## Problem Statement

Write a recursive function called `isPalindrome()` that returns `true` if the given string reads the same forward and backward.

Otherwise, return `false`.

### Examples

```javascript
isPalindrome("awesome"); // false
isPalindrome("foobar"); // false
isPalindrome("tacocat"); // true
isPalindrome("amanaplanacanalpanama"); // true
isPalindrome("amanaplanacanalpandemonium"); // false
```

## What Is a Palindrome?

A palindrome is a word or string that reads the same from left to right and right to left.

Examples:

- madam
- level
- racecar
- tacocat

## Solution

```javascript
function isPalindrome(str) {
  // Base Case
  if (str.length <= 1) {
    return true;
  }

  // Compare first and last characters
  if (str[0] !== str[str.length - 1]) {
    return false;
  }

  // Recursive Call: remove first and last characters
  return isPalindrome(str.slice(1, -1));
}

console.log(isPalindrome("tacocat")); // true
console.log(isPalindrome("awesome")); // false
console.log(isPalindrome("level")); // true
```

## Understanding the Solution

Consider:

```javascript
isPalindrome("level");
```

The function compares the first and last characters.

```text
level
 l === l → true

  eve
   e === e → true

    v
    Only one character remains → true
```

Final Result:

```javascript
true
```

### Complexity Analysis

- Time Complexity: O(n²) with repeated string slicing in typical implementations.
- Space Complexity: O(n) recursion depth, excluding temporary string allocations.

### Important Note

This solution is case-sensitive and does not ignore spaces or punctuation.

For example:

```javascript
isPalindrome("Madam"); // false
```

Because uppercase `"M"` and lowercase `"m"` are different characters.

---

# 4. Problem 03 – someRecursive()

## Problem Statement

Write a recursive function called `someRecursive()` that accepts:

1. An array.
2. A callback function.

Return `true` if at least one value in the array returns `true` when passed to the callback.

Otherwise, return `false`.

### Examples

```javascript
const isOdd = (val) => val % 2 !== 0;

someRecursive([1, 2, 3, 4], isOdd); // true
someRecursive([4, 6, 8, 9], isOdd); // true
someRecursive([4, 6, 8], isOdd); // false

someRecursive([4, 6, 8], (val) => val > 10); // false
```

## Understanding Callback Functions

A callback is a function passed as an argument to another function.

Example:

```javascript
const isOdd = (num) => num % 2 !== 0;

console.log(isOdd(3)); // true
console.log(isOdd(4)); // false
```

## Solution

```javascript
function someRecursive(array, callback) {
  // Base Case
  if (array.length === 0) {
    return false;
  }

  // Check the first element
  if (callback(array[0])) {
    return true;
  }

  // Recursive Call
  return someRecursive(array.slice(1), callback);
}

const isOdd = (val) => val % 2 !== 0;

console.log(someRecursive([1, 2, 3, 4], isOdd)); // true
console.log(someRecursive([4, 6, 8], isOdd)); // false
```

## Understanding the Solution

Input:

```javascript
someRecursive([2, 4, 5, 8], isOdd);
```

Execution:

```text
Check 2 → Even → false
Check 4 → Even → false
Check 5 → Odd  → true

Return true
```

The function stops as soon as the callback returns `true`.

### Complexity Analysis

- Time Complexity: O(n²) with repeated slicing in typical implementations.
- Space Complexity: O(n) recursion depth, excluding temporary array allocations.

### Key Learning

This problem is similar to JavaScript's built-in `some()` method.

```javascript
const numbers = [2, 4, 5, 8];

const result = numbers.some((num) => num % 2 !== 0);

console.log(result); // true
```

---

# 5. Problem 04 – flatten()

## Problem Statement

Write a recursive function called `flatten()` that accepts an array of arrays and returns a new array containing all values in a single level.

### Examples

```javascript
flatten([1, 2, 3, [4, 5]]);
// [1, 2, 3, 4, 5]

flatten([1, [2, [3, 4], [[5]]]]);
// [1, 2, 3, 4, 5]

flatten([[1], [2], [3]]);
// [1, 2, 3]

flatten([[[[1], [[2]]], [[[[3]]]]]]);
// [1, 2, 3]
```

## What Is Array Flattening?

Flattening means converting a nested array into a single-level array.

Example:

```javascript
const numbers = [1, [2, [3, 4]]];
```

After flattening:

```javascript
[1, 2, 3, 4]
```

## Solution

```javascript
function flatten(oldArr) {
  let newArr = [];

  for (let i = 0; i < oldArr.length; i++) {
    if (Array.isArray(oldArr[i])) {
      // Recursively flatten nested arrays
      newArr = newArr.concat(flatten(oldArr[i]));
    } else {
      // Add normal values
      newArr.push(oldArr[i]);
    }
  }

  return newArr;
}

console.log(flatten([1, 2, 3, [4, 5]]));
// [1, 2, 3, 4, 5]

console.log(flatten([1, [2, [3, 4], [[5]]]]));
// [1, 2, 3, 4, 5]
```

## Understanding the Solution

Two important methods are used:

### 1. Array.isArray()

Checks whether a value is an array.

```javascript
console.log(Array.isArray([1, 2])); // true
console.log(Array.isArray(10)); // false
```

### 2. concat()

Combines arrays and returns a new array.

```javascript
const arr1 = [1, 2];
const arr2 = [3, 4];

console.log(arr1.concat(arr2));
// [1, 2, 3, 4]
```

## Step-by-Step Dry Run

Input:

```javascript
flatten([1, [2, [3, 4]]]);
```

Execution:

```text
Original Array:
[1, [2, [3, 4]]]

Step 1:
1 is not an array.
Add 1.

Result: [1]

Step 2:
[2, [3, 4]] is an array.
Call flatten() again.

Step 3:
2 is not an array.
Add 2.

Result: [2]

Step 4:
[3, 4] is an array.
Call flatten() again.

Step 5:
3 is not an array.
Add 3.

Step 6:
4 is not an array.
Add 4.

Result: [3, 4]

Final Result:
[1, 2, 3, 4]
```

### Complexity Analysis

Let n be the total number of values and nested arrays.

- Time Complexity: O(n²) can occur because repeated `concat()` operations copy intermediate arrays.
- Space Complexity: O(n) for the resulting array, plus recursion depth depending on nesting.

---

# 6. Important Concepts Learned

| Concept | Meaning |
|---|---|
| Base Case | Stops recursive execution |
| Recursive Call | Calls the same function again |
| slice() | Creates a portion of an array or string |
| concat() | Combines arrays or strings |
| Callback | A function passed to another function |
| Array.isArray() | Checks whether a value is an array |
| Recursion | Solves smaller versions of the same problem |

---

# 7. Common Mistakes in Recursion

1. Forgetting the base case.
2. Not reducing the input in each recursive call.
3. Forgetting to return the recursive function's result.
4. Using the wrong condition to stop recursion.
5. Not understanding how values return when the call stack unwinds.
6. Modifying the original array when a new result is expected.

---

# 8. Interview Questions and Answers

### Q1. What is recursion?

Recursion is a programming technique where a function calls itself to solve smaller versions of a problem.

### Q2. What is a base case?

A base case is the stopping condition that prevents infinite recursive calls.

### Q3. What does `slice(1)` do?

It returns a new array or string starting from index 1, excluding the first element or character.

### Q4. What is the purpose of `Array.isArray()`?

It checks whether a given value is an array.

### Q5. What is a callback function?

A callback is a function passed as an argument to another function.

### Q6. What is the difference between `some()` and `every()`?

- `some()` returns true if at least one element passes the test.
- `every()` returns true only if all elements pass the test.

### Q7. Why is recursion useful for nested arrays?

Because nested arrays can contain more arrays at different levels. Recursion allows us to process each nested level using the same logic.

---

# 9. Practice Exercises

Try solving these without looking at the solutions.

### Exercise 1 – reverse()

Reverse a string recursively.

```javascript
reverse("javascript");
// "tpircsavaj"
```

### Exercise 2 – isPalindrome()

Check whether these strings are palindromes.

```javascript
isPalindrome("madam"); // true
isPalindrome("hello"); // false
isPalindrome("racecar"); // true
```

### Exercise 3 – someRecursive()

Check whether at least one number is even.

```javascript
const isEven = (num) => num % 2 === 0;

someRecursive([1, 3, 5, 8], isEven);
// true
```

### Exercise 4 – flatten()

Flatten this nested array.

```javascript
flatten([1, [2, [3, [4, [5]]]]]);
// [1, 2, 3, 4, 5]
```

---

# 10. Chapter 09 – Final Recap

In this chapter, we learned four important recursion problems:

- `reverse()` – Reversing strings.
- `isPalindrome()` – Checking palindrome strings.
- `someRecursive()` – Using recursion with callback functions.
- `flatten()` – Flattening nested arrays.

## Learning Checklist

- [ ] Understand how `reverse()` works.
- [ ] Understand palindrome checking.
- [ ] Understand recursion with callbacks.
- [ ] Understand nested array traversal.
- [ ] Practice writing all four functions without looking at notes.
- [ ] Explain the base case and recursive call for each problem.

**Key Takeaway:** Recursion becomes powerful when a problem contains smaller versions of the same problem. Learn to identify the base case, reduce the input, and return the result correctly.

---
