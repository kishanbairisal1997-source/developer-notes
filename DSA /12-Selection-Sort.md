# Part 12: Selection Sort

## 1. What is Selection Sort?

Selection Sort is a simple comparison-based sorting algorithm that repeatedly finds the smallest element from the unsorted portion of an array and places it at the beginning.

It divides the array into two parts:

1. Sorted Portion: Elements that are already in their correct positions.
2. Unsorted Portion: Elements that still need to be sorted.

The algorithm selects the smallest element from the unsorted portion and swaps it with the first element of that portion.

This process continues until the entire array is sorted.

### Example

```javascript
let arr = [5, 3, 8, 4, 2];

// Sorted Array
[2, 3, 4, 5, 8]
```

## 2. How Does Selection Sort Work?

Selection Sort follows these steps:

1. Start from the first element.
2. Assume the current element is the smallest.
3. Compare it with all remaining elements.
4. Find the actual smallest element.
5. Swap the smallest element with the current element.
6. Move to the next position.
7. Repeat until the array is sorted.

## 3. Understanding Selection Sort Visually

Consider the following array:

```javascript
let arr = [5, 3, 8, 4, 2];
```

We want to sort this array in ascending order.

### Initial Array

```text
[5, 3, 8, 4, 2]
```

### Pass 1

Find the smallest element from the entire array.

```text
[5, 3, 8, 4, 2]
             |
         Smallest = 2
```

Swap `2` with `5`.

```text
[2, 3, 8, 4, 5]
```

Now `2` is in its correct position.

### Pass 2

Find the smallest element from the remaining unsorted portion.

```text
[2 | 3, 8, 4, 5]
      |
  Smallest = 3
```

The smallest element is already in its correct position.

```text
[2, 3, 8, 4, 5]
```

### Pass 3

Find the smallest element from the remaining unsorted portion.

```text
[2, 3 | 8, 4, 5]
             |
         Smallest = 4
```

Swap `4` with `8`.

```text
[2, 3, 4, 8, 5]
```

### Pass 4

Find the smallest element from the remaining unsorted portion.

```text
[2, 3, 4 | 8, 5]
             |
         Smallest = 5
```

Swap `5` with `8`.

```text
[2, 3, 4, 5, 8]
```

### Final Sorted Array

```javascript
[2, 3, 4, 5, 8]
```

## 4. Selection Sort Implementation in JavaScript

### Basic Implementation

```javascript
function selectionSort(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        let minIndex = i;

        for (let j = i + 1; j < n; j++) {

            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        // Swap smallest element with current element
        [arr[i], arr[minIndex]] = [arr[minIndex], arr[i]];
    }

    return arr;
}

let numbers = [5, 3, 8, 4, 2];

console.log(selectionSort(numbers));

// Output: [2, 3, 4, 5, 8]
```

### Explanation

- `n = arr.length`: Gets the total number of elements.
- Outer loop: Selects the current position.
- `minIndex = i`: Assumes the current element is the smallest.
- Inner loop: Searches for the smallest element in the remaining array.
- `arr[j] < arr[minIndex]`: Checks whether a smaller element exists.
- `minIndex = j`: Updates the index of the smallest element.
- Swap: Places the smallest element at the current position.
- `return arr`: Returns the sorted array.

## 5. Optimized Selection Sort

We can avoid unnecessary swaps by checking whether the minimum element is already at the current position.

### Implementation

```javascript
function selectionSort(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        let minIndex = i;

        for (let j = i + 1; j < n; j++) {

            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        // Swap only when required
        if (minIndex !== i) {
            [arr[i], arr[minIndex]] = [arr[minIndex], arr[i]];
        }
    }

    return arr;
}

console.log(selectionSort([5, 3, 8, 4, 2]));

// Output: [2, 3, 4, 5, 8]
```

### Why Is This Optimization Useful?

Selection Sort performs a fixed number of comparisons regardless of whether the array is already sorted.

However, checking `minIndex !== i` avoids unnecessary swaps.

Important: This optimization reduces swaps but does not improve the overall time complexity.

## 6. Selection Sort in Descending Order

To sort an array in descending order, find the largest element instead of the smallest element.

Change the comparison condition:

```javascript
arr[j] > arr[maxIndex]
```

### Implementation

```javascript
function selectionSortDescending(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        let maxIndex = i;

        for (let j = i + 1; j < n; j++) {

            if (arr[j] > arr[maxIndex]) {
                maxIndex = j;
            }
        }

        [arr[i], arr[maxIndex]] = [arr[maxIndex], arr[i]];
    }

    return arr;
}

console.log(selectionSortDescending([5, 3, 8, 4, 2]));

// Output: [8, 5, 4, 3, 2]
```

## 7. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n²) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

### Space Complexity

```text
O(1)
```

### Explanation

**Best Case: O(n²)**

Even if the array is already sorted, Selection Sort still compares every remaining element to find the minimum.

**Average Case: O(n²)**

The algorithm performs approximately the same number of comparisons regardless of the initial arrangement.

**Worst Case: O(n²)**

The algorithm performs all required comparisons and may also perform swaps.

**Space Complexity: O(1)**

Selection Sort sorts the original array without creating another array.

### Number of Comparisons

For an array containing `n` elements:

```text
Total Comparisons = n(n - 1) / 2
```

Example:

For an array of 5 elements:

```text
Comparisons = 5(5 - 1) / 2

Comparisons = 5 × 4 / 2

Comparisons = 10
```

## 8. Important Characteristics of Selection Sort

| Property | Selection Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Sorting Technique | Selection and Swapping |
| In-place | Yes |
| Stable | No (Standard Implementation) |
| Adaptive | No |
| Best Time | O(n²) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space Complexity | O(1) |
| Maximum Swaps | n - 1 |

## 9. Bubble Sort vs Selection Sort

Both algorithms are simple comparison-based sorting algorithms, but their working mechanisms are different.

| Feature | Bubble Sort | Selection Sort |
|---|---|---|
| Technique | Adjacent Swapping | Minimum Selection |
| Best Time | O(n) Optimized | O(n²) |
| Average Time | O(n²) | O(n²) |
| Worst Time | O(n²) | O(n²) |
| Space | O(1) | O(1) |
| Stable | Yes | No |
| In-place | Yes | Yes |
| Swaps | Can be many | At most n - 1 |

### Key Difference

**Bubble Sort:**
Repeatedly compares adjacent elements and swaps them when they are in the wrong order.

**Selection Sort:**
Finds the smallest element from the unsorted portion and places it in the correct position.

## 10. Selection Sort Interview Questions

### Q1. What is Selection Sort?

Selection Sort is a comparison-based sorting algorithm that repeatedly finds the smallest element from the unsorted portion and places it at the beginning.

### Q2. What is the time complexity of Selection Sort?

Best, average, and worst-case time complexity is O(n²).

### Q3. What is the space complexity of Selection Sort?

O(1), because it sorts the original array without requiring additional arrays.

### Q4. Is Selection Sort stable?

No. The standard Selection Sort implementation is not stable because swapping non-adjacent elements can change the relative order of equal elements.

### Q5. Is Selection Sort an in-place algorithm?

Yes. It uses only a constant amount of additional memory.

### Q6. Why is Selection Sort better than Bubble Sort in terms of swaps?

Selection Sort performs at most n - 1 swaps, while Bubble Sort can perform O(n²) swaps in the worst case.

### Q7. Does Selection Sort work on an already sorted array efficiently?

No. It still performs O(n²) comparisons even when the array is already sorted.

### Q8. How many comparisons are required for 5 elements?

Using the formula:

n(n - 1) / 2

5 × 4 / 2 = 10 comparisons.

### Q9. Can Selection Sort sort an array in descending order?

Yes. Find the maximum element instead of the minimum element during each pass.

### Q10. When should we use Selection Sort?

It can be useful for learning sorting fundamentals and in situations where minimizing the number of writes or swaps is important. It is generally not suitable for large datasets.

## 11. Practice Problems

Try solving these problems without looking at the implementation.

1. Sort an array in ascending order using Selection Sort.
2. Sort an array in descending order.
3. Find the smallest element in an array.
4. Find the largest element in an array.
5. Count the total number of swaps.
6. Count the total number of comparisons.
7. Implement Selection Sort without using a temporary variable.
8. Sort an array containing duplicate values.
9. Sort an array containing negative and positive numbers.
10. Find the second smallest element in an array.

## 12. Key Takeaways

- Selection Sort repeatedly finds the smallest element.
- It divides the array into sorted and unsorted portions.
- Each pass places one element in its correct position.
- Its best, average, and worst-case time complexity is O(n²).
- Its space complexity is O(1).
- It is an in-place sorting algorithm.
- Standard Selection Sort is not stable.
- It performs at most n - 1 swaps.
- It is generally inefficient for large datasets.

## 13. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Selection Sort |
| Technique | Find Minimum and Swap |
| Best Time | O(n²) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | No (Standard Version) |
| In-place | Yes |
| Maximum Passes | n - 1 |
| Maximum Swaps | n - 1 |

---

