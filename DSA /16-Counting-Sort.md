# Part 16: Counting Sort

## 1. What is Counting Sort?

Counting Sort is a non-comparison-based sorting algorithm that sorts elements by counting how many times each value appears in an array.

It uses an additional array called a Frequency Array (or Count Array) to store the occurrences of each element.

After counting the occurrences, it reconstructs the original array in sorted order.

### Example

```javascript
let arr = [4, 2, 2, 8, 3, 3, 1];

// Sorted Array
[1, 2, 2, 3, 3, 4, 8]
```

## 2. How Does Counting Sort Work?

Counting Sort follows these steps:

1. Find the maximum value in the array.
2. Create a frequency array to store element counts.
3. Count how many times each element appears.
4. Use the frequency array to reconstruct the sorted array.
5. Return the sorted array.

### Example

```javascript
let arr = [4, 2, 2, 8, 3, 3, 1];
```

First, find the maximum value:

```text
Maximum = 8
```

Create a frequency array with indexes from `0` to `8`.

Initially:

```text
Index:   0 1 2 3 4 5 6 7 8
Count:   0 0 0 0 0 0 0 0 0
```

Count the occurrences:

```text
Index:   0 1 2 3 4 5 6 7 8
Count:   0 1 2 2 1 0 0 0 1
```

Explanation:

- `1` appears once.
- `2` appears twice.
- `3` appears twice.
- `4` appears once.
- `8` appears once.

Reconstruct the sorted array:

```javascript
[1, 2, 2, 3, 3, 4, 8]
```

## 3. Understanding Frequency Array

A Frequency Array stores how many times each element occurs.

Consider:

```javascript
let arr = [1, 2, 2, 3, 3, 3, 4];
```

Frequency Array:

```text
Index:       0 1 2 3 4
Frequency:   0 1 2 3 1
```

Explanation:

| Element | Frequency |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 1 |

The index represents the element, and the value at that index represents its frequency.

## 4. Counting Sort Step-by-Step Dry Run

Consider:

```javascript
let arr = [4, 2, 2, 8, 3, 3, 1];
```

### Step 1: Find Maximum Element

```javascript
let max = Math.max(...arr);

console.log(max);

// Output: 8
```

### Step 2: Create Frequency Array

```javascript
let count = new Array(max + 1).fill(0);
```

Initially:

```text
[0, 0, 0, 0, 0, 0, 0, 0, 0]
```

### Step 3: Count Element Frequencies

```javascript
for (let num of arr) {
    count[num]++;
}
```

After counting:

```text
Index:   0 1 2 3 4 5 6 7 8
Count:   0 1 2 2 1 0 0 0 1
```

### Step 4: Reconstruct the Sorted Array

```javascript
let index = 0;

for (let i = 0; i < count.length; i++) {

    while (count[i] > 0) {

        arr[index] = i;

        index++;

        count[i]--;
    }
}
```

Final Array:

```javascript
[1, 2, 2, 3, 3, 4, 8]
```

## 5. Counting Sort Implementation in JavaScript

### Basic Implementation

```javascript
function countingSort(arr) {

    if (arr.length === 0) {
        return arr;
    }

    // Find maximum element
    let max = Math.max(...arr);

    // Create frequency array
    let count = new Array(max + 1).fill(0);

    // Count occurrences
    for (let num of arr) {
        count[num]++;
    }

    // Reconstruct sorted array
    let index = 0;

    for (let i = 0; i < count.length; i++) {

        while (count[i] > 0) {

            arr[index] = i;

            index++;

            count[i]--;
        }
    }

    return arr;
}

let numbers = [4, 2, 2, 8, 3, 3, 1];

console.log(countingSort(numbers));

// Output: [1, 2, 2, 3, 3, 4, 8]
```

### Explanation

- `arr.length === 0`: Handles an empty array.
- `Math.max(...arr)`: Finds the maximum element.
- `new Array(max + 1).fill(0)`: Creates a frequency array.
- `count[num]++`: Increases the frequency of each element.
- Outer loop: Iterates through all possible values.
- `while (count[i] > 0)`: Reconstructs repeated values.
- `arr[index] = i`: Places the current value in the original array.
- `return arr`: Returns the sorted array.

## 6. Counting Sort in Descending Order

To sort an array in descending order, iterate through the frequency array from the highest index to the lowest.

### Implementation

```javascript
function countingSortDescending(arr) {

    if (arr.length === 0) {
        return arr;
    }

    let max = Math.max(...arr);

    let count = new Array(max + 1).fill(0);

    for (let num of arr) {
        count[num]++;
    }

    let index = 0;

    for (let i = count.length - 1; i >= 0; i--) {

        while (count[i] > 0) {

            arr[index] = i;

            index++;

            count[i]--;
        }
    }

    return arr;
}

console.log(countingSortDescending([4, 2, 2, 8, 3, 3, 1]));

// Output: [8, 4, 3, 3, 2, 2, 1]
```

## 7. Counting Sort with Negative Numbers

The basic implementation assumes that all array elements are non-negative integers.

To handle negative numbers, we can use an offset based on the minimum value.

### Example

```javascript
let arr = [-5, -2, 0, 3, -2, 1];
```

Find the minimum and maximum values:

```javascript
let min = Math.min(...arr);
let max = Math.max(...arr);
```

The range of values is:

```text
Range = max - min + 1
```

We use the expression:

```javascript
count[num - min]++;
```

This shifts negative values into valid non-negative indexes.

### Implementation

```javascript
function countingSort(arr) {

    if (arr.length === 0) {
        return arr;
    }

    let min = Math.min(...arr);
    let max = Math.max(...arr);

    let range = max - min + 1;

    let count = new Array(range).fill(0);

    // Count occurrences
    for (let num of arr) {
        count[num - min]++;
    }

    // Reconstruct sorted array
    let index = 0;

    for (let i = 0; i < range; i++) {

        while (count[i] > 0) {

            arr[index] = i + min;

            index++;

            count[i]--;
        }
    }

    return arr;
}

console.log(countingSort([-5, -2, 0, 3, -2, 1]));

// Output: [-5, -2, -2, 0, 1, 3]
```

### Why Do We Use an Offset?

Consider:

```javascript
let arr = [-3, -1, 0, 2];
```

Minimum value:

```text
min = -3
```

To convert negative values into valid indexes:

```text
Element    Index

-3         -3 - (-3) = 0
-1         -1 - (-3) = 2
 0          0 - (-3) = 3
 2          2 - (-3) = 5
```

Now every element has a valid non-negative index.

## 8. Stable Counting Sort

The previous implementation reconstructs the array by frequency and is not a stable sorting implementation for records or objects.

A stable Counting Sort uses cumulative frequencies and an output array.

Stability means equal elements maintain their original relative order.

### Steps

1. Find the minimum and maximum values.
2. Count the occurrences of each value.
3. Convert frequencies into cumulative frequencies.
4. Traverse the original array from right to left.
5. Place each element into its correct output position.

### Implementation

```javascript
function stableCountingSort(arr) {

    if (arr.length === 0) {
        return arr;
    }

    let min = Math.min(...arr);
    let max = Math.max(...arr);

    let range = max - min + 1;

    let count = new Array(range).fill(0);

    let output = new Array(arr.length);

    // Step 1: Count frequencies
    for (let num of arr) {
        count[num - min]++;
    }

    // Step 2: Calculate cumulative frequency
    for (let i = 1; i < count.length; i++) {
        count[i] += count[i - 1];
    }

    // Step 3: Build output array from right to left
    for (let i = arr.length - 1; i >= 0; i--) {

        let num = arr[i];

        let position = count[num - min] - 1;

        output[position] = num;

        count[num - min]--;
    }

    return output;
}

console.log(stableCountingSort([4, 2, 2, 8, 3, 3, 1]));

// Output: [1, 2, 2, 3, 3, 4, 8]
```

### Why Traverse from Right to Left?

Traversing from right to left preserves the relative order of equal elements when placing them into the output array.

This is important when sorting objects or records using a key.

## 9. Time and Space Complexity

Let:

- `n` = Number of elements in the input array.
- `k` = Range of possible values (maximum - minimum + 1).

| Case | Time Complexity |
|---|---|
| Best Case | O(n + k) |
| Average Case | O(n + k) |
| Worst Case | O(n + k) |

### Space Complexity

```text
O(k)
```

For the stable implementation, auxiliary space is:

```text
O(n + k)
```

### Explanation

**Best Case: O(n + k)**

The algorithm counts all elements and processes the frequency array.

**Average Case: O(n + k)**

It performs frequency counting and reconstructs the sorted array.

**Worst Case: O(n + k)**

The algorithm still processes all input elements and the entire frequency range.

**Space Complexity: O(k)**

The basic implementation creates an additional frequency array.

The stable implementation also creates an output array of size `n`.

### Important Point

Counting Sort is efficient when the range of values is reasonably small compared with the number of elements.

If the range is extremely large, memory consumption can become expensive.

## 10. Important Characteristics of Counting Sort

| Property | Counting Sort |
|---|---|
| Algorithm Type | Non-Comparison-Based |
| Technique | Frequency Counting |
| Stable | Yes (Stable Version) |
| In-place | No |
| Adaptive | No |
| Best Time | O(n + k) |
| Average Time | O(n + k) |
| Worst Time | O(n + k) |
| Basic Space | O(k) |
| Stable Version Space | O(n + k) |

## 11. Counting Sort vs Comparison-Based Sorting

| Feature | Counting Sort | Merge Sort | Quick Sort |
|---|---|---|---|
| Technique | Frequency Counting | Divide and Conquer | Partitioning |
| Best Time | O(n + k) | O(n log n) | O(n log n) |
| Average Time | O(n + k) | O(n log n) | O(n log n) |
| Worst Time | O(n + k) | O(n log n) | O(n²) |
| Space | O(k) Basic | O(n) | O(log n) Average |
| Comparison-Based | No | Yes | Yes |
| Stable | Stable Version | Yes | No (Standard) |

## 12. When Should We Use Counting Sort?

Counting Sort is useful in the following situations:

1. When sorting integers.
2. When the range of values is small.
3. When many duplicate values exist.
4. When frequency counting is important.
5. When linear-time sorting is beneficial.
6. When used as a stable sorting component in algorithms such as Radix Sort.

### When Should We Avoid Counting Sort?

Avoid Counting Sort when:

- The value range is extremely large.
- The input contains floating-point numbers without a suitable transformation.
- The memory required for the frequency array is too high.
- A general-purpose sorting algorithm is required.

## 13. Advantages of Counting Sort

1. Does not compare elements directly.
2. Can achieve O(n + k) time complexity.
3. Handles duplicate values efficiently.
4. Can be implemented as a stable sorting algorithm.
5. Useful for sorting integers with a limited range.
6. Can be used as a building block for Radix Sort.

## 14. Disadvantages of Counting Sort

1. Requires additional memory.
2. Not suitable for extremely large value ranges.
3. Standard implementation works with integer values.
4. Not a general-purpose sorting algorithm.
5. Performance depends on the relationship between input size and value range.

## 15. Counting Sort Interview Questions

### Q1. What is Counting Sort?

Counting Sort is a non-comparison-based sorting algorithm that counts the frequency of each element and uses those frequencies to produce a sorted array.

### Q2. Is Counting Sort a comparison-based algorithm?

No. It uses element values as indexes in a frequency array instead of comparing elements to determine their order.

### Q3. What is the time complexity of Counting Sort?

O(n + k), where n is the number of elements and k is the range of possible values.

### Q4. What is the space complexity?

O(k) for the basic frequency-based implementation.

### Q5. Is Counting Sort stable?

The basic frequency reconstruction implementation is not stable for records. The cumulative-frequency implementation is stable.

### Q6. Can Counting Sort handle negative numbers?

Yes. We can use an offset based on the minimum value to convert negative numbers into valid frequency-array indexes.

### Q7. Why do we use a frequency array?

To store how many times each value appears in the input array.

### Q8. What is cumulative frequency?

Cumulative frequency stores the running total of frequencies up to each index.

It helps determine the correct position of each element in the stable implementation.

### Q9. When is Counting Sort efficient?

When the range of possible values is small compared with the number of input elements.

### Q10. Can Counting Sort sort floating-point numbers?

Not directly in its standard implementation. It is designed for integer keys.

### Q11. What is the difference between Counting Sort and Merge Sort?

Counting Sort uses frequency counting and is non-comparison-based, while Merge Sort uses comparisons and Divide and Conquer.

### Q12. What is the relationship between Counting Sort and Radix Sort?

Counting Sort can be used as a stable sorting method for individual digit positions in Radix Sort.

## 16. Practice Problems

Try solving these problems without looking at the implementation.

1. Sort an array using Counting Sort.
2. Count the frequency of every element.
3. Sort an array containing duplicate values.
4. Sort an array containing negative and positive numbers.
5. Sort an array in descending order.
6. Implement stable Counting Sort.
7. Find the most frequently occurring element.
8. Find the least frequently occurring element.
9. Find all elements that appear more than once.
10. Calculate the frequency of each element without using Map.
11. Find the range of values in an array.
12. Explain why Counting Sort is not suitable for extremely large ranges.

## 17. Key Takeaways

- Counting Sort is a non-comparison-based sorting algorithm.
- It uses a frequency array to count occurrences.
- It reconstructs the sorted array using element frequencies.
- Its time complexity is O(n + k).
- Its basic auxiliary space complexity is O(k).
- A stable implementation uses cumulative frequencies and an output array.
- Negative numbers can be handled using an offset.
- It works efficiently when the value range is small.
- It is useful as a building block for Radix Sort.

## 18. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Counting Sort |
| Technique | Frequency Counting |
| Algorithm Type | Non-Comparison-Based |
| Best Time | O(n + k) |
| Average Time | O(n + k) |
| Worst Time | O(n + k) |
| Basic Space | O(k) |
| Stable Version Space | O(n + k) |
| Stable | Yes (Stable Version) |
| In-place | No |
| Main Data Structure | Frequency Array |

---
