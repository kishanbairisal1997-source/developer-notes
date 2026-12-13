# Part 11: Bubble Sort

## 1. What is Bubble Sort?

Bubble Sort is a simple comparison-based sorting algorithm that repeatedly compares two adjacent elements and swaps them if they are in the wrong order.

It continues until the entire array is sorted.

The largest element gradually moves (bubbles) to the end of the array during each pass.

### Example

```javascript
let arr = [5, 3, 8, 4, 2];

// Sorted Array
[2, 3, 4, 5, 8]
```

## 2. How Does Bubble Sort Work?

Bubble Sort follows these steps:

1. Compare the first two adjacent elements.
2. If the first element is greater than the second, swap them.
3. Move to the next pair of adjacent elements.
4. Repeat until the end of the array.
5. Repeat the process until the array is sorted.

## 3. Understanding Bubble Sort Visually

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

Compare adjacent elements:

```text
[5, 3, 8, 4, 2]
  |  |
  Swap

[3, 5, 8, 4, 2]
```

Next comparison:

```text
[3, 5, 8, 4, 2]
     |  |
   No Swap
```

Next comparison:

```text
[3, 5, 8, 4, 2]
        |  |
        Swap

[3, 5, 4, 8, 2]
```

Next comparison:

```text
[3, 5, 4, 8, 2]
           |  |
           Swap

[3, 5, 4, 2, 8]
```

After Pass 1:

```text
[3, 5, 4, 2, 8]
```

The largest element `8` reaches its correct position.

### Pass 2

```text
[3, 5, 4, 2, 8]

[3, 4, 5, 2, 8]

[3, 4, 2, 5, 8]
```

After Pass 2:

```text
[3, 4, 2, 5, 8]
```

### Pass 3

```text
[3, 4, 2, 5, 8]

[3, 2, 4, 5, 8]
```

After Pass 3:

```text
[3, 2, 4, 5, 8]
```

### Pass 4

```text
[3, 2, 4, 5, 8]

[2, 3, 4, 5, 8]
```

### Final Sorted Array

```javascript
[2, 3, 4, 5, 8]
```

## 4. Bubble Sort Implementation in JavaScript

### Basic Implementation

```javascript
function bubbleSort(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        for (let j = 0; j < n - i - 1; j++) {

            if (arr[j] > arr[j + 1]) {

                // Swap elements
                let temp = arr[j];

                arr[j] = arr[j + 1];

                arr[j + 1] = temp;
            }
        }
    }

    return arr;
}

let numbers = [5, 3, 8, 4, 2];

console.log(bubbleSort(numbers));

// Output: [2, 3, 4, 5, 8]
```

### Explanation

- `n = arr.length`: Gets the total number of elements.
- Outer loop: Controls the number of passes.
- Inner loop: Compares adjacent elements.
- `arr[j] > arr[j + 1]`: Checks whether swapping is required.
- `temp`: Temporarily stores an element during swapping.
- `return arr`: Returns the sorted array.

## 5. Optimized Bubble Sort

We can optimize Bubble Sort using a `swapped` variable.

If no swapping happens during a complete pass, the array is already sorted.

Therefore, we can stop the algorithm early.

### Optimized Implementation

```javascript
function bubbleSort(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        let swapped = false;

        for (let j = 0; j < n - i - 1; j++) {

            if (arr[j] > arr[j + 1]) {

                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];

                swapped = true;
            }
        }

        // Stop if no swapping occurred
        if (!swapped) {
            break;
        }
    }

    return arr;
}

console.log(bubbleSort([1, 2, 3, 4, 5]));

// Output: [1, 2, 3, 4, 5]
```

### Why Is Optimization Important?

Consider an already sorted array:

```javascript
let arr = [1, 2, 3, 4, 5];
```

During the first pass, no elements need to be swapped.

The `swapped` variable remains `false`, so the algorithm stops immediately.

This improves the best-case time complexity from O(n²) to O(n).

## 6. Bubble Sort in Descending Order

To sort an array in descending order, simply reverse the comparison condition.

### Implementation

```javascript
function bubbleSortDescending(arr) {
    let n = arr.length;

    for (let i = 0; i < n - 1; i++) {

        for (let j = 0; j < n - i - 1; j++) {

            if (arr[j] < arr[j + 1]) {

                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
            }
        }
    }

    return arr;
}

console.log(bubbleSortDescending([5, 3, 8, 4, 2]));

// Output: [8, 5, 4, 3, 2]
```

## 7. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case (Optimized) | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

### Space Complexity

```text
O(1)
```

### Explanation

**Best Case: O(n)**

The array is already sorted. Only one pass is required in optimized Bubble Sort.

**Average Case: O(n²)**

Elements require multiple comparisons and swaps.

**Worst Case: O(n²)**

The array is sorted in reverse order, requiring the maximum number of comparisons and swaps.

**Space Complexity: O(1)**

Bubble Sort sorts elements in the original array without creating another array.

## 8. Important Characteristics of Bubble Sort

| Property | Bubble Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Sorting Technique | Adjacent Swapping |
| In-place | Yes |
| Stable | Yes |
| Adaptive | Yes (Optimized Version) |
| Best Time | O(n) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space Complexity | O(1) |

## 9. Bubble Sort vs JavaScript sort()

JavaScript provides a built-in `sort()` method.

### Example

```javascript
let numbers = [5, 3, 8, 4, 2];

numbers.sort((a, b) => a - b);

console.log(numbers);

// Output: [2, 3, 4, 5, 8]
```

### Important Points

- Bubble Sort helps understand sorting fundamentals.
- JavaScript `sort()` is generally preferred in real-world applications.
- Bubble Sort is mainly useful for learning sorting algorithms and interview fundamentals.
- Always provide a numeric comparator when sorting numbers with JavaScript `sort()`.

## 10. Bubble Sort Interview Questions

### Q1. What is Bubble Sort?

Bubble Sort is a comparison-based sorting algorithm that repeatedly compares adjacent elements and swaps them when they are in the wrong order.

### Q2. Why is it called Bubble Sort?

Because larger elements gradually move toward the end of the array, similar to bubbles rising to the surface.

### Q3. What is the worst-case time complexity?

O(n²).

### Q4. What is the best-case time complexity of optimized Bubble Sort?

O(n), when the array is already sorted.

### Q5. Is Bubble Sort an in-place algorithm?

Yes. It sorts elements within the original array without requiring additional arrays.

### Q6. Is Bubble Sort stable?

Yes. Equal elements maintain their relative order because only strictly greater adjacent elements are swapped.

### Q7. What is the purpose of the swapped variable?

It detects whether any swapping occurred during a pass. If no swapping occurs, the algorithm stops early.

### Q8. How many passes are required in Bubble Sort?

At most `n - 1` passes are required to sort an array containing `n` elements.

### Q9. Can Bubble Sort work in descending order?

Yes. Change the comparison condition from:

```javascript
arr[j] > arr[j + 1]
```

To:

```javascript
arr[j] < arr[j + 1]
```

### Q10. Is Bubble Sort suitable for large datasets?

Generally, no. Its O(n²) average and worst-case time complexity makes it inefficient for large datasets.

## 11. Practice Problems

Try solving these problems without looking at the implementation.

1. Sort an array in ascending order using Bubble Sort.
2. Sort an array in descending order.
3. Count the total number of swaps.
4. Count the total number of comparisons.
5. Implement optimized Bubble Sort.
6. Check whether an array is already sorted.
7. Sort an array containing duplicate values.
8. Find the number of passes required to sort an array.
9. Implement Bubble Sort without using a temporary variable.
10. Sort an array of negative and positive numbers.

## 12. Key Takeaways

- Bubble Sort compares adjacent elements.
- Swapping happens when elements are in the wrong order.
- Each pass moves the largest unsorted element to its correct position.
- Basic Bubble Sort has O(n²) best-case time complexity.
- Optimized Bubble Sort improves the best case to O(n).
- Bubble Sort is an in-place sorting algorithm.
- Bubble Sort is a stable sorting algorithm.
- It is useful for understanding sorting fundamentals.

## 13. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Bubble Sort |
| Technique | Compare and Swap |
| Best Time | O(n) Optimized |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | Yes |
| In-place | Yes |
| Maximum Passes | n - 1 |

