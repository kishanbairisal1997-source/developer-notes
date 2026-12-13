# Chapter 06: Optional Challenges

## 1. Introduction

This chapter contains additional coding challenges based on the problem-solving patterns covered in the previous chapter.

These challenges are optional. They are designed to help you strengthen your understanding of:

- Frequency Counter Pattern
- Multiple Pointers Pattern
- Time Complexity
- Space Complexity
- JavaScript problem-solving skills

**Important:** Do not let these challenges prevent you from moving forward. Try solving them independently, understand the solutions, and continue to the next chapter.

---

# Challenge 01: Frequency Counter – sameFrequency()

## 2. Problem Statement

Write a function called `sameFrequency()`.

Given two positive integers, determine whether both numbers contain the same frequency of digits.

The order of digits does not matter, but the number of occurrences of each digit must match.

### Requirements

- Accept two positive integers.
- Return `true` if both numbers contain the same digits with the same frequencies.
- Return `false` otherwise.
- Time Complexity must be O(N).

### Sample Input and Output

```javascript
sameFrequency(182, 281);
// true

sameFrequency(34, 14);
// false

sameFrequency(3589578, 5879385);
// true

sameFrequency(22, 222);
// false
```

## 3. Understanding the Problem

Consider:

```javascript
sameFrequency(182, 281);
```

Both numbers contain:

| Digit | First Number | Second Number |
|---|---:|---:|
| 1 | 1 | 1 |
| 8 | 1 | 1 |
| 2 | 1 | 1 |

Every digit has the same frequency.

Therefore, the result is `true`.

Now consider:

```javascript
sameFrequency(34, 14);
```

The first number contains `3`, while the second contains `1`.

Therefore, the result is `false`.

## 4. Approach Using Frequency Counter

We can use an object to count the occurrences of each digit.

### Steps

1. Convert both numbers into strings.
2. Check whether both strings have equal lengths.
3. Create an empty frequency counter object.
4. Count the occurrences of each digit in the first string.
5. Loop through the second string.
6. Check whether each digit exists in the frequency counter.
7. Decrease the count when a matching digit is found.
8. Return `true` if all digits match.

## 5. Solution Using JavaScript

```javascript
function sameFrequency(num1, num2) {
  const str1 = num1.toString();
  const str2 = num2.toString();

  // Check whether both numbers have equal digit counts
  if (str1.length !== str2.length) {
    return false;
  }

  const frequencyCounter = {};

  // Count digits from the first number
  for (const digit of str1) {
    frequencyCounter[digit] =
      (frequencyCounter[digit] || 0) + 1;
  }

  // Compare digits from the second number
  for (const digit of str2) {
    if (!frequencyCounter[digit]) {
      return false;
    }

    frequencyCounter[digit]--;
  }

  return true;
}

console.log(sameFrequency(182, 281));
// true

console.log(sameFrequency(34, 14));
// false

console.log(sameFrequency(3589578, 5879385));
// true

console.log(sameFrequency(22, 222));
// false
```

## 6. Step-by-Step Execution

Input:

```javascript
sameFrequency(182, 281);
```

First, convert the numbers into strings:

```javascript
str1 = "182";
str2 = "281";
```

Create the frequency counter:

```javascript
frequencyCounter = {
  1: 1,
  8: 1,
  2: 1
};
```

Now process the second number:

| Digit | Previous Count | New Count |
|---|---:|---:|
| 2 | 1 | 0 |
| 8 | 1 | 0 |
| 1 | 1 | 0 |

All digits match.

Output:

```javascript
true
```

## 7. Complexity Analysis

**Time Complexity: O(N)**

- Converting numbers to strings takes linear time.
- The first loop processes all digits in the first number.
- The second loop processes all digits in the second number.
- Both loops take O(N) time.

**Space Complexity: O(N)**

The frequency counter stores the distinct digits. The string conversions also require additional space.

Since there are only ten possible decimal digits, the frequency counter itself contains at most ten keys.

---

# Challenge 02: Frequency Counter / Multiple Pointers – areThereDuplicates()

## 8. Problem Statement

Implement a function called `areThereDuplicates()`.

It accepts a variable number of arguments and checks whether there are any duplicate values among the arguments.

You can solve this problem using either:

- Frequency Counter Pattern
- Multiple Pointers Pattern

### Examples

```javascript
areThereDuplicates(1, 2, 3);
// false

areThereDuplicates(1, 2, 2);
// true

areThereDuplicates("a", "b", "c", "a");
// true
```

### Requirements

**Primary Solution:**

- Time Complexity: O(N)
- Space Complexity: O(N)

**Bonus Solution:**

- Time Complexity: O(N log N)
- Space Complexity: O(1) auxiliary space

## 9. Understanding Rest Parameters

Before solving this problem, understand the JavaScript rest parameter (`...`).

The rest parameter allows a function to accept any number of arguments and collect them into an array.

### Example

```javascript
function displayValues(...values) {
  console.log(values);
}

displayValues(10, 20, 30);
```

**Output:**

```javascript
[10, 20, 30]
```

Here, `...values` collects all arguments into an array.

This is useful for implementing `areThereDuplicates()` because the function can receive any number of arguments.

---

## 10. Solution 1: Using Frequency Counter

### Approach

1. Accept multiple arguments using the rest parameter.
2. Create an empty object.
3. Loop through the arguments.
4. Check whether the current value already exists in the object.
5. If it exists, return `true`.
6. Otherwise, add it to the object.
7. If the loop finishes without finding duplicates, return `false`.

### Code Implementation

```javascript
function areThereDuplicates(...args) {
  const frequencyCounter = {};

  for (const value of args) {
    if (frequencyCounter[value]) {
      return true;
    }

    frequencyCounter[value] = 1;
  }

  return false;
}

console.log(areThereDuplicates(1, 2, 3));
// false

console.log(areThereDuplicates(1, 2, 2));
// true

console.log(areThereDuplicates("a", "b", "c", "a"));
// true
```

### Step-by-Step Execution

Input:

```javascript
areThereDuplicates(1, 2, 2);
```

Initially:

```javascript
frequencyCounter = {};
```

First iteration:

```javascript
value = 1;

frequencyCounter = {
  1: 1
};
```

Second iteration:

```javascript
value = 2;

frequencyCounter = {
  1: 1,
  2: 1
};
```

Third iteration:

```javascript
value = 2;
```

The value already exists in the object.

Therefore:

```javascript
return true;
```

### Complexity Analysis

**Time Complexity: O(N)**

The function loops through the arguments once. Object property lookups are O(1) on average.

**Space Complexity: O(N)**

The frequency counter may store every distinct argument.

---

## 11. Solution 2: Using Multiple Pointers Pattern

We can also solve this problem by sorting the arguments and comparing adjacent values.

### Approach

1. Accept multiple arguments using the rest parameter.
2. Sort the arguments.
3. Create a pointer starting at index 0.
4. Compare the current value with the next value.
5. If both values are equal, return `true`.
6. Otherwise, move the pointer forward.
7. Return `false` if no duplicates are found.

### Code Implementation

```javascript
function areThereDuplicates(...args) {
  args.sort();

  let left = 0;

  while (left < args.length - 1) {
    if (args[left] === args[left + 1]) {
      return true;
    }

    left++;
  }

  return false;
}

console.log(areThereDuplicates(1, 2, 3));
// false

console.log(areThereDuplicates(1, 2, 2));
// true

console.log(areThereDuplicates("a", "b", "c", "a"));
// true
```

### Example Walkthrough

Input:

```javascript
areThereDuplicates(1, 3, 2, 2);
```

After sorting:

```javascript
[1, 2, 2, 3]
```

Compare adjacent values:

| Current Value | Next Value | Duplicate? |
|---:|---:|---|
| 1 | 2 | No |
| 2 | 2 | Yes |

Output:

```javascript
true
```

### Complexity Analysis

**Time Complexity: O(N log N)**

Sorting generally takes O(N log N) time. The comparison loop takes O(N).

**Space Complexity:**

The bonus approach is intended to use O(1) auxiliary space when sorting in place. However, JavaScript's built-in `sort()` does not guarantee a particular auxiliary-space complexity across engines.

Also, the rest parameter creates a new argument array.

---

## 12. Comparing Both Approaches

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Frequency Counter | O(N) average | O(N) |
| Sorting + Multiple Pointers | O(N log N) | Depends on sorting implementation |

### Which Approach Should You Choose?

Use Frequency Counter when you need a linear-time solution and additional storage is acceptable.

Use Sorting + Multiple Pointers when sorting is suitable and you want to compare adjacent values after sorting.

---

# Part 3: Practice and Revision

## 13. Additional Practice

Try solving these variations without looking at the previous solutions.

### Question 1: sameFrequency()

Check whether two numbers contain the same digits with matching frequencies.

```javascript
sameFrequency(12345, 54321);
// true

sameFrequency(1122, 2211);
// true

sameFrequency(123, 112);
// false
```

### Question 2: areThereDuplicates()

Check whether any duplicate values exist.

```javascript
areThereDuplicates(5, 10, 15, 20);
// false

areThereDuplicates(5, 10, 5);
// true

areThereDuplicates("React", "JavaScript", "React");
// true
```

### Question 3: Multiple Data Types

Check duplicates across different JavaScript data types.

```javascript
areThereDuplicates(1, "1");
// false

areThereDuplicates(true, false, true);
// true
```

**Important:** The simple object-based solution above converts property keys to strings, so it treats `1` and `"1"` as the same key. For mixed data types, use `Set` or `Map` to preserve value types.

### Improved Solution Using Set

```javascript
function areThereDuplicates(...args) {
  return new Set(args).size !== args.length;
}

console.log(areThereDuplicates(1, "1"));
// false

console.log(areThereDuplicates(true, false, true));
// true
```

This solution uses JavaScript's `Set` to store unique values.

**Average Time Complexity:** O(N)

**Space Complexity:** O(N)

---

## 14. Chapter Summary

In this chapter, we practiced two optional coding challenges.

### Challenge 01: sameFrequency()

- Compares the digit frequencies of two positive integers.
- Converts numbers into strings.
- Uses a frequency counter object.
- Achieves O(N) time complexity.

### Challenge 02: areThereDuplicates()

- Checks whether duplicate arguments exist.
- Accepts multiple arguments using rest parameters.
- Can be solved using Frequency Counter.
- Can also be solved using sorting and Multiple Pointers.

### Important Concepts Learned

| Concept | Purpose |
|---|---|
| `toString()` | Converts a number into a string |
| Rest Parameters | Accept multiple function arguments |
| Frequency Counter | Counts occurrences of values |
| `sort()` | Sorts array elements |
| Multiple Pointers | Compares values using indexes |
| `Set` | Stores unique values |
| Big O | Measures algorithm efficiency |

## 15. Final Learning Checklist

- [ ] Understand the `sameFrequency()` problem.
- [ ] Convert numbers into strings.
- [ ] Build a frequency counter.
- [ ] Compare digit frequencies.
- [ ] Understand JavaScript rest parameters.
- [ ] Solve `areThereDuplicates()` using Frequency Counter.
- [ ] Solve `areThereDuplicates()` using Multiple Pointers.
- [ ] Understand the difference between O(N) and O(N log N).
- [ ] Practice the additional questions.

---
