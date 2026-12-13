
# Part 29 – Searching Algorithms in JavaScript

## 1. What is Searching?

Searching is the process of finding a specific element from a collection of data.

The element we are searching for is called the **Target** or **Search Key**.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

const target = 30;
```

We want to find the position of `30` in the array.

Expected output:

```text
Element found at index 2
```

### Types of Searching Algorithms

1. Linear Search.
2. Binary Search.
3. Jump Search.
4. Interpolation Search.
5. Exponential Search.

In this chapter, we will focus mainly on Linear Search and Binary Search because they are frequently used in coding interviews.

---

## 2. Linear Search

Linear Search is the simplest searching algorithm.

It checks each element one by one until the target element is found or the array ends.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

const target = 30;
```

### Step-by-Step Execution

```text
Array = [10, 20, 30, 40, 50]

Target = 30

Step 1: Check 10 → Not Found

Step 2: Check 20 → Not Found

Step 3: Check 30 → Found!
```

### Implementation

```javascript
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}

console.log(linearSearch([10, 20, 30, 40, 50], 30));
// 2

console.log(linearSearch([10, 20, 30, 40, 50], 90));
// -1
```

### Explanation

1. Start from index 0.
2. Compare the current element with the target.
3. If both are equal, return the index.
4. Otherwise, move to the next element.
5. If no element matches, return -1.

### Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |

**Space Complexity:** O(1).

### When to Use Linear Search?

- When the array is small.
- When the array is unsorted.
- When simplicity is more important than optimization.
- When only one search is needed in a small collection.

---

## 3. Linear Search Using While Loop

Linear Search can also be implemented using a while loop.

### Implementation

```javascript
function linearSearch(arr, target) {
    let index = 0;

    while (index < arr.length) {
        if (arr[index] === target) {
            return index;
        }

        index++;
    }

    return -1;
}

console.log(linearSearch([5, 10, 15, 20], 15));
// 2
```

**Time Complexity:** O(n).

**Space Complexity:** O(1).

---

## 4. Find All Occurrences Using Linear Search

Sometimes an element appears more than once.

Instead of returning the first matching index, we may need all matching indexes.

### Problem

Find all indexes where the target element appears.

### Example

```javascript
const numbers = [10, 20, 10, 30, 10, 40];

const target = 10;
```

Expected output:

```text
[0, 2, 4]
```

### Implementation

```javascript
function findAllOccurrences(arr, target) {
    const result = [];

    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            result.push(i);
        }
    }

    return result;
}

console.log(findAllOccurrences([10, 20, 10, 30, 10, 40], 10));
// [0, 2, 4]
```

**Time Complexity:** O(n).

**Space Complexity:** O(k), where k is the number of matching indexes stored.

---

## 5. What is Binary Search?

Binary Search is an efficient searching algorithm that repeatedly divides a sorted search range into two halves.

Instead of checking every element, it eliminates half of the remaining search space after each comparison.

**Important:** Standard Binary Search requires sorted data.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50, 60, 70];

const target = 50;
```

We want to find `50`.

### Step 1: Find the Middle

```text
Array:

[10, 20, 30, 40, 50, 60, 70]

Middle Element = 40

Target = 50
```

Since:

```text
50 > 40
```

Search the right half.

### Step 2: Search the Right Half

```text
[50, 60, 70]

Middle Element = 60
```

Since:

```text
50 < 60
```

Search the left half.

### Step 3: Find the Target

```text
[50]

Target = 50

Element Found!
```

Expected output:

```text
Index = 4
```

---

## 6. Binary Search Using Iteration

This is the standard iterative implementation of Binary Search.

### Implementation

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

console.log(
    binarySearch([10, 20, 30, 40, 50, 60, 70], 50)
);
// 4
```

### Explanation

1. Initialize `left` with 0.
2. Initialize `right` with the last index.
3. Calculate the middle index.
4. If the middle element equals the target, return its index.
5. If the target is greater, search the right half.
6. If the target is smaller, search the left half.
7. Continue until the target is found or the search range becomes empty.

### Important Variables

| Variable | Purpose |
|---|---|
| left | Starting index of the search range |
| right | Ending index of the search range |
| mid | Middle index |
| target | Element we want to find |

### Binary Search Formula

```javascript
const mid = Math.floor((left + right) / 2);
```

An alternative overflow-safe formula is:

```javascript
const mid = left + Math.floor((right - left) / 2);
```

In JavaScript, the second formula is useful for expressing the safer general pattern.

### Time and Space Complexity

| Case | Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |

**Space Complexity:** O(1).

---

## 7. Binary Search Dry Run

### Problem

Find the target element 70.

```javascript
const arr = [10, 20, 30, 40, 50, 60, 70, 80, 90];

const target = 70;
```

### Dry Run Table

| Step | Left | Right | Mid | Mid Value | Action |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 8 | 4 | 50 | Search right |
| 2 | 5 | 8 | 6 | 70 | Found |

### Step 1

```text
Left = 0
Right = 8

Mid = Math.floor((0 + 8) / 2)

Mid = 4

arr[4] = 50
```

Since 70 is greater than 50:

```javascript
left = mid + 1;
```

### Step 2

```text
Left = 5
Right = 8

Mid = Math.floor((5 + 8) / 2)

Mid = 6

arr[6] = 70
```

Target found at index 6.

---

## 8. Binary Search Using Recursion

Binary Search can also be implemented recursively.

### Implementation

```javascript
function binarySearchRecursive(arr, target, left = 0, right = arr.length - 1) {
    if (left > right) {
        return -1;
    }

    const mid = Math.floor(left + (right - left) / 2);

    if (arr[mid] === target) {
        return mid;
    }

    if (arr[mid] < target) {
        return binarySearchRecursive(arr, target, mid + 1, right);
    }

    return binarySearchRecursive(arr, target, left, mid - 1);
}

console.log(
    binarySearchRecursive([10, 20, 30, 40, 50, 60, 70], 50)
);
// 4
```

### Explanation

**Base Case:**

```javascript
if (left > right) {
    return -1;
}
```

This means the search range is empty.

**Recursive Case:**

If the target is greater than the middle element:

```javascript
return binarySearchRecursive(arr, target, mid + 1, right);
```

Otherwise:

```javascript
return binarySearchRecursive(arr, target, left, mid - 1);
```

### Complexity

| Complexity | Value |
|---|---|
| Time | O(log n) |
| Space | O(log n) |

Recursive Binary Search uses additional Call Stack space.

---

## 9. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Approach | Checks elements one by one | Divides search range in half |
| Sorted Array Required | No | Yes |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Space | O(1) | O(1) iterative |
| Implementation | Simple | Requires careful boundaries |

### Example Comparison

Suppose we have 1,000,000 sorted elements.

Linear Search may need to check up to:

```text
1,000,000 elements
```

Binary Search needs approximately:

```text
log₂(1,000,000) ≈ 20 comparisons
```

This is why Binary Search is much faster for large sorted datasets.

---

## 10. Find First Occurrence Using Binary Search

### Problem

Given a sorted array containing duplicate elements, find the first occurrence of the target.

### Example

```javascript
const arr = [10, 20, 20, 20, 30, 40];

const target = 20;
```

Expected output:

```text
1
```

### Implementation

```javascript
function firstOccurrence(arr, target) {
    let left = 0;
    let right = arr.length - 1;
    let answer = -1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] === target) {
            answer = mid;
            right = mid - 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}

console.log(firstOccurrence([10, 20, 20, 20, 30, 40], 20));
// 1
```

### Explanation

When the target is found, we store the current index.

But instead of returning immediately, we continue searching on the left side.

```javascript
answer = mid;
right = mid - 1;
```

This helps us find the first occurrence.

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

---

## 11. Find Last Occurrence Using Binary Search

### Problem

Find the last occurrence of a target element in a sorted array.

### Example

```javascript
const arr = [10, 20, 20, 20, 30, 40];

const target = 20;
```

Expected output:

```text
3
```

### Implementation

```javascript
function lastOccurrence(arr, target) {
    let left = 0;
    let right = arr.length - 1;
    let answer = -1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] === target) {
            answer = mid;
            left = mid + 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}

console.log(lastOccurrence([10, 20, 20, 20, 30, 40], 20));
// 3
```

### Explanation

When the target is found, store the index and continue searching on the right side.

```javascript
answer = mid;
left = mid + 1;
```

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

---

## 12. Count Occurrences Using Binary Search

### Problem

Count how many times a target appears in a sorted array.

### Example

```javascript
const arr = [10, 20, 20, 20, 30, 40];

const target = 20;
```

Expected output:

```text
3
```

### Implementation

```javascript
function countOccurrences(arr, target) {
    const first = firstOccurrence(arr, target);

    if (first === -1) {
        return 0;
    }

    const last = lastOccurrence(arr, target);

    return last - first + 1;
}

console.log(countOccurrences([10, 20, 20, 20, 30, 40], 20));
// 3
```

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

---

## 13. Search Insert Position

### Problem

Given a sorted array and a target, return its index if it exists.

If it does not exist, return the index where it should be inserted to maintain sorted order.

### Example 1

```javascript
const arr = [1, 3, 5, 6];

const target = 5;
```

Output:

```text
2
```

### Example 2

```javascript
const arr = [1, 3, 5, 6];

const target = 2;
```

Output:

```text
1
```

### Implementation

```javascript
function searchInsert(arr, target) {
    let left = 0;
    let right = arr.length;

    while (left < right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}

console.log(searchInsert([1, 3, 5, 6], 5));
// 2

console.log(searchInsert([1, 3, 5, 6], 2));
// 1

console.log(searchInsert([1, 3, 5, 6], 7));
// 4
```

### Explanation

This algorithm finds the first position where an element is greater than or equal to the target.

This is also known as the Lower Bound.

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

---

## 14. Lower Bound

### What is Lower Bound?

The Lower Bound is the first index where the element is greater than or equal to the target.

### Example

```javascript
const arr = [10, 20, 20, 30, 40];

const target = 20;
```

Output:

```text
1
```

Because index 1 is the first position containing a value greater than or equal to 20.

### Implementation

```javascript
function lowerBound(arr, target) {
    let left = 0;
    let right = arr.length;

    while (left < right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}

console.log(lowerBound([10, 20, 20, 30, 40], 20));
// 1
```

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

---

## 15. Upper Bound

### What is Upper Bound?

The Upper Bound is the first index where the element is strictly greater than the target.

### Example

```javascript
const arr = [10, 20, 20, 30, 40];

const target = 20;
```

Output:

```text
3
```

Because index 3 contains 30, the first element greater than 20.

### Implementation

```javascript
function upperBound(arr, target) {
    let left = 0;
    let right = arr.length;

    while (left < right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] <= target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}

console.log(upperBound([10, 20, 20, 30, 40], 20));
// 3
```

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

### Lower Bound vs Upper Bound

| Concept | Condition | Meaning |
|---|---|---|
| Lower Bound | arr[mid] >= target | First element greater than or equal to target |
| Upper Bound | arr[mid] > target | First element strictly greater than target |

The count of target occurrences in a sorted array can also be calculated using:

```javascript
count = upperBound(arr, target) - lowerBound(arr, target);
```

---

## 16. Search in a Rotated Sorted Array

### Problem

A sorted array is rotated at some unknown pivot.

Find the target element in O(log n) time.

### Example

```javascript
const arr = [40, 50, 60, 70, 10, 20, 30];

const target = 20;
```

Expected output:

```text
5
```

### Understanding Rotation

Original sorted array:

```text
[10, 20, 30, 40, 50, 60, 70]
```

Rotated array:

```text
[40, 50, 60, 70, 10, 20, 30]
```

At least one half of the current search range is sorted.

We use this property to eliminate half of the search range.

### Implementation

```javascript
function searchRotatedArray(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        // Check whether the left half is sorted.
        if (arr[left] <= arr[mid]) {
            if (target >= arr[left] && target < arr[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // The right half is sorted.
            if (target > arr[mid] && target <= arr[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}

console.log(
    searchRotatedArray([40, 50, 60, 70, 10, 20, 30], 20)
);
// 5
```

**Time Complexity:** O(log n) for distinct elements.

**Space Complexity:** O(1).

Note: This implementation assumes the array contains distinct values. Duplicates require additional handling and can degrade the worst-case time complexity to O(n).

---

## 17. Find Minimum in a Rotated Sorted Array

### Problem

Find the minimum element in a rotated sorted array containing distinct values.

### Example

```javascript
const arr = [40, 50, 60, 70, 10, 20, 30];
```

Expected output:

```text
10
```

### Implementation

```javascript
function findMinimum(arr) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] > arr[right]) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return arr[left];
}

console.log(findMinimum([40, 50, 60, 70, 10, 20, 30]));
// 10
```

### Explanation

If the middle element is greater than the last element, the minimum must be on the right side.

Otherwise, the minimum is at the middle or on the left side.

**Time Complexity:** O(log n).

**Space Complexity:** O(1).

Note: This implementation assumes a non-empty array with distinct values.

---

## 18. Binary Search on Answer

This is an advanced Binary Search technique.

Sometimes we are not searching for an element in an array.

Instead, we are searching for the smallest or largest answer that satisfies a particular condition.

### Example: Minimum Speed to Finish Work

Suppose a worker needs to complete 8 units of work.

We want to find the minimum number of units they must complete per hour to finish within 4 hours.

### Input

```javascript
const work = [3, 6, 7, 11];

const hours = 8;
```

For a speed of 4 units per hour:

```text
3 → 1 hour
6 → 2 hours
7 → 2 hours
11 → 3 hours

Total = 8 hours
```

We need to find the minimum speed that allows all work to finish within 8 hours.

### Implementation

```javascript
function minimumSpeed(work, hours) {
    let left = 1;
    let right = Math.max(...work);

    while (left < right) {
        const mid = Math.floor(left + (right - left) / 2);

        let totalHours = 0;

        for (const units of work) {
            totalHours += Math.ceil(units / mid);
        }

        if (totalHours <= hours) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

console.log(minimumSpeed([3, 6, 7, 11], 8));
// 4
```

### Explanation

1. Minimum possible speed is 1.
2. Maximum possible speed is the largest work value.
3. Calculate the middle speed.
4. Calculate the total time required.
5. If the time is within the limit, try a smaller speed.
6. Otherwise, increase the speed.
7. Continue until the minimum valid speed is found.

**Time Complexity:** O(n log M), where M is the maximum work value.

**Space Complexity:** O(1).

### Important Concept

Binary Search on Answer works when the condition is monotonic.

For this example:

- If a speed is sufficient, every higher speed is also sufficient.
- If a speed is insufficient, every lower speed is also insufficient.

This property allows us to use Binary Search.

---

## 19. Jump Search

Jump Search is a searching algorithm designed for sorted arrays.

Instead of checking every element, it jumps forward by a fixed block size.

If the target may be inside a block, it performs Linear Search within that block.

### Example

```javascript
const arr = [10, 20, 30, 40, 50, 60, 70, 80, 90];

const target = 70;
```

For an array of length 9, use a jump size of approximately:

```text
√9 = 3
```

The algorithm checks positions:

```text
Index 2 → 30

Index 5 → 60

Index 8 → 90
```

Since 70 is between 60 and 90, search that block linearly.

### Implementation

```javascript
function jumpSearch(arr, target) {
    const n = arr.length;

    if (n === 0) {
        return -1;
    }

    const jump = Math.floor(Math.sqrt(n));

    let previous = 0;
    let current = jump;

    while (previous < n && arr[Math.min(current, n) - 1] < target) {
        previous = current;
        current += jump;
    }

    for (
        let i = previous;
        i < Math.min(current, n);
        i++
    ) {
        if (arr[i] === target) {
            return i;
        }

        if (arr[i] > target) {
            return -1;
        }
    }

    return -1;
}

console.log(
    jumpSearch([10, 20, 30, 40, 50, 60, 70, 80, 90], 70)
);
// 6
```

**Time Complexity:** O(√n).

**Space Complexity:** O(1).

Note: Jump Search requires a sorted array.

---

## 20. Searching Algorithms Complexity Comparison

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Linear Search | O(1) | O(n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) |
| Jump Search | O(1) | O(√n) | O(√n) |

### Space Complexity

| Algorithm | Space Complexity |
|---|---|
| Linear Search | O(1) |
| Iterative Binary Search | O(1) |
| Recursive Binary Search | O(log n) |
| Jump Search | O(1) |

---

## 21. Important Interview Questions

### Q1. What is Searching?

Searching is the process of finding a specific element in a collection of data.

### Q2. What is Linear Search?

Linear Search checks each element one by one until the target is found or the collection ends.

### Q3. What is Binary Search?

Binary Search repeatedly divides a sorted search range into two halves.

### Q4. Does Binary Search require a sorted array?

Yes. Standard Binary Search requires sorted data.

### Q5. What is the time complexity of Linear Search?

O(n) in the average and worst cases.

### Q6. What is the time complexity of Binary Search?

O(log n) in the average and worst cases.

### Q7. Why is Binary Search faster than Linear Search?

Because Binary Search eliminates half of the remaining search space after each comparison.

### Q8. What is the difference between iterative and recursive Binary Search?

Iterative Binary Search uses loops, while recursive Binary Search uses function calls.

### Q9. What is Lower Bound?

The first index where the element is greater than or equal to the target.

### Q10. What is Upper Bound?

The first index where the element is strictly greater than the target.

### Q11. What is Binary Search on Answer?

It uses Binary Search to find an optimal answer in a range when the feasibility condition is monotonic.

### Q12. What is Jump Search?

Jump Search skips blocks of elements and then performs Linear Search within the possible block.

### Q13. Can Binary Search work on a descending sorted array?

Yes, but the comparison conditions must be adjusted for descending order.

### Q14. What is the difference between finding an element and finding its first occurrence?

Finding an element can return immediately after a match. Finding the first occurrence continues searching the left side after a match.

---

## 22. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Implement Linear Search.
2. Implement Binary Search.
3. Find the first occurrence of an element.
4. Find the last occurrence of an element.
5. Count occurrences of an element.
6. Find the insertion position of a target.
7. Implement Recursive Binary Search.

### Intermediate Level

8. Find the Lower Bound.
9. Find the Upper Bound.
10. Find the floor of a target in a sorted array.
11. Find the ceiling of a target in a sorted array.
12. Search in a Rotated Sorted Array.
13. Find the minimum in a Rotated Sorted Array.
14. Find a peak element.
15. Find the single non-duplicate element in a sorted array.

### Advanced Level

16. Search in a 2D Matrix.
17. Find the Median of Two Sorted Arrays.
18. Find the Kth Smallest Element in a Sorted Matrix.
19. Find the Minimum Eating Speed.
20. Allocate Books using Binary Search on Answer.
21. Split Array Largest Sum.
22. Aggressive Cows problem.

---

## 23. Key Takeaways

- Searching helps locate elements in a collection.
- Linear Search checks elements one by one.
- Binary Search divides a sorted search range into halves.
- Binary Search requires sorted data.
- Linear Search has O(n) average and worst-case time complexity.
- Binary Search has O(log n) average and worst-case time complexity.
- Iterative Binary Search uses O(1) auxiliary space.
- Recursive Binary Search uses O(log n) Call Stack space.
- Lower Bound finds the first element greater than or equal to the target.
- Upper Bound finds the first element strictly greater than the target.
- Binary Search on Answer is useful for optimization problems.
- Always understand the search boundaries before implementing Binary Search.

---

## 24. Quick Revision

### Linear Search

```javascript
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}
```

### Iterative Binary Search

```javascript
function binarySearch(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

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
```

### First Occurrence

```javascript
function firstOccurrence(arr, target) {
    let left = 0;
    let right = arr.length - 1;
    let answer = -1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] === target) {
            answer = mid;
            right = mid - 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}
```

### Last Occurrence

```javascript
function lastOccurrence(arr, target) {
    let left = 0;
    let right = arr.length - 1;
    let answer = -1;

    while (left <= right) {
        const mid = Math.floor(left + (right - left) / 2);

        if (arr[mid] === target) {
            answer = mid;
            left = mid + 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}
```

### Quick Reference

| Concept | Time Complexity |
|---|---|
| Linear Search | O(n) |
| Binary Search | O(log n) |
| Recursive Binary Search | O(log n) |
| First Occurrence | O(log n) |
| Last Occurrence | O(log n) |
| Lower Bound | O(log n) |
| Upper Bound | O(log n) |
| Jump Search | O(√n) |
| Binary Search on Answer | Depends on search range and feasibility check |

---

