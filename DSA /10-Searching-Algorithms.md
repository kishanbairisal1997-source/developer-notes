# Chapter 10: Searching Algorithms

## 1. Introduction to Searching Algorithms

### What Is Searching?

Searching is the process of finding a particular value or element inside a collection of data.

For example:

- Finding a username in a list.
- Finding a number in an array.
- Checking whether a particular state exists in a list.
- Finding a specific product in a collection.

### Simple JavaScript Example

```javascript
const numbers = [10, 20, 30, 40, 50];

console.log(numbers.indexOf(30)); // 2
console.log(numbers.indexOf(100)); // -1
```

If the value exists, `indexOf()` returns its index.

If the value does not exist, it returns `-1`.

### Types of Searching Covered

In this chapter, we will study:

1. Linear Search
2. Binary Search
3. Naive String Searching
4. Knuth-Morris-Pratt (KMP) String Searching

---

# 2. Linear Search

## What Is Linear Search?

Linear Search is one of the simplest searching algorithms.

It checks each element one by one until:

- The target value is found.
- The end of the array is reached.

It works with both sorted and unsorted arrays.

### How Linear Search Works

1. Start from the first element.
2. Compare the current element with the target.
3. If both values match, return the index.
4. Otherwise, move to the next element.
5. If the target is not found, return `-1`.

### Example

Find `30` in the following array:

```javascript
const numbers = [10, 20, 30, 40, 50];
```

Execution:

```text
Step 1: Check 10
10 !== 30

Step 2: Check 20
20 !== 30

Step 3: Check 30
30 === 30

Target found at index 2.
```

## Linear Search Implementation

### Problem Statement

Write a function called `linearSearch()` that accepts:

- An array.
- A target value.

Return the index of the target value.

If the value does not exist, return `-1`.

Do not use `indexOf()` to implement this function.

### Solution

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }

  return -1;
}

console.log(linearSearch([10, 15, 20, 25, 30], 15));
// 1

console.log(linearSearch([9, 8, 7, 6, 5, 4, 3], 4));
// 5

console.log(linearSearch([100], 100));
// 0

console.log(linearSearch([1, 2, 3, 4, 5], 6));
// -1
```

## Understanding the Code

```javascript
for (let i = 0; i < arr.length; i++)
```

This loop visits every array element.

```javascript
if (arr[i] === target)
```

This condition checks whether the current element matches the target.

```javascript
return i;
```

If the value is found, return its index immediately.

```javascript
return -1;
```

If the loop finishes without finding the target, return `-1`.

## Linear Search – Big O Analysis

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | Target is the first element |
| Average Case | O(n) | Target is somewhere in the array |
| Worst Case | O(n) | Target is last or does not exist |

### Space Complexity

**O(1)** – The algorithm uses only a fixed number of extra variables.

### When Should We Use Linear Search?

- When the array is unsorted.
- When the dataset is small.
- When a simple search implementation is sufficient.

### Key Takeaway

Linear Search checks elements one by one. It works on unsorted arrays but may take O(n) time.

---

# 3. Binary Search

## What Is Binary Search?

Binary Search is an efficient searching algorithm that repeatedly divides the search range into two halves.

Instead of checking every element, it eliminates half of the remaining elements after each comparison.

### Important Requirement

**The array must be sorted.**

Binary Search does not work correctly on an arbitrary unsorted array.

### How Binary Search Works

1. Start with a sorted array.
2. Find the middle element.
3. Compare the middle element with the target.
4. If both match, return the index.
5. If the target is smaller, search the left half.
6. If the target is larger, search the right half.
7. Repeat until the target is found or the search range becomes empty.

## Example

Find `15` in this sorted array:

```javascript
const numbers = [1, 3, 7, 9, 12, 15, 18, 21, 24, 30];
```

### Step-by-Step Execution

**Step 1:**

```text
Array: [1, 3, 7, 9, 12, 15, 18, 21, 24, 30]

Left = 0
Right = 9

Middle = Math.floor((0 + 9) / 2)
Middle = 4

Array[4] = 12
```

Target is `15`.

Since 15 is greater than 12, eliminate the left half.

**Step 2:**

```text
Left = 5
Right = 9

Middle = Math.floor((5 + 9) / 2)
Middle = 7

Array[7] = 21
```

Target is smaller than 21, so eliminate the right half.

**Step 3:**

```text
Left = 5
Right = 6

Middle = Math.floor((5 + 6) / 2)
Middle = 5

Array[5] = 15
```

Target found!

```text
Result: Index 5
```

## Binary Search Implementation

### Problem Statement

Write a function called `binarySearch()` that accepts:

- A sorted array of numbers.
- A target value.

Return the index of the target if found.

Otherwise, return `-1`.

### Solution

```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    let middle = Math.floor((left + right) / 2);

    if (arr[middle] === target) {
      return middle;
    }

    if (arr[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

console.log(binarySearch([1, 3, 7, 9, 12, 15, 18, 21], 15));
// 5

console.log(binarySearch([1, 3, 7, 9, 12, 15, 18, 21], 7));
// 2

console.log(binarySearch([1, 3, 7, 9, 12, 15, 18, 21], 100));
// -1
```

## Understanding the Code

### 1. Initialize Two Pointers

```javascript
let left = 0;
let right = arr.length - 1;
```

- `left` represents the starting index.
- `right` represents the ending index.

### 2. Continue While the Search Range Exists

```javascript
while (left <= right)
```

The loop continues as long as the left pointer does not cross the right pointer.

### 3. Calculate the Middle Index

```javascript
let middle = Math.floor((left + right) / 2);
```

Find the middle position of the current search range.

### 4. Compare the Middle Value

```javascript
if (arr[middle] === target) {
  return middle;
}
```

If the middle value matches the target, return its index.

### 5. Search the Right Half

```javascript
if (arr[middle] < target) {
  left = middle + 1;
}
```

If the middle value is smaller than the target, search the right half.

### 6. Search the Left Half

```javascript
else {
  right = middle - 1;
}
```

If the middle value is greater than the target, search the left half.

### 7. Target Not Found

```javascript
return -1;
```

If the search range becomes empty, the target does not exist in the array.

---

# 4. Binary Search – Big O Analysis

Binary Search eliminates half of the remaining search range in each iteration.

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |

### Space Complexity

**O(1)** – This iterative implementation uses a fixed amount of extra memory.

## Understanding O(log n)

Suppose we have 8 elements.

```text
8 → 4 → 2 → 1
```

The search range is divided by two in each step.

It takes approximately 3 divisions to reduce 8 elements to 1.

Therefore:

```text
log₂(8) = 3
```

For an array containing 1,000,000 elements, Binary Search needs approximately 20 divisions in the worst case.

This is why Binary Search is much faster than Linear Search for large sorted datasets.

---

# 5. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Approach | Checks one by one | Divides search range |
| Sorted Array Required | No | Yes |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Space (iterative) | O(1) | O(1) |
| Suitable For | Unsorted data | Sorted data |

### Example Comparison

For an array of 1,000,000 elements:

| Algorithm | Approximate Worst-Case Comparisons |
|---|---:|
| Linear Search | 1,000,000 |
| Binary Search | 20 |

### Which One Should You Choose?

Use Linear Search when:

- The data is unsorted.
- The collection is small.
- You want a simple implementation.

Use Binary Search when:

- The data is sorted.
- The collection is large.
- You need efficient searching.

---

# 6. Common Mistakes

### Linear Search

1. Forgetting to return `-1` when the target is not found.
2. Using `i <= arr.length` instead of `i < arr.length`.
3. Returning the element instead of its index.
4. Using `==` instead of strict equality when type matching matters.

### Binary Search

1. Using Binary Search on an unsorted array.
2. Forgetting `Math.floor()` when calculating the middle index.
3. Updating `left` or `right` incorrectly.
4. Using `while (left < right)` instead of `while (left <= right)` for this implementation.
5. Forgetting to return `-1` when the target does not exist.
6. Forgetting to eliminate the middle element by using `middle + 1` or `middle - 1`.

---

# 7. Interview Questions and Answers

### Q1. What is Linear Search?

Linear Search checks each element one by one until the target is found or the array ends.

### Q2. What is Binary Search?

Binary Search repeatedly divides a sorted search range into two halves to find a target efficiently.

### Q3. Why does Binary Search require sorted data?

Because it decides which half to eliminate based on the ordering of the elements.

### Q4. What is the worst-case time complexity of Linear Search?

O(n).

### Q5. What is the worst-case time complexity of Binary Search?

O(log n).

### Q6. What is the difference between O(n) and O(log n)?

O(n) grows proportionally with the input size, while O(log n) grows much more slowly because the search space is repeatedly divided.

### Q7. Can Binary Search work on an unsorted array?

No. The array must be sorted according to the ordering used by the algorithm.

### Q8. What is Divide and Conquer?

It is a problem-solving technique that divides a problem into smaller parts and solves those parts. Binary Search uses this approach by repeatedly eliminating half of the search range.

---

# 8. Practice Exercises

Try solving these problems without looking at the solutions.

## Exercise 1 – Linear Search

Write a function that searches for a number in an array.

```javascript
linearSearch([5, 10, 15, 20, 25], 20);
// Expected: 3
```

## Exercise 2 – Linear Search

Return `-1` when the target does not exist.

```javascript
linearSearch([2, 4, 6, 8, 10], 15);
// Expected: -1
```

## Exercise 3 – Binary Search

Find the target in a sorted array.

```javascript
binarySearch([2, 4, 6, 8, 10, 12, 14], 10);
// Expected: 4
```

## Exercise 4 – Binary Search

Search for a value that does not exist.

```javascript
binarySearch([10, 20, 30, 40, 50], 100);
// Expected: -1
```

## Exercise 5 – Conceptual Question

Explain why Binary Search is faster than Linear Search for large sorted arrays.

---

# 9. Chapter 10 – Final Recap

In this chapter, we learned:

- What searching algorithms are.
- How Linear Search works.
- How to implement Linear Search in JavaScript.
- How Binary Search works.
- How to implement Binary Search using two pointers.
- How to calculate searching algorithm complexity.
- The difference between O(n) and O(log n).

## Learning Checklist

- [ ] Understand Linear Search.
- [ ] Implement Linear Search without using `indexOf()`.
- [ ] Understand Binary Search.
- [ ] Implement Binary Search using `left`, `right`, and `middle`.
- [ ] Understand why Binary Search requires sorted data.
- [ ] Explain O(n) and O(log n).
- [ ] Solve all five practice exercises.

**Key Takeaway:** Choose the searching algorithm based on your data. Linear Search works with unsorted data, while Binary Search provides much faster searching when the data is sorted.

---
