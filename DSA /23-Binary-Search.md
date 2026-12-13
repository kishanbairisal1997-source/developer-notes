
# Part 23 – Binary Search

## 1. What is Binary Search?

Binary Search is an efficient searching algorithm that repeatedly divides a sorted array into two halves to find a target element.

Instead of checking every element one by one, Binary Search checks the middle element and eliminates half of the remaining search space in each iteration.

**Important:** Binary Search requires the array to be sorted.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50, 60, 70];

const target = 50;
```

We want to find `50`.

Binary Search checks the middle element:

- Middle element = 40
- Target = 50
- Since 50 is greater than 40, search the right half.
- Middle element of the remaining range = 60
- Since 50 is smaller than 60, search the left half.
- We find 50.

Result: Index `4`.

---

## 2. How Does Binary Search Work?

Binary Search uses three important variables:

| Variable | Meaning |
|---|---|
| `low` | Starting index of the search range |
| `high` | Ending index of the search range |
| `mid` | Middle index of the search range |

### Steps

1. Set `low = 0`.
2. Set `high = arr.length - 1`.
3. Calculate the middle index.
4. Compare the middle element with the target.
5. If both are equal, return the middle index.
6. If the target is smaller, search the left half.
7. If the target is larger, search the right half.
8. Repeat until the element is found or the search range becomes empty.

### Middle Index Formula

```javascript
const mid = Math.floor((low + high) / 2);
```

A safer formula for languages with fixed-width integer arithmetic is:

```javascript
const mid = low + Math.floor((high - low) / 2);
```

---

## 3. Visual Representation of Binary Search

Consider this sorted array:

```text
Array: [10, 20, 30, 40, 50, 60, 70]
Target: 50
```

### Step 1

```text
Index:  0   1   2   3   4   5   6
Array: [10, 20, 30, 40, 50, 60, 70]
                    ^
                   MID

Middle = 40

50 > 40

Search the right half.
```

### Step 2

```text
Array: [10, 20, 30, 40, 50, 60, 70]
                         [50, 60, 70]
                               ^
                              MID

Middle = 60

50 < 60

Search the left half.
```

### Step 3

```text
Array: [10, 20, 30, 40, 50, 60, 70]
                         [50]
                          ^
                         MID

Middle = 50

Target found!

Result: Index 4
```

---

## 4. Iterative Binary Search

The iterative approach uses a `while` loop.

```javascript
function binarySearch(arr, target) {
    let low = 0;
    let high = arr.length - 1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        if (target < arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 40, 50, 60, 70];

console.log(binarySearch(numbers, 50));
// Output: 4

console.log(binarySearch(numbers, 100));
// Output: -1
```

### Explanation

- `low = 0`: Start from the first index.
- `high = arr.length - 1`: Start with the last index as the upper boundary.
- `while (low <= high)`: Continue while a valid search range exists.
- `mid`: Calculate the middle index.
- `arr[mid] === target`: Check whether the target is found.
- `high = mid - 1`: Search the left half.
- `low = mid + 1`: Search the right half.
- `return -1`: Target is not present.

---

## 5. Dry Run of Binary Search

Consider:

```javascript
const arr = [10, 20, 30, 40, 50, 60, 70];
const target = 50;
```

### Step-by-Step Execution

| Step | Low | High | Mid | arr[mid] | Action |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 40 | Search right |
| 2 | 4 | 6 | 5 | 60 | Search left |
| 3 | 4 | 4 | 4 | 50 | Found |

### Final Output

```javascript
4
```

The target `50` is found at index `4`.

---

## 6. Recursive Binary Search

Binary Search can also be implemented using recursion.

```javascript
function binarySearchRecursive(arr, target, low = 0, high = arr.length - 1) {
    if (low > high) {
        return -1;
    }

    const mid = low + Math.floor((high - low) / 2);

    if (arr[mid] === target) {
        return mid;
    }

    if (target < arr[mid]) {
        return binarySearchRecursive(arr, target, low, mid - 1);
    }

    return binarySearchRecursive(arr, target, mid + 1, high);
}

const numbers = [10, 20, 30, 40, 50, 60, 70];

console.log(binarySearchRecursive(numbers, 50));
// Output: 4
```

### Explanation

1. Check whether `low > high`.
2. If true, return `-1`.
3. Calculate the middle index.
4. If the middle element matches the target, return its index.
5. If the target is smaller, recursively search the left half.
6. Otherwise, recursively search the right half.

**Important:** Recursive Binary Search uses O(log n) call-stack space in the worst case.

---

## 7. Binary Search – Find First Occurrence

When an array contains duplicate elements, the basic Binary Search may return any matching index.

To find the first occurrence, continue searching the left half after finding a match.

```javascript
function firstOccurrence(arr, target) {
    let low = 0;
    let high = arr.length - 1;
    let result = -1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            result = mid;
            high = mid - 1;
        } else if (target < arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return result;
}

const numbers = [10, 20, 20, 20, 30, 40];

console.log(firstOccurrence(numbers, 20));
// Output: 1
```

**Output:** `1`

---

## 8. Binary Search – Find Last Occurrence

To find the last occurrence, continue searching the right half after finding a match.

```javascript
function lastOccurrence(arr, target) {
    let low = 0;
    let high = arr.length - 1;
    let result = -1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            result = mid;
            low = mid + 1;
        } else if (target < arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return result;
}

const numbers = [10, 20, 20, 20, 30, 40];

console.log(lastOccurrence(numbers, 20));
// Output: 3
```

**Output:** `3`

---

## 9. Binary Search – Count Occurrences

We can use the first and last occurrence positions to calculate the total number of occurrences.

Formula:

```text
Count = Last Occurrence - First Occurrence + 1
```

Implementation:

```javascript
function countOccurrences(arr, target) {
    const first = firstOccurrence(arr, target);
    const last = lastOccurrence(arr, target);

    if (first === -1) {
        return 0;
    }

    return last - first + 1;
}

const numbers = [10, 20, 20, 20, 30, 40];

console.log(countOccurrences(numbers, 20));
// Output: 3
```

**Time Complexity:** O(log n), because we perform two Binary Searches.

---

## 10. Binary Search – Search Insertion Position

This is a common interview problem.

Find the index where the target should be inserted to maintain sorted order.

If the target already exists, return its index.

```javascript
function searchInsertPosition(arr, target) {
    let low = 0;
    let high = arr.length - 1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        if (target < arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return low;
}

const numbers = [10, 20, 30, 40, 50];

console.log(searchInsertPosition(numbers, 30));
// Output: 2

console.log(searchInsertPosition(numbers, 35));
// Output: 3

console.log(searchInsertPosition(numbers, 60));
// Output: 5
```

### Explanation

When the loop finishes, `low` represents the correct insertion position.

---

## 11. Binary Search – Search in Descending Order

Standard Binary Search assumes ascending order.

For a descending array, we need to reverse the comparison logic.

```javascript
function binarySearchDescending(arr, target) {
    let low = 0;
    let high = arr.length - 1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        if (target > arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return -1;
}

const numbers = [70, 60, 50, 40, 30, 20, 10];

console.log(binarySearchDescending(numbers, 40));
// Output: 3
```

---

## 12. Time Complexity of Binary Search

Binary Search eliminates approximately half of the remaining elements in each iteration.

Suppose the array contains 16 elements:

```text
16 → 8 → 4 → 2 → 1
```

The search space becomes smaller after every comparison.

### Best Case – O(1)

The target is found at the middle position during the first comparison.

### Average Case – O(log n)

The algorithm repeatedly divides the search range.

### Worst Case – O(log n)

The target is at the end of the search process or does not exist.

### Complexity Table

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |

### Space Complexity

**Iterative Binary Search:**

O(1), because it uses only a constant amount of extra memory.

**Recursive Binary Search:**

O(log n), because each recursive call uses stack space.

---

## 13. Why Is Binary Search O(log n)?

Let's understand with an example.

Suppose we have 1,000 elements.

Every step approximately halves the search range:

```text
1000
 500
 250
 125
  63
  32
  16
   8
   4
   2
   1
```

It takes approximately 10 steps to reduce 1,000 elements to one.

This is why Binary Search has logarithmic time complexity.

Mathematically:

```text
log₂(1000) ≈ 9.97
```

Therefore, Binary Search requires approximately 10 divisions in this example.

---

## 14. Advantages of Binary Search

1. Very efficient for large sorted datasets.
2. Time complexity is O(log n).
3. Eliminates half of the search range in each iteration.
4. Iterative implementation requires O(1) extra space.
5. Useful in many advanced DSA problems.

## 15. Disadvantages of Binary Search

1. Requires sorted data.
2. More complex than Linear Search.
3. Maintaining sorted data can require additional work.
4. Not suitable for efficient searching in linked lists using index-based access.
5. Recursive implementation uses additional call-stack memory.

---

## 16. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Technique | Sequential Search | Divide and Conquer |
| Sorted Array Required | No | Yes |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Iterative Space | O(1) | O(1) |
| Large Sorted Data | Less Efficient | More Efficient |
| Implementation | Simple | Comparatively Complex |

### When Should You Use Each?

**Use Linear Search when:**
- The array is small.
- The data is unsorted.
- You only need a simple sequential scan.

**Use Binary Search when:**
- The data is sorted.
- The dataset is large.
- You need efficient repeated searching.

---

## 17. Important Interview Questions

### Q1. What is Binary Search?

Binary Search is an efficient searching algorithm that repeatedly divides a sorted array into two halves to locate a target element.

### Q2. Does Binary Search require a sorted array?

Yes. Standard Binary Search requires the data to be sorted according to the comparison order.

### Q3. What is the worst-case time complexity?

O(log n).

### Q4. What is the best-case time complexity?

O(1), when the target is found at the middle index in the first comparison.

### Q5. What is the difference between iterative and recursive Binary Search?

Iterative Binary Search uses a loop, while recursive Binary Search calls itself to search smaller ranges.

### Q6. What is the space complexity of iterative Binary Search?

O(1).

### Q7. What is the space complexity of recursive Binary Search?

O(log n) in the worst case due to recursive function calls.

### Q8. What happens if the array is not sorted?

Standard Binary Search may return an incorrect result because its elimination logic depends on sorted order.

### Q9. Can Binary Search work with descending arrays?

Yes. We need to adjust the comparison conditions according to the sorting order.

### Q10. What is Divide and Conquer?

Divide and Conquer is an algorithmic technique that divides a problem into smaller subproblems, solves them, and combines results when necessary.

Binary Search uses this technique by repeatedly reducing the search range.

---

## 18. Practice Problems

Try solving these problems yourself.

### Beginner Level

1. Implement iterative Binary Search.
2. Implement recursive Binary Search.
3. Search for an element in a sorted array.
4. Find the first occurrence of an element.
5. Find the last occurrence of an element.

### Intermediate Level

6. Count occurrences of an element in a sorted array.
7. Find the insertion position of a target.
8. Find the first and last positions of a target.
9. Find the smallest element in a rotated sorted array.
10. Search in a descending sorted array.

### Challenge Level

11. Search in a rotated sorted array.
12. Find the peak element in an array.
13. Find the square root of a number using Binary Search.
14. Find the minimum element in a rotated sorted array.
15. Find the median of two sorted arrays.

---

## 19. Key Takeaways

- Binary Search is based on Divide and Conquer.
- It requires sorted data.
- It repeatedly divides the search range into two halves.
- `low`, `high`, and `mid` are the three important variables.
- Best-case time complexity is O(1).
- Average and worst-case time complexity are O(log n).
- Iterative space complexity is O(1).
- Recursive space complexity is O(log n).
- Binary Search is highly useful for large sorted datasets.

---

## 20. Quick Revision

```javascript
function binarySearch(arr, target) {
    let low = 0;
    let high = arr.length - 1;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        if (target < arr[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 40, 50, 60, 70];

console.log(binarySearch(numbers, 50));
// Output: 4
```

| Concept | Complexity / Detail |
|---|---|
| Best Time | O(1) |
| Average Time | O(log n) |
| Worst Time | O(log n) |
| Iterative Space | O(1) |
| Recursive Space | O(log n) |
| Sorted Array Required | Yes |
| Technique | Divide and Conquer |

---

