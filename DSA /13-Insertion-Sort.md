
# Part 13: Insertion Sort

## 1. What is Insertion Sort?

Insertion Sort is a simple comparison-based sorting algorithm that builds a sorted array one element at a time.

It takes each element from the unsorted portion and inserts it into its correct position in the sorted portion.

Insertion Sort works similarly to how we arrange playing cards in our hands.

### Example

```javascript
let arr = [5, 3, 8, 4, 2];

// Sorted Array
[2, 3, 4, 5, 8]
```

## 2. How Does Insertion Sort Work?

Insertion Sort follows these steps:

1. Assume the first element is already sorted.
2. Pick the next element from the unsorted portion.
3. Compare it with the elements in the sorted portion.
4. Shift larger elements one position to the right.
5. Insert the selected element into its correct position.
6. Repeat until all elements are sorted.

## 3. Understanding Insertion Sort Visually

Consider the following array:

```javascript
let arr = [5, 3, 8, 4, 2];
```

We want to sort this array in ascending order.

### Initial Array

```text
[5, 3, 8, 4, 2]
```

Initially, the first element `5` is considered sorted.

```text
Sorted:   [5]
Unsorted: [3, 8, 4, 2]
```

### Pass 1

Pick the element `3`.

Compare `3` with `5`.

Since `3` is smaller than `5`, shift `5` to the right and insert `3`.

```text
Before: [5, 3, 8, 4, 2]

After:  [3, 5, 8, 4, 2]
```

### Pass 2

Pick the element `8`.

Compare `8` with `5`.

Since `8` is greater than `5`, it is already in the correct position.

```text
[3, 5, 8, 4, 2]
```

### Pass 3

Pick the element `4`.

Compare `4` with `8`.

Since `4` is smaller than `8`, shift `8` to the right.

Compare `4` with `5`.

Since `4` is smaller than `5`, shift `5` to the right.

Compare `4` with `3`.

Since `4` is greater than `3`, insert `4` after `3`.

```text
Before: [3, 5, 8, 4, 2]

After:  [3, 4, 5, 8, 2]
```

### Pass 4

Pick the element `2`.

Compare `2` with `8`, `5`, `4`, and `3`.

All these elements are greater than `2`, so shift them to the right.

Insert `2` at the beginning.

```text
Before: [3, 4, 5, 8, 2]

After:  [2, 3, 4, 5, 8]
```

### Final Sorted Array

```javascript
[2, 3, 4, 5, 8]
```

## 4. Insertion Sort Implementation in JavaScript

### Basic Implementation

```javascript
function insertionSort(arr) {
    let n = arr.length;

    for (let i = 1; i < n; i++) {

        let current = arr[i];

        let j = i - 1;

        while (j >= 0 && arr[j] > current) {

            arr[j + 1] = arr[j];

            j--;
        }

        arr[j + 1] = current;
    }

    return arr;
}

let numbers = [5, 3, 8, 4, 2];

console.log(insertionSort(numbers));

// Output: [2, 3, 4, 5, 8]
```

### Explanation

- `n = arr.length`: Gets the total number of elements.
- Outer loop: Starts from the second element.
- `current = arr[i]`: Stores the element that needs to be inserted.
- `j = i - 1`: Starts comparing with the previous element.
- `while`: Continues shifting elements while they are greater than the current element.
- `arr[j + 1] = arr[j]`: Shifts the larger element one position to the right.
- `j--`: Moves backward through the sorted portion.
- `arr[j + 1] = current`: Inserts the current element into its correct position.
- `return arr`: Returns the sorted array.

## 5. Understanding the While Loop

The most important part of Insertion Sort is the while loop.

```javascript
while (j >= 0 && arr[j] > current) {

    arr[j + 1] = arr[j];

    j--;
}
```

Let's understand each condition.

### Condition 1: j >= 0

Ensures that we do not access an invalid array index.

### Condition 2: arr[j] > current

Checks whether the previous element is greater than the current element.

If true, shift the previous element one position to the right.

### Insertion

```javascript
arr[j + 1] = current;
```

After shifting all larger elements, insert the current element into its correct position.

## 6. Insertion Sort in Descending Order

To sort an array in descending order, change the comparison condition.

Ascending:

```javascript
arr[j] > current
```

Descending:

```javascript
arr[j] < current
```

### Implementation

```javascript
function insertionSortDescending(arr) {
    let n = arr.length;

    for (let i = 1; i < n; i++) {

        let current = arr[i];

        let j = i - 1;

        while (j >= 0 && arr[j] < current) {

            arr[j + 1] = arr[j];

            j--;
        }

        arr[j + 1] = current;
    }

    return arr;
}

console.log(insertionSortDescending([5, 3, 8, 4, 2]));

// Output: [8, 5, 4, 3, 2]
```

## 7. Optimized Insertion Sort

Insertion Sort is naturally adaptive.

It performs efficiently when the array is already sorted or nearly sorted.

For an already sorted array, the inner while loop does not perform any shifting.

### Example

```javascript
let arr = [1, 2, 3, 4, 5];
```

The algorithm only checks each element once against the previous element.

No shifting is required.

The best-case time complexity is O(n).

Note: Standard Insertion Sort already has this optimized best-case behavior. No additional swapped variable is required.

## 8. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

### Space Complexity

```text
O(1)
```

### Explanation

**Best Case: O(n)**

The array is already sorted. Only one comparison is needed for each element.

**Average Case: O(n²)**

Elements may need to be shifted multiple times to reach their correct positions.

**Worst Case: O(n²)**

The array is sorted in reverse order. Each new element may need to be moved to the beginning.

**Space Complexity: O(1)**

Insertion Sort works directly on the original array using a constant amount of extra memory.

## 9. Important Characteristics of Insertion Sort

| Property | Insertion Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Sorting Technique | Shifting and Inserting |
| In-place | Yes |
| Stable | Yes |
| Adaptive | Yes |
| Best Time | O(n) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space Complexity | O(1) |

## 10. Bubble Sort vs Selection Sort vs Insertion Sort

All three are basic comparison-based sorting algorithms, but their approaches are different.

| Feature | Bubble Sort | Selection Sort | Insertion Sort |
|---|---|---|---|
| Technique | Adjacent Swapping | Minimum Selection | Shifting and Inserting |
| Best Time | O(n) Optimized | O(n²) | O(n) |
| Average Time | O(n²) | O(n²) | O(n²) |
| Worst Time | O(n²) | O(n²) | O(n²) |
| Space | O(1) | O(1) | O(1) |
| Stable | Yes | No (Standard) | Yes |
| In-place | Yes | Yes | Yes |
| Adaptive | Yes (Optimized) | No | Yes |

### Key Differences

**Bubble Sort:**

Repeatedly compares adjacent elements and swaps them when they are in the wrong order.

**Selection Sort:**

Finds the smallest element from the unsorted portion and places it at the beginning.

**Insertion Sort:**

Takes an element from the unsorted portion and inserts it into its correct position in the sorted portion.

### Which One Is Better?

- Bubble Sort: Useful for understanding adjacent comparisons and swapping.
- Selection Sort: Useful when minimizing the number of swaps is important.
- Insertion Sort: Performs well with small or nearly sorted arrays.

## 11. When Should We Use Insertion Sort?

Insertion Sort is useful in the following situations:

1. Small datasets.
2. Nearly sorted arrays.
3. When a simple implementation is required.
4. When an in-place stable sorting algorithm is needed.
5. When elements arrive one at a time and need to be inserted into an already sorted collection.

It is generally not suitable for large, randomly ordered datasets because of its O(n²) average and worst-case time complexity.

## 12. Insertion Sort Interview Questions

### Q1. What is Insertion Sort?

Insertion Sort is a comparison-based sorting algorithm that builds a sorted portion by inserting each new element into its correct position.

### Q2. What is the best-case time complexity?

O(n), when the array is already sorted.

### Q3. What is the worst-case time complexity?

O(n²), when the array is sorted in reverse order.

### Q4. What is the space complexity?

O(1), because it sorts the original array using constant extra memory.

### Q5. Is Insertion Sort stable?

Yes. Equal elements maintain their relative order because the algorithm shifts only elements strictly greater than the current element.

### Q6. Is Insertion Sort an in-place algorithm?

Yes. It sorts elements within the original array.

### Q7. Why is Insertion Sort efficient for nearly sorted arrays?

Because fewer elements need to be shifted, reducing the number of operations.

### Q8. What is the role of the current variable?

It temporarily stores the element that needs to be inserted into its correct position.

### Q9. Why does the outer loop start from index 1?

Because the first element is considered a sorted portion containing one element.

### Q10. What is the difference between Bubble Sort and Insertion Sort?

Bubble Sort repeatedly compares and swaps adjacent elements, whereas Insertion Sort shifts larger elements and inserts the current element into its correct position.

### Q11. Is Insertion Sort adaptive?

Yes. Its performance improves when the input array is already sorted or nearly sorted.

### Q12. Can Insertion Sort work in descending order?

Yes. Change the comparison condition from `arr[j] > current` to `arr[j] < current`.

## 13. Practice Problems

Try solving these problems without looking at the implementation.

1. Sort an array in ascending order using Insertion Sort.
2. Sort an array in descending order.
3. Sort an already sorted array.
4. Sort an array containing duplicate values.
5. Sort an array containing negative and positive numbers.
6. Count the total number of shifts.
7. Count the total number of comparisons.
8. Find the correct insertion position of an element.
9. Implement Insertion Sort without using the built-in sort() method.
10. Compare the performance of Bubble Sort, Selection Sort, and Insertion Sort.

## 14. Key Takeaways

- Insertion Sort builds a sorted portion one element at a time.
- It starts with the second element because the first element is considered sorted.
- It shifts larger elements to the right.
- It inserts the current element into its correct position.
- Its best-case time complexity is O(n).
- Its average and worst-case time complexity is O(n²).
- Its space complexity is O(1).
- It is an in-place and stable sorting algorithm.
- It performs well on small and nearly sorted arrays.

## 15. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Insertion Sort |
| Technique | Shifting and Inserting |
| Best Time | O(n) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | Yes |
| In-place | Yes |
| Adaptive | Yes |
| Starting Index | 1 |

---
