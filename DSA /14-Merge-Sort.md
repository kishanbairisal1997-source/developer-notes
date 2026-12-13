# Part 14: Merge Sort

## 1. What is Merge Sort?

Merge Sort is an efficient comparison-based sorting algorithm that uses the Divide and Conquer approach.

It divides an array into smaller subarrays, sorts those subarrays individually, and then merges them to produce one completely sorted array.

Merge Sort follows three main steps:

1. Divide: Divide the array into smaller halves.
2. Conquer: Sort each half recursively.
3. Combine: Merge the sorted halves into one sorted array.

### Example

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];

// Sorted Array
[1, 2, 3, 4, 5, 6, 7, 8]
```

## 2. What is Divide and Conquer?

Divide and Conquer is an algorithmic technique that breaks a large problem into smaller subproblems.

Each subproblem is solved independently, and the results are combined to solve the original problem.

It has three steps:

1. Divide the problem into smaller subproblems.
2. Solve each subproblem.
3. Combine the results.

### Examples of Divide and Conquer Algorithms

- Merge Sort
- Quick Sort
- Binary Search

## 3. How Does Merge Sort Work?

Consider the following array:

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];
```

Merge Sort repeatedly divides the array into two halves until every subarray contains only one element.

Then it merges those smaller arrays in sorted order.

### Step 1: Divide the Array

Initial Array:

```text
[8, 3, 5, 4, 7, 6, 1, 2]
```

Divide into two halves:

```text
[8, 3, 5, 4]       [7, 6, 1, 2]
```

Divide again:

```text
[8, 3] [5, 4]      [7, 6] [1, 2]
```

Divide again:

```text
[8] [3] [5] [4]   [7] [6] [1] [2]
```

Now every subarray contains one element.

A single-element array is already sorted.

### Step 2: Merge the Arrays

Merge individual elements in sorted order.

```text
[8] [3]  -> [3, 8]

[5] [4]  -> [4, 5]

[7] [6]  -> [6, 7]

[1] [2]  -> [1, 2]
```

Now merge the sorted pairs:

```text
[3, 8] + [4, 5]
          |
       [3, 4, 5, 8]

[6, 7] + [1, 2]
          |
       [1, 2, 6, 7]
```

### Step 3: Final Merge

Merge the two sorted arrays:

```text
[3, 4, 5, 8]

[1, 2, 6, 7]
```

Final sorted array:

```text
[1, 2, 3, 4, 5, 6, 7, 8]
```

## 4. Understanding Merge Sort Visually

The complete process looks like this:

```text
                 [8, 3, 5, 4, 7, 6, 1, 2]
                           /      \
                          /        \
                  [8, 3, 5, 4]   [7, 6, 1, 2]
                    /     \        /     \
                 [8, 3]  [5, 4] [7, 6]  [1, 2]
                  / \     / \     / \     / \
                [8] [3] [5] [4] [7] [6] [1] [2]

                         MERGING
                         
                 [3, 8]       [4, 5]
                      \       /
                    [3, 4, 5, 8]

                 [6, 7]       [1, 2]
                      \       /
                    [1, 2, 6, 7]

                         FINAL MERGE

                 [1, 2, 3, 4, 5, 6, 7, 8]
```

## 5. Merge Sort Implementation in JavaScript

Merge Sort requires two main functions:

1. mergeSort(): Divides the array into smaller parts.
2. merge(): Combines two sorted arrays.

### Step 1: Implement mergeSort()

```javascript
function mergeSort(arr) {

    // Base condition
    if (arr.length <= 1) {
        return arr;
    }

    // Find the middle index
    let mid = Math.floor(arr.length / 2);

    // Divide the array
    let left = arr.slice(0, mid);
    let right = arr.slice(mid);

    // Recursively sort both halves
    let sortedLeft = mergeSort(left);
    let sortedRight = mergeSort(right);

    // Merge both sorted halves
    return merge(sortedLeft, sortedRight);
}
```

### Step 2: Implement merge()

```javascript
function merge(left, right) {

    let result = [];

    let i = 0;
    let j = 0;

    // Compare elements from both arrays
    while (i < left.length && j < right.length) {

        if (left[i] < right[j]) {

            result.push(left[i]);
            i++;

        } else {

            result.push(right[j]);
            j++;
        }
    }

    // Add remaining elements from left array
    while (i < left.length) {

        result.push(left[i]);
        i++;
    }

    // Add remaining elements from right array
    while (j < right.length) {

        result.push(right[j]);
        j++;
    }

    return result;
}
```

### Step 3: Complete Merge Sort Program

```javascript
function mergeSort(arr) {

    if (arr.length <= 1) {
        return arr;
    }

    let mid = Math.floor(arr.length / 2);

    let left = arr.slice(0, mid);
    let right = arr.slice(mid);

    let sortedLeft = mergeSort(left);
    let sortedRight = mergeSort(right);

    return merge(sortedLeft, sortedRight);
}

function merge(left, right) {

    let result = [];

    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {

        if (left[i] < right[j]) {

            result.push(left[i]);
            i++;

        } else {

            result.push(right[j]);
            j++;
        }
    }

    while (i < left.length) {
        result.push(left[i]);
        i++;
    }

    while (j < right.length) {
        result.push(right[j]);
        j++;
    }

    return result;
}

let numbers = [8, 3, 5, 4, 7, 6, 1, 2];

console.log(mergeSort(numbers));

// Output: [1, 2, 3, 4, 5, 6, 7, 8]
```

## 6. Understanding the Base Condition

The base condition is very important in recursion.

```javascript
if (arr.length <= 1) {
    return arr;
}
```

### Why Do We Need It?

Merge Sort continuously divides the array into smaller arrays.

If we do not provide a base condition, recursion will continue indefinitely.

When an array contains only one element, it is already sorted.

Therefore, recursion stops when the array length becomes 1 or 0.

## 7. Understanding the Merge Function

The merge() function combines two already sorted arrays into one sorted array.

Example:

```javascript
let left = [2, 5, 8];

let right = [1, 3, 6];
```

Compare the elements one by one:

```text
Compare 2 and 1

Take 1

Result: [1]
```

```text
Compare 2 and 3

Take 2

Result: [1, 2]
```

```text
Compare 5 and 3

Take 3

Result: [1, 2, 3]
```

```text
Compare 5 and 6

Take 5

Result: [1, 2, 3, 5]
```

```text
Compare 8 and 6

Take 6

Result: [1, 2, 3, 5, 6]
```

Finally, add the remaining element:

```text
[1, 2, 3, 5, 6, 8]
```

Final merged array:

```javascript
[1, 2, 3, 5, 6, 8]
```

## 8. Understanding Recursion in Merge Sort

Merge Sort uses recursion to divide the array into smaller subarrays.

Consider:

```javascript
let arr = [4, 2, 6, 1];
```

The recursive calls divide the array:

```text
mergeSort([4, 2, 6, 1])

    mergeSort([4, 2])

        mergeSort([4])
        mergeSort([2])

    mergeSort([6, 1])

        mergeSort([6])
        mergeSort([1])
```

After reaching the base condition, the recursive calls return and the arrays are merged.

```text
[4] + [2] -> [2, 4]

[6] + [1] -> [1, 6]

[2, 4] + [1, 6]

Final: [1, 2, 4, 6]
```

This process is called recursive divide and conquer.

## 9. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

### Space Complexity

```text
O(n)
```

### Explanation

**Best Case: O(n log n)**

The array is divided into approximately log n levels, and merging processes all n elements at each level.

**Average Case: O(n log n)**

The algorithm consistently divides and merges the array.

**Worst Case: O(n log n)**

Merge Sort maintains the same divide and merge process regardless of the initial arrangement of elements.

**Space Complexity: O(n)**

The implementation creates additional arrays during splitting and merging.

The recursion also uses a call stack of O(log n) depth.

The overall auxiliary space complexity is O(n).

### Understanding O(n log n)

Merge Sort divides the array approximately log n times.

At every level, merging processes n elements in total.

Therefore:

```text
Time Complexity = O(n) × O(log n)

Time Complexity = O(n log n)
```

## 10. Important Characteristics of Merge Sort

| Property | Merge Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Technique | Divide and Conquer |
| In-place | No (Standard Implementation) |
| Stable | Yes |
| Adaptive | No |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Space Complexity | O(n) |

## 11. Merge Sort vs Bubble Sort vs Selection Sort vs Insertion Sort

| Feature | Bubble Sort | Selection Sort | Insertion Sort | Merge Sort |
|---|---|---|---|---|
| Technique | Swapping | Selection | Insertion | Divide and Conquer |
| Best Time | O(n) | O(n²) | O(n) | O(n log n) |
| Average Time | O(n²) | O(n²) | O(n²) | O(n log n) |
| Worst Time | O(n²) | O(n²) | O(n²) | O(n log n) |
| Space | O(1) | O(1) | O(1) | O(n) |
| Stable | Yes | No | Yes | Yes |
| In-place | Yes | Yes | Yes | No (Standard) |

### Which Sorting Algorithm Is Better?

- Bubble Sort: Useful for learning basic sorting concepts.
- Selection Sort: Useful when reducing the number of swaps is important.
- Insertion Sort: Good for small and nearly sorted arrays.
- Merge Sort: Good for large datasets when predictable O(n log n) performance is required.

## 12. Advantages of Merge Sort

1. Efficient for large datasets.
2. Guaranteed O(n log n) time complexity.
3. Stable sorting algorithm.
4. Uses the Divide and Conquer approach.
5. Works well for linked lists.
6. Suitable for external sorting when data is too large to fit into memory.

## 13. Disadvantages of Merge Sort

1. Requires additional memory.
2. Standard array implementation is not in-place.
3. Recursive calls introduce function-call overhead.
4. May be less efficient for very small arrays compared with simpler sorting algorithms.

## 14. Merge Sort Interview Questions

### Q1. What is Merge Sort?

Merge Sort is a comparison-based sorting algorithm that uses Divide and Conquer to divide an array into smaller parts, sort them, and merge them.

### Q2. What is Divide and Conquer?

It is an algorithmic technique that divides a large problem into smaller subproblems, solves them independently, and combines their results.

### Q3. What is the time complexity of Merge Sort?

Best, average, and worst-case time complexity is O(n log n).

### Q4. What is the space complexity of Merge Sort?

O(n) for the standard array implementation.

### Q5. Is Merge Sort stable?

Yes. It preserves the relative order of equal elements when implemented correctly.

### Q6. Is Merge Sort an in-place algorithm?

No. The standard array implementation requires additional memory for merging.

### Q7. Why do we need the base condition?

The base condition stops recursion when the array contains zero or one element.

### Q8. What is the purpose of the merge() function?

It combines two sorted arrays into one sorted array.

### Q9. Why is Merge Sort better than Bubble Sort for large datasets?

Merge Sort has O(n log n) time complexity, while Bubble Sort has O(n²) average and worst-case time complexity.

### Q10. Can Merge Sort work with duplicate elements?

Yes. It can sort arrays containing duplicate values.

### Q11. Does Merge Sort always divide the array into equal halves?

It divides the array into two parts whose sizes differ by at most one element.

### Q12. What is the recurrence relation of Merge Sort?

```text
T(n) = 2T(n/2) + O(n)
```

It gives:

```text
T(n) = O(n log n)
```

## 15. Practice Problems

Try solving these problems without looking at the implementation.

1. Implement Merge Sort in JavaScript.
2. Sort an array in ascending order.
3. Sort an array in descending order.
4. Sort an array containing duplicate elements.
5. Sort an array containing negative and positive numbers.
6. Implement the merge() function separately.
7. Count the number of merge operations.
8. Find the middle index of an array.
9. Merge two already sorted arrays.
10. Calculate the time complexity of Merge Sort.
11. Explain the recursion tree of Merge Sort.
12. Compare Merge Sort with Insertion Sort.

## 16. Key Takeaways

- Merge Sort is a comparison-based sorting algorithm.
- It uses the Divide and Conquer technique.
- It divides an array into smaller subarrays.
- It recursively sorts both halves.
- It merges the sorted halves into one sorted array.
- Its best, average, and worst-case time complexity is O(n log n).
- Its auxiliary space complexity is O(n).
- It is a stable sorting algorithm.
- The standard array implementation is not in-place.
- It is useful for sorting large datasets efficiently.

## 17. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Merge Sort |
| Technique | Divide and Conquer |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Space | O(n) |
| Stable | Yes |
| In-place | No (Standard Implementation) |
| Base Condition | Array length <= 1 |
| Main Functions | mergeSort() and merge() |

---
