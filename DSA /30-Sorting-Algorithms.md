
# Part 30 – Sorting Algorithms in JavaScript

## 1. What is Sorting?

Sorting is the process of arranging data in a specific order.

Most commonly, we sort elements in:

1. Ascending Order.
2. Descending Order.

### Example: Ascending Order

```javascript
const numbers = [50, 10, 40, 20, 30];

// Output:
// [10, 20, 30, 40, 50]
```

### Example: Descending Order

```javascript
const numbers = [50, 10, 40, 20, 30];

// Output:
// [50, 40, 30, 20, 10]
```

### Why is Sorting Important?

- Makes searching easier.
- Helps organize large datasets.
- Improves data presentation.
- Helps solve many DSA problems.
- Is used in databases and real-world applications.
- Is useful in ranking, scheduling, and data analysis.

---

## 2. Types of Sorting Algorithms

There are several sorting algorithms used in computer science.

### Basic Sorting Algorithms

1. Bubble Sort.
2. Selection Sort.
3. Insertion Sort.

### Advanced Sorting Algorithms

4. Merge Sort.
5. Quick Sort.
6. Heap Sort.
7. Counting Sort.
8. Radix Sort.
9. Bucket Sort.

Each algorithm has different performance characteristics.

---

## 3. Bubble Sort

### What is Bubble Sort?

Bubble Sort is a simple sorting algorithm that repeatedly compares adjacent elements and swaps them if they are in the wrong order.

After every complete pass, the largest unsorted element moves to its correct position at the end.

### Example

```javascript
const numbers = [5, 3, 8, 4, 2];
```

Our goal is to sort the array in ascending order.

### Pass 1

Compare adjacent elements:

```text
[5, 3, 8, 4, 2]

5 > 3 → Swap

[3, 5, 8, 4, 2]

5 < 8 → No Swap

[3, 5, 8, 4, 2]

8 > 4 → Swap

[3, 5, 4, 8, 2]

8 > 2 → Swap

[3, 5, 4, 2, 8]
```

Largest element 8 reaches the last position.

### Pass 2

```text
[3, 5, 4, 2, 8]

3 < 5 → No Swap

5 > 4 → Swap

[3, 4, 5, 2, 8]

5 > 2 → Swap

[3, 4, 2, 5, 8]
```

### Pass 3

```text
[3, 4, 2, 5, 8]

3 < 4 → No Swap

4 > 2 → Swap

[3, 2, 4, 5, 8]
```

### Pass 4

```text
[3, 2, 4, 5, 8]

3 > 2 → Swap

[2, 3, 4, 5, 8]
```

Final Output:

```text
[2, 3, 4, 5, 8]
```

### Bubble Sort Implementation

```javascript
function bubbleSort(arr) {
    const n = arr.length;

    for (let i = 0; i < n - 1; i++) {
        for (let j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                const temp = arr[j];

                arr[j] = arr[j + 1];

                arr[j + 1] = temp;
            }
        }
    }

    return arr;
}

console.log(bubbleSort([5, 3, 8, 4, 2]));

// [2, 3, 4, 5, 8]
```

### Optimized Bubble Sort

We can improve Bubble Sort by checking whether any swap happened during a pass.

If no swap happens, the array is already sorted, so we can stop early.

```javascript
function bubbleSort(arr) {
    const n = arr.length;

    for (let i = 0; i < n - 1; i++) {
        let swapped = false;

        for (let j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];

                swapped = true;
            }
        }

        if (!swapped) {
            break;
        }
    }

    return arr;
}

console.log(bubbleSort([5, 3, 8, 4, 2]));
// [2, 3, 4, 5, 8]

console.log(bubbleSort([1, 2, 3, 4, 5]));
// [1, 2, 3, 4, 5]
```

### Bubble Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case (Optimized) | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

**Space Complexity:** O(1).

### Characteristics

- Stable sorting algorithm.
- In-place sorting algorithm.
- Easy to understand.
- Inefficient for large datasets.

---

## 4. Selection Sort

### What is Selection Sort?

Selection Sort repeatedly finds the smallest element from the unsorted portion of an array and places it at the beginning.

It divides the array into:

1. Sorted Portion.
2. Unsorted Portion.

### Example

```javascript
const numbers = [64, 25, 12, 22, 11];
```

### Pass 1

Find the smallest element.

```text
[64, 25, 12, 22, 11]

Minimum = 11
```

Swap 11 with the first element.

```text
[11, 25, 12, 22, 64]
```

### Pass 2

Find the smallest element in the remaining array.

```text
[25, 12, 22, 64]

Minimum = 12
```

Swap 12 with 25.

```text
[11, 12, 25, 22, 64]
```

### Pass 3

```text
[25, 22, 64]

Minimum = 22
```

Swap:

```text
[11, 12, 22, 25, 64]
```

### Final Output

```text
[11, 12, 22, 25, 64]
```

### Selection Sort Implementation

```javascript
function selectionSort(arr) {
    const n = arr.length;

    for (let i = 0; i < n - 1; i++) {
        let minIndex = i;

        for (let j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        if (minIndex !== i) {
            [arr[i], arr[minIndex]] = [arr[minIndex], arr[i]];
        }
    }

    return arr;
}

console.log(selectionSort([64, 25, 12, 22, 11]));

// [11, 12, 22, 25, 64]
```

### Explanation

1. Assume the current index contains the minimum value.
2. Search the remaining unsorted elements.
3. Find the actual minimum element.
4. Swap it with the first element of the unsorted portion.
5. Repeat until the array is sorted.

### Selection Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n²) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

**Space Complexity:** O(1).

### Characteristics

- Generally unstable.
- In-place sorting algorithm.
- Performs relatively few swaps.
- Not efficient for large datasets.

---

## 5. Insertion Sort

### What is Insertion Sort?

Insertion Sort builds a sorted portion of an array one element at a time.

It takes each new element and inserts it into its correct position among the previously sorted elements.

It works similarly to arranging playing cards in your hand.

### Example

```javascript
const numbers = [5, 3, 4, 1, 2];
```

### Pass 1

First element is considered sorted.

```text
[5, 3, 4, 1, 2]
```

### Pass 2

Take 3 and compare it with 5.

```text
3 < 5
```

Move 5 right and insert 3.

```text
[3, 5, 4, 1, 2]
```

### Pass 3

Take 4.

Compare with 5 and move 5 right.

```text
[3, 4, 5, 1, 2]
```

### Pass 4

Take 1.

Move 5, 4, and 3 right.

```text
[1, 3, 4, 5, 2]
```

### Pass 5

Take 2.

Move 5, 4, and 3 right.

```text
[1, 2, 3, 4, 5]
```

### Insertion Sort Implementation

```javascript
function insertionSort(arr) {
    for (let i = 1; i < arr.length; i++) {
        const current = arr[i];

        let j = i - 1;

        while (j >= 0 && arr[j] > current) {
            arr[j + 1] = arr[j];

            j--;
        }

        arr[j + 1] = current;
    }

    return arr;
}

console.log(insertionSort([5, 3, 4, 1, 2]));

// [1, 2, 3, 4, 5]
```

### Explanation

1. Start from index 1.
2. Store the current element.
3. Compare it with elements on the left.
4. Move larger elements one position to the right.
5. Insert the current element into its correct position.
6. Repeat until the array is sorted.

### Insertion Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

**Space Complexity:** O(1).

### Characteristics

- Stable sorting algorithm.
- In-place sorting algorithm.
- Efficient for small arrays.
- Performs well on nearly sorted arrays.

---

## 6. Merge Sort

### What is Merge Sort?

Merge Sort is an efficient sorting algorithm based on the Divide and Conquer technique.

It divides an array into smaller subarrays, sorts them individually, and then merges them into a sorted array.

### Divide and Conquer

It works in three steps:

1. Divide the array into smaller parts.
2. Conquer by sorting the smaller parts.
3. Combine the sorted parts.

### Example

```javascript
const numbers = [8, 4, 5, 2, 9, 1];
```

### Step 1: Divide

```text
[8, 4, 5, 2, 9, 1]

       /       \

[8, 4, 5]    [2, 9, 1]

    /   \        /   \

 [8]  [4, 5]  [2]  [9, 1]

      /  \          /  \

    [4]  [5]      [9]  [1]
```

Continue dividing until each subarray contains one element.

### Step 2: Merge

Merge smaller arrays in sorted order.

```text
[4] + [5] = [4, 5]

[9] + [1] = [1, 9]
```

Continue merging.

```text
[8] + [4, 5] = [4, 5, 8]

[2] + [1, 9] = [1, 2, 9]
```

### Step 3: Final Merge

```text
[4, 5, 8] + [1, 2, 9]

[1, 2, 4, 5, 8, 9]
```

### Merge Sort Implementation

```javascript
function mergeSort(arr) {
    if (arr.length <= 1) {
        return arr;
    }

    const mid = Math.floor(arr.length / 2);

    const left = mergeSort(arr.slice(0, mid));

    const right = mergeSort(arr.slice(mid));

    return merge(left, right);
}

function merge(left, right) {
    const result = [];

    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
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

console.log(mergeSort([8, 4, 5, 2, 9, 1]));

// [1, 2, 4, 5, 8, 9]
```

### Explanation

**mergeSort():**

- Divides the array into two halves.
- Recursively sorts the left half.
- Recursively sorts the right half.
- Calls merge() to combine both sorted halves.

**merge():**

- Compares elements from both arrays.
- Adds the smaller element to the result.
- Adds any remaining elements.
- Returns the merged sorted array.

### Merge Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

**Auxiliary Space Complexity:** O(n), excluding recursive call stack overhead.

The recursive call stack uses O(log n) additional space.

### Characteristics

- Stable sorting algorithm.
- Not in-place in this implementation.
- Efficient for large datasets.
- Uses Divide and Conquer.

---

## 7. Quick Sort

### What is Quick Sort?

Quick Sort is a Divide and Conquer sorting algorithm.

It selects an element called a Pivot and partitions the array around that pivot.

Elements smaller than the pivot go to the left, and larger elements go to the right.

The process is repeated recursively.

### Example

```javascript
const numbers = [8, 3, 1, 7, 0, 10, 2];
```

Choose the last element as the pivot.

```text
Pivot = 2
```

Partition the array:

```text
[1, 0] [2] [8, 3, 7, 10]
```

Now sort the left and right portions recursively.

Final Output:

```text
[0, 1, 2, 3, 7, 8, 10]
```

### Quick Sort Implementation

This implementation uses the Lomuto partition scheme.

```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
    if (low < high) {
        const pivotIndex = partition(arr, low, high);

        quickSort(arr, low, pivotIndex - 1);

        quickSort(arr, pivotIndex + 1, high);
    }

    return arr;
}

function partition(arr, low, high) {
    const pivot = arr[high];

    let i = low - 1;

    for (let j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;

            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }

    [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];

    return i + 1;
}

console.log(quickSort([8, 3, 1, 7, 0, 10, 2]));

// [0, 1, 2, 3, 7, 8, 10]
```

### Explanation

**quickSort():**

1. Checks whether the current range contains more than one element.
2. Partitions the range around a pivot.
3. Recursively sorts the left partition.
4. Recursively sorts the right partition.

**partition():**

1. Selects the last element as the pivot.
2. Moves elements smaller than or equal to the pivot to the left.
3. Places the pivot in its correct sorted position.
4. Returns the pivot index.

### Quick Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n²) |

**Auxiliary Space Complexity:**

- Average: O(log n) recursive stack.
- Worst: O(n) recursive stack.

### Characteristics

- Generally unstable.
- Mostly in-place partitioning.
- Usually performs well in practice.
- Pivot selection affects performance.

**Important:** This implementation modifies the original array.

---

## 8. Heap Sort

### What is Heap Sort?

Heap Sort is a comparison-based sorting algorithm that uses a Binary Heap.

For ascending order, it generally uses a Max Heap.

A Max Heap is a complete binary tree where every parent node is greater than or equal to its children.

### Example

```text
Array:

[4, 10, 3, 5, 1]
```

Build a Max Heap:

```text
        10
       /  \
      5    3
     / \
    4   1
```

The largest element is at the root.

Swap it with the last element and reduce the heap size.

Repeat until all elements are sorted.

### Heap Sort Implementation

```javascript
function heapSort(arr) {
    const n = arr.length;

    function heapify(size, root) {
        let largest = root;

        const left = 2 * root + 1;

        const right = 2 * root + 2;

        if (left < size && arr[left] > arr[largest]) {
            largest = left;
        }

        if (right < size && arr[right] > arr[largest]) {
            largest = right;
        }

        if (largest !== root) {
            [arr[root], arr[largest]] = [arr[largest], arr[root]];

            heapify(size, largest);
        }
    }

    // Build Max Heap.
    for (let i = Math.floor(n / 2) - 1; i >= 0; i--) {
        heapify(n, i);
    }

    // Extract maximum elements.
    for (let i = n - 1; i > 0; i--) {
        [arr[0], arr[i]] = [arr[i], arr[0]];

        heapify(i, 0);
    }

    return arr;
}

console.log(heapSort([4, 10, 3, 5, 1]));

// [1, 3, 4, 5, 10]
```

### Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

**Auxiliary Space Complexity:** O(log n) for recursive heapify in this implementation.

An iterative heapify implementation can use O(1) auxiliary space.

### Characteristics

- Unstable sorting algorithm.
- In-place sorting algorithm.
- Guarantees O(n log n) worst-case time.
- Uses a Heap data structure.

---

## 9. Counting Sort

### What is Counting Sort?

Counting Sort is a non-comparison sorting algorithm.

Instead of comparing elements, it counts how many times each value appears.

It works well when the input contains integers within a reasonably small range.

### Example

```javascript
const numbers = [4, 2, 2, 8, 3, 3, 1];
```

Frequency Count:

```text
1 → 1 time
2 → 2 times
3 → 2 times
4 → 1 time
8 → 1 time
```

Sorted Output:

```text
[1, 2, 2, 3, 3, 4, 8]
```

### Counting Sort Implementation

```javascript
function countingSort(arr) {
    if (arr.length === 0) {
        return [];
    }

    const min = Math.min(...arr);

    const max = Math.max(...arr);

    const range = max - min + 1;

    const count = new Array(range).fill(0);

    for (const num of arr) {
        count[num - min]++;
    }

    const result = [];

    for (let i = 0; i < range; i++) {
        while (count[i] > 0) {
            result.push(i + min);

            count[i]--;
        }
    }

    return result;
}

console.log(countingSort([4, 2, 2, 8, 3, 3, 1]));

// [1, 2, 2, 3, 3, 4, 8]
```

### Complexity

Let:

- n = number of elements.
- k = range of integer values.

| Complexity | Value |
|---|---|
| Time | O(n + k) |
| Space | O(n + k) for this implementation |

### Characteristics

- Non-comparison sorting algorithm.
- Can be stable when implemented using cumulative counts and output placement.
- Efficient for small integer ranges.
- Not suitable for very large value ranges.

**Note:** This implementation supports integer values, including negative integers, but it assumes the value range is manageable.

---

## 10. Radix Sort

### What is Radix Sort?

Radix Sort is a non-comparison sorting algorithm that sorts numbers digit by digit.

It usually starts from the least significant digit and moves toward the most significant digit.

This is called Least Significant Digit (LSD) Radix Sort.

It uses a stable sorting technique for each digit position.

### Example

```javascript
const numbers = [170, 45, 75, 90, 802, 24, 2, 66];
```

### Pass 1: Sort by Units Digit

```text
170, 90, 802, 2, 24, 45, 75, 66
```

### Pass 2: Sort by Tens Digit

```text
802, 2, 24, 45, 66, 170, 75, 90
```

### Pass 3: Sort by Hundreds Digit

```text
2, 24, 45, 66, 75, 90, 170, 802
```

Final Output:

```text
[2, 24, 45, 66, 75, 90, 170, 802]
```

### Radix Sort Implementation

The following implementation supports non-negative integers.

```javascript
function countingSortByDigit(arr, place) {
    const output = new Array(arr.length);

    const count = new Array(10).fill(0);

    for (const num of arr) {
        const digit = Math.floor(num / place) % 10;

        count[digit]++;
    }

    for (let i = 1; i < 10; i++) {
        count[i] += count[i - 1];
    }

    for (let i = arr.length - 1; i >= 0; i--) {
        const digit = Math.floor(arr[i] / place) % 10;

        output[count[digit] - 1] = arr[i];

        count[digit]--;
    }

    return output;
}

function radixSort(arr) {
    if (arr.length === 0) {
        return [];
    }

    if (arr.some(num => !Number.isInteger(num) || num < 0)) {
        throw new Error("Only non-negative integers are supported.");
    }

    const result = [...arr];

    const max = Math.max(...result);

    for (let place = 1; Math.floor(max / place) > 0; place *= 10) {
        const sorted = countingSortByDigit(result, place);

        for (let i = 0; i < result.length; i++) {
            result[i] = sorted[i];
        }
    }

    return result;
}

console.log(
    radixSort([170, 45, 75, 90, 802, 24, 2, 66])
);

// [2, 24, 45, 66, 75, 90, 170, 802]
```

### Complexity

Let:

- n = number of elements.
- d = number of digit positions.
- b = digit base, usually 10.

| Complexity | Value |
|---|---|
| Time | O(d × (n + b)) |
| Space | O(n + b) |

### Characteristics

- Non-comparison sorting algorithm.
- Stable when each digit sort is stable.
- Useful for suitable integer datasets.
- Performance depends on the number of digits and digit base.

---

## 11. Bucket Sort

### What is Bucket Sort?

Bucket Sort distributes elements into multiple groups called buckets.

Each bucket is sorted individually, and then all buckets are combined.

It is useful when values are distributed reasonably uniformly over a known range.

### Example

```javascript
const numbers = [0.42, 0.32, 0.23, 0.52, 0.25, 0.47];
```

Create buckets based on value ranges.

```text
Bucket 0: [0.23, 0.25]
Bucket 1: [0.32]
Bucket 2: [0.42, 0.47]
Bucket 3: [0.52]
```

Sort each bucket and combine them.

Final Output:

```text
[0.23, 0.25, 0.32, 0.42, 0.47, 0.52]
```

### Bucket Sort Implementation

This example assumes all numbers are in the range [0, 1).

```javascript
function bucketSort(arr) {
    const n = arr.length;

    if (n === 0) {
        return [];
    }

    if (arr.some(num => num < 0 || num >= 1)) {
        throw new Error("Values must be in the range [0, 1).");
    }

    const buckets = Array.from(
        { length: n },
        () => []
    );

    for (const num of arr) {
        const index = Math.floor(num * n);

        buckets[index].push(num);
    }

    for (const bucket of buckets) {
        bucket.sort((a, b) => a - b);
    }

    return buckets.flat();
}

console.log(
    bucketSort([0.42, 0.32, 0.23, 0.52, 0.25, 0.47])
);

// [0.23, 0.25, 0.32, 0.42, 0.47, 0.52]
```

### Complexity

| Case | Time Complexity |
|---|---|
| Expected (Uniform Distribution) | O(n + k) under suitable assumptions |
| Worst Case | O(n²) with insertion-sorted buckets |

Here k is the number of buckets.

**Space Complexity:** O(n + k).

### Characteristics

- Non-comparison sorting approach.
- Performance depends on data distribution.
- Useful for uniformly distributed values.
- Not always efficient for unevenly distributed data.

---

## 12. JavaScript Built-in sort()

JavaScript provides a built-in `sort()` method for sorting arrays.

### Sorting Numbers in Ascending Order

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);

// [10, 20, 30, 40]
```

### Sorting Numbers in Descending Order

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => b - a);

console.log(numbers);

// [40, 30, 20, 10]
```

### Why Do We Need a Compare Function?

By default, `sort()` converts elements to strings and compares them by UTF-16 code units.

Example:

```javascript
const numbers = [1, 20, 3, 100, 5];

numbers.sort();

console.log(numbers);

// [1, 100, 20, 3, 5]
```

This happens because sorting is performed as string comparison.

Use a numeric compare function when sorting numbers.

```javascript
numbers.sort((a, b) => a - b);
```

### Sorting Strings

```javascript
const names = ["Kishan", "Amit", "Rahul", "John"];

names.sort();

console.log(names);

// ["Amit", "John", "Kishan", "Rahul"]
```

### Sorting Objects by Age

```javascript
const employees = [
    { name: "Kishan", age: 29 },
    { name: "Rahul", age: 25 },
    { name: "Amit", age: 32 }
];

employees.sort((a, b) => a.age - b.age);

console.log(employees);
```

### Sorting Objects by Salary

```javascript
const employees = [
    { name: "Kishan", salary: 90000 },
    { name: "Rahul", salary: 60000 },
    { name: "Amit", salary: 120000 }
];

employees.sort((a, b) => b.salary - a.salary);

console.log(employees);
```

### Important Points

- `sort()` modifies the original array.
- Use `[...arr].sort()` to sort a copy.
- Always provide a compare function for numeric sorting.
- Modern ECMAScript specifies stable array sorting.
- The exact algorithm and performance characteristics are implementation-dependent.

### Sort Without Modifying Original Array

```javascript
const numbers = [40, 10, 30, 20];

const sortedNumbers = [...numbers].sort((a, b) => a - b);

console.log(sortedNumbers);
// [10, 20, 30, 40]

console.log(numbers);
// [40, 10, 30, 20]
```

---

## 13. Stable vs Unstable Sorting

### What is Stable Sorting?

A sorting algorithm is Stable if elements with equal sorting keys preserve their original relative order.

### Example

Consider these employees:

```javascript
const employees = [
    { name: "Kishan", age: 29 },
    { name: "Rahul", age: 25 },
    { name: "Amit", age: 29 }
];
```

Sort by age.

A stable sorting algorithm keeps Kishan before Amit because they originally appeared in that order and have the same age.

### Stable Sorting Algorithms

- Bubble Sort.
- Insertion Sort.
- Merge Sort.
- Counting Sort (when implemented appropriately).
- Radix Sort (when each digit pass is stable).

### Generally Unstable Algorithms

- Selection Sort.
- Quick Sort.
- Heap Sort.

---

## 14. In-place vs Out-of-place Sorting

### In-place Sorting

An In-place Sorting Algorithm sorts data within the original collection using limited additional memory.

Examples:

- Bubble Sort.
- Selection Sort.
- Insertion Sort.
- Heap Sort.

### Out-of-place Sorting

An Out-of-place Sorting Algorithm requires additional memory to store intermediate or final results.

Examples:

- Merge Sort.
- Counting Sort.
- Radix Sort.

Note: Classification can depend on the specific implementation. For example, Quick Sort's partitioning is generally in-place, but its recursion uses additional stack space.

---

## 15. Comparison-Based vs Non-Comparison Sorting

### Comparison-Based Sorting

These algorithms compare elements to determine their order.

Examples:

- Bubble Sort.
- Selection Sort.
- Insertion Sort.
- Merge Sort.
- Quick Sort.
- Heap Sort.

For general comparison-based sorting, the worst-case lower bound is O(n log n).

### Non-Comparison Sorting

These algorithms use properties of the input values instead of relying only on pairwise comparisons.

Examples:

- Counting Sort.
- Radix Sort.
- Bucket Sort.

They can achieve linear or near-linear performance under suitable assumptions.

---

## 16. Sorting Algorithms Complexity Comparison

| Algorithm | Best | Average | Worst | Stable? |
|---|---|---|---|---|
| Bubble Sort (Optimized) | O(n) | O(n²) | O(n²) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | No |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | Depends on implementation |
| Radix Sort | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) | Yes, with stable digit sorting |
| Bucket Sort | Distribution-dependent | Expected O(n + k) under assumptions | O(n²) | Depends on implementation |

Where:

- n = Number of elements.
- k = Range of values or number of buckets, depending on algorithm.
- d = Number of digit positions.
- b = Digit base.

### Space Complexity Comparison

| Algorithm | Auxiliary Space |
|---|---|
| Bubble Sort | O(1) |
| Selection Sort | O(1) |
| Insertion Sort | O(1) |
| Merge Sort | O(n) |
| Quick Sort | O(log n) average stack |
| Heap Sort | O(log n) for recursive implementation |
| Counting Sort | O(n + k) in the implementation above |
| Radix Sort | O(n + b) |
| Bucket Sort | O(n + k) |

---

## 17. Which Sorting Algorithm Should You Use?

| Situation | Suitable Algorithm |
|---|---|
| Very small dataset | Insertion Sort |
| Nearly sorted data | Insertion Sort |
| Guaranteed O(n log n) worst case | Heap Sort or Merge Sort |
| Stable sorting required | Merge Sort |
| General-purpose in-memory sorting | Quick Sort or optimized variants |
| Small integer range | Counting Sort |
| Integers with limited digit length | Radix Sort |
| Uniformly distributed values | Bucket Sort |
| Learning basic sorting concepts | Bubble, Selection, Insertion Sort |

In real JavaScript applications, prefer the built-in `sort()` method unless you have a specific reason to implement a custom algorithm.

---

## 18. Important Interview Questions

### Q1. What is Sorting?

Sorting is arranging elements in a specific order, such as ascending or descending.

### Q2. What is Bubble Sort?

Bubble Sort repeatedly compares adjacent elements and swaps them when they are in the wrong order.

### Q3. What is Selection Sort?

Selection Sort repeatedly selects the smallest element from the unsorted portion and places it in its correct position.

### Q4. What is Insertion Sort?

Insertion Sort builds a sorted portion by inserting each new element into its correct position.

### Q5. What is Merge Sort?

Merge Sort is a Divide and Conquer algorithm that divides an array, sorts the smaller parts, and merges them.

### Q6. What is Quick Sort?

Quick Sort selects a pivot and partitions the array around it, then recursively sorts the partitions.

### Q7. What is the worst-case complexity of Quick Sort?

O(n²).

### Q8. What is the time complexity of Merge Sort?

O(n log n) in the best, average, and worst cases.

### Q9. Which sorting algorithm is stable?

Bubble Sort, Insertion Sort, and Merge Sort are stable in their standard implementations.

### Q10. What is an In-place Sorting Algorithm?

An in-place algorithm sorts data using limited additional memory.

### Q11. What is a Stable Sorting Algorithm?

A stable algorithm preserves the relative order of elements with equal sorting keys.

### Q12. Why does JavaScript sort numbers incorrectly by default?

Because the default sort compares string representations rather than numeric values.

### Q13. What is the difference between Merge Sort and Quick Sort?

Merge Sort divides and merges sorted subarrays. Quick Sort partitions around a pivot.

### Q14. Which sorting algorithm is best for nearly sorted data?

Insertion Sort is often efficient for small or nearly sorted datasets.

### Q15. What is Counting Sort?

Counting Sort counts the frequency of integer values and reconstructs the sorted array.

---

## 19. Practice Problems

Try implementing these algorithms yourself without copying the solutions.

### Beginner Level

1. Implement Bubble Sort.
2. Implement Optimized Bubble Sort.
3. Implement Selection Sort.
4. Implement Insertion Sort.
5. Sort an array in ascending order.
6. Sort an array in descending order.
7. Find the smallest element in an array.
8. Find the largest element in an array.

### Intermediate Level

9. Implement Merge Sort.
10. Implement Quick Sort.
11. Implement Counting Sort.
12. Merge Two Sorted Arrays.
13. Sort an Array of 0s, 1s, and 2s.
14. Find the Kth Largest Element.
15. Find the Kth Smallest Element.
16. Sort an Array by Frequency.
17. Sort an Array of Objects by Age.

### Advanced Level

18. Sort Colors.
19. Merge Intervals.
20. Count Inversions in an Array.
21. Find the Median of Two Sorted Arrays.
22. Largest Number From an Array.
23. Sort Nearly Sorted Array.
24. Find Minimum Number of Swaps to Sort an Array.

---

## 20. Key Takeaways

- Sorting arranges data in a specific order.
- Bubble Sort compares adjacent elements.
- Selection Sort selects the minimum element.
- Insertion Sort inserts elements into their correct positions.
- Merge Sort uses Divide and Conquer.
- Quick Sort uses a Pivot and Partitioning.
- Heap Sort uses a Binary Heap.
- Counting Sort uses element frequencies.
- Radix Sort sorts values digit by digit.
- Bucket Sort distributes values into buckets.
- Stable sorting preserves the relative order of equal keys.
- In-place sorting uses limited additional memory.
- JavaScript's default `sort()` compares values as strings.
- Numeric sorting should use `(a, b) => a - b`.
- Choose an algorithm based on data size, distribution, stability, and memory requirements.

---

## 21. Quick Revision

### Bubble Sort

```javascript
function bubbleSort(arr) {
    for (let i = 0; i < arr.length - 1; i++) {
        let swapped = false;

        for (let j = 0; j < arr.length - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];

                swapped = true;
            }
        }

        if (!swapped) break;
    }

    return arr;
}
```

### Selection Sort

```javascript
function selectionSort(arr) {
    for (let i = 0; i < arr.length - 1; i++) {
        let minIndex = i;

        for (let j = i + 1; j < arr.length; j++) {
            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        [arr[i], arr[minIndex]] = [arr[minIndex], arr[i]];
    }

    return arr;
}
```

### Insertion Sort

```javascript
function insertionSort(arr) {
    for (let i = 1; i < arr.length; i++) {
        const current = arr[i];

        let j = i - 1;

        while (j >= 0 && arr[j] > current) {
            arr[j + 1] = arr[j];

            j--;
        }

        arr[j + 1] = current;
    }

    return arr;
}
```

### Merge Sort

```javascript
function mergeSort(arr) {
    if (arr.length <= 1) return arr;

    const mid = Math.floor(arr.length / 2);

    const left = mergeSort(arr.slice(0, mid));

    const right = mergeSort(arr.slice(mid));

    return merge(left, right);
}

function merge(left, right) {
    const result = [];

    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i++]);
        } else {
            result.push(right[j++]);
        }
    }

    return result.concat(left.slice(i), right.slice(j));
}
```

### Quick Sort

```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
    if (low < high) {
        const pivot = partition(arr, low, high);

        quickSort(arr, low, pivot - 1);

        quickSort(arr, pivot + 1, high);
    }

    return arr;
}

function partition(arr, low, high) {
    const pivot = arr[high];

    let i = low - 1;

    for (let j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;

            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }

    [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];

    return i + 1;
}
```

### JavaScript Built-in Sort

```javascript
const numbers = [50, 10, 40, 20, 30];

numbers.sort((a, b) => a - b);

console.log(numbers);

// [10, 20, 30, 40, 50]
```

### Quick Reference

| Algorithm | Best | Average | Worst |
|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) |
| Radix Sort | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) |

---
