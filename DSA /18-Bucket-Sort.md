# Part 18: Bucket Sort

## 1. What is Bucket Sort?

Bucket Sort is a non-comparison-based sorting algorithm that distributes elements into multiple groups called buckets.

Each bucket stores elements belonging to a particular range.

After distributing the elements:

1. Sort each bucket individually.
2. Combine all buckets.
3. Get the final sorted array.

### Example

```javascript
let arr = [0.42, 0.32, 0.23, 0.52, 0.25, 0.47, 0.51];

// Sorted Array
[0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

## 2. How Does Bucket Sort Work?

Bucket Sort follows these steps:

1. Create multiple empty buckets.
2. Distribute array elements into appropriate buckets.
3. Sort the elements inside each bucket.
4. Combine all sorted buckets.
5. Return the final sorted array.

### Understanding Buckets

Consider:

```javascript
let arr = [0.42, 0.32, 0.23, 0.52, 0.25, 0.47, 0.51];
```

Create five buckets:

```text
Bucket 0: 0.00 - 0.19
Bucket 1: 0.20 - 0.39
Bucket 2: 0.40 - 0.59
Bucket 3: 0.60 - 0.79
Bucket 4: 0.80 - 0.99
```

Distribute the elements:

```text
Bucket 0: []

Bucket 1: [0.32, 0.23, 0.25]

Bucket 2: [0.42, 0.52, 0.47, 0.51]

Bucket 3: []

Bucket 4: []
```

Sort each bucket:

```text
Bucket 0: []

Bucket 1: [0.23, 0.25, 0.32]

Bucket 2: [0.42, 0.47, 0.51, 0.52]

Bucket 3: []

Bucket 4: []
```

Combine all buckets:

```javascript
[0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

## 3. Understanding Bucket Index Calculation

One important concept in Bucket Sort is deciding which bucket should receive an element.

For numbers between 0 and 1, we can calculate the bucket index using:

```javascript
let index = Math.floor(num * bucketCount);
```

Example:

```javascript
let num = 0.42;
let bucketCount = 5;

let index = Math.floor(num * bucketCount);

console.log(index);

// Output: 2
```

Therefore, `0.42` belongs to Bucket 2.

### More Examples

| Number | Calculation | Bucket Index |
|---|---|---|
| 0.12 | floor(0.12 × 5) | 0 |
| 0.23 | floor(0.23 × 5) | 1 |
| 0.42 | floor(0.42 × 5) | 2 |
| 0.65 | floor(0.65 × 5) | 3 |
| 0.85 | floor(0.85 × 5) | 4 |

Important: This formula assumes values are in the range [0, 1). The value `1` needs special handling or a different bucket mapping.

## 4. Bucket Sort Step-by-Step Dry Run

Consider:

```javascript
let arr = [0.42, 0.32, 0.23, 0.52, 0.25, 0.47, 0.51];
```

### Step 1: Create Buckets

```javascript
let bucketCount = arr.length;

let buckets = Array.from(
    { length: bucketCount },
    () => []
);
```

We create seven empty buckets.

### Step 2: Distribute Elements

```javascript
for (let num of arr) {

    let index = Math.floor(num * bucketCount);

    buckets[index].push(num);
}
```

After distribution:

```text
Bucket 0: []
Bucket 1: [0.32, 0.23, 0.25]
Bucket 2: [0.42]
Bucket 3: []
Bucket 4: [0.47]
Bucket 5: [0.52, 0.51]
Bucket 6: []
```

### Step 3: Sort Each Bucket

```javascript
for (let bucket of buckets) {

    bucket.sort((a, b) => a - b);
}
```

After sorting:

```text
Bucket 0: []
Bucket 1: [0.23, 0.25, 0.32]
Bucket 2: [0.42]
Bucket 3: []
Bucket 4: [0.47]
Bucket 5: [0.51, 0.52]
Bucket 6: []
```

### Step 4: Combine All Buckets

```javascript
let result = buckets.flat();
```

Final Output:

```javascript
[0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

## 5. Bucket Sort Implementation in JavaScript

### Basic Implementation

This implementation assumes all input numbers are in the range [0, 1).

```javascript
function bucketSort(arr) {

    if (arr.length === 0) {
        return arr;
    }

    let bucketCount = arr.length;

    // Create empty buckets
    let buckets = Array.from(
        { length: bucketCount },
        () => []
    );

    // Distribute elements into buckets
    for (let num of arr) {

        if (num < 0 || num >= 1) {
            throw new Error("Values must be in the range [0, 1)");
        }

        let index = Math.floor(num * bucketCount);

        buckets[index].push(num);
    }

    // Sort individual buckets
    for (let bucket of buckets) {

        bucket.sort((a, b) => a - b);
    }

    // Combine buckets
    return buckets.flat();
}

let numbers = [0.42, 0.32, 0.23, 0.52, 0.25, 0.47, 0.51];

console.log(bucketSort(numbers));

// Output:
// [0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

## 6. Understanding the Implementation

Let's understand the important parts.

### A. Handle Empty Array

```javascript
if (arr.length === 0) {
    return arr;
}
```

If the input array is empty, return it immediately.

### B. Create Buckets

```javascript
let buckets = Array.from(
    { length: bucketCount },
    () => []
);
```

Creates multiple independent empty arrays.

### C. Calculate Bucket Index

```javascript
let index = Math.floor(num * bucketCount);
```

Determines which bucket should receive the current number.

### D. Insert Elements

```javascript
buckets[index].push(num);
```

Places the element into its appropriate bucket.

### E. Sort Each Bucket

```javascript
for (let bucket of buckets) {

    bucket.sort((a, b) => a - b);
}
```

Sorts each bucket in ascending order.

JavaScript's `sort()` is used here as the internal sorting method.

### F. Combine Buckets

```javascript
return buckets.flat();
```

Combines all sorted buckets into one array.

## 7. Bucket Sort for Negative and Positive Numbers

The previous implementation works only for numbers in the range [0, 1).

We can extend Bucket Sort to support negative and positive integers or decimal numbers.

One approach is to normalize each value using the minimum and maximum values.

### Example

```javascript
let arr = [-5, -2, 0, 3, 8, -1, 4];
```

Find minimum and maximum:

```javascript
let min = Math.min(...arr);
let max = Math.max(...arr);
```

Normalize each number:

```javascript
let normalized = (num - min) / (max - min);
```

This maps the values into the range [0, 1].

### Implementation

```javascript
function bucketSort(arr) {

    if (arr.length <= 1) {
        return [...arr];
    }

    let min = Math.min(...arr);
    let max = Math.max(...arr);

    // Handle arrays containing identical values
    if (min === max) {
        return [...arr];
    }

    let bucketCount = arr.length;

    let buckets = Array.from(
        { length: bucketCount },
        () => []
    );

    // Distribute elements
    for (let num of arr) {

        let normalized = (num - min) / (max - min);

        let index = Math.min(
            Math.floor(normalized * bucketCount),
            bucketCount - 1
        );

        buckets[index].push(num);
    }

    // Sort each bucket
    for (let bucket of buckets) {

        bucket.sort((a, b) => a - b);
    }

    // Combine buckets
    return buckets.flat();
}

console.log(bucketSort([-5, -2, 0, 3, 8, -1, 4]));

// Output:
// [-5, -2, -1, 0, 3, 4, 8]
```

This version supports finite numbers, including negative numbers and decimals.

## 8. Understanding Normalization

Normalization converts values from their original range into a range between 0 and 1.

Formula:

```text
normalized = (number - minimum) / (maximum - minimum)
```

Example:

```text
Array: [-5, -2, 0, 3, 8]

Minimum = -5
Maximum = 8
```

For the number `3`:

```text
normalized = (3 - (-5)) / (8 - (-5))

normalized = 8 / 13

normalized = 0.615
```

The normalized value helps determine the correct bucket.

If all values are identical, the denominator would be zero, so we handle that case separately.

## 9. Time and Space Complexity

Let:

- `n` = Number of elements.
- `k` = Number of buckets.

### Time Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n + k) |
| Average Case | O(n + k) under suitable distribution assumptions |
| Worst Case | O(n²) with insertion sort inside one bucket |

The exact complexity depends on the distribution of values and the algorithm used to sort each bucket.

### Explanation

**Best Case: O(n + k)**

Elements are distributed relatively evenly, and each bucket contains very few elements.

**Average Case: O(n + k)**

With a suitable distribution, elements are spread across buckets, keeping individual sorting costs low.

**Worst Case: O(n²)**

If almost all elements fall into one bucket and that bucket is sorted using a quadratic-time algorithm, the total sorting time can become O(n²).

### Space Complexity

```text
O(n + k)
```

- O(n) for storing the elements in buckets.
- O(k) for the bucket structures.

## 10. Important Characteristics of Bucket Sort

| Property | Bucket Sort |
|---|---|
| Algorithm Type | Non-Comparison-Based Distribution |
| Technique | Bucket Distribution |
| Best Time | O(n + k) |
| Average Time | O(n + k), under suitable assumptions |
| Worst Time | O(n²), with a quadratic bucket sorter |
| Space | O(n + k) |
| Stable | Depends on the internal sorting algorithm |
| In-place | No |
| Main Data Structure | Arrays / Buckets |

## 11. Advantages of Bucket Sort

1. Can be very efficient for uniformly distributed data.
2. Distributes elements into separate groups.
3. Works with decimal numbers.
4. Can support negative and positive numbers with suitable mapping.
5. Each bucket can be sorted independently.
6. Useful when the input distribution is known.

## 12. Disadvantages of Bucket Sort

1. Performance depends on data distribution.
2. Requires additional memory.
3. Poor bucket distribution can reduce performance.
4. Requires a suitable method to map values into buckets.
5. Not always suitable for arbitrary data.
6. Stability depends on the sorting algorithm used inside each bucket.

## 13. Bucket Sort vs Counting Sort vs Radix Sort

| Feature | Bucket Sort | Counting Sort | Radix Sort |
|---|---|---|---|
| Technique | Bucket Distribution | Frequency Counting | Digit-by-Digit |
| Algorithm Type | Non-Comparison-Based | Non-Comparison-Based | Non-Comparison-Based |
| Best Time | O(n + k) | O(n + k) | O(d × (n + b)) |
| Average Time | O(n + k), under assumptions | O(n + k) | O(d × (n + b)) |
| Worst Time | O(n²), with quadratic bucket sorting | O(n + k) | O(d × (n + b)) |
| Space | O(n + k) | O(k) Basic | O(n + b) |
| Best Use | Well-distributed data | Small integer range | Multi-digit keys |

## 14. When Should We Use Bucket Sort?

Bucket Sort is useful when:

1. Input values are distributed relatively uniformly.
2. Values fall within a known range.
3. Sorting decimal numbers is required.
4. Elements can be divided into meaningful ranges.
5. Independent sorting of groups is useful.

### When Should We Avoid Bucket Sort?

Avoid Bucket Sort when:

- The input distribution is highly uneven.
- Most values fall into a single bucket.
- Additional memory is a major concern.
- A general-purpose sorting solution is more appropriate.

## 15. Bucket Sort Interview Questions

### Q1. What is Bucket Sort?

Bucket Sort is a sorting algorithm that distributes elements into multiple buckets, sorts each bucket, and combines them.

### Q2. Is Bucket Sort comparison-based?

It is generally classified as a non-comparison-based distribution sort, although the individual buckets may be sorted using comparison-based algorithms.

### Q3. What is the average time complexity?

O(n + k) under suitable distribution and bucket-sorting assumptions.

### Q4. What is the worst-case time complexity?

It can be O(n²) when most elements fall into one bucket and that bucket uses a quadratic-time sorting algorithm.

### Q5. What is the space complexity?

O(n + k), where n is the number of elements and k is the number of buckets.

### Q6. Is Bucket Sort stable?

It depends on the internal sorting algorithm and how elements are distributed and combined.

### Q7. Can Bucket Sort handle negative numbers?

Yes. We can normalize values using the minimum and maximum values or use another suitable bucket mapping.

### Q8. Why do we create multiple buckets?

To distribute elements into smaller groups based on their value ranges.

### Q9. When is Bucket Sort most efficient?

When input values are distributed relatively uniformly across the buckets.

### Q10. What happens if all elements go into one bucket?

The algorithm may lose its efficiency because that bucket must sort almost the entire input.

### Q11. What is the difference between Bucket Sort and Counting Sort?

Bucket Sort distributes elements into ranges, while Counting Sort stores the frequency of each possible integer value.

### Q12. Can Bucket Sort sort floating-point numbers?

Yes. It is commonly used for floating-point numbers within a known range.

## 16. Practice Problems

Try solving these problems without looking at the implementation.

1. Implement Bucket Sort for decimal numbers.
2. Sort an array containing values between 0 and 1.
3. Sort an array containing negative and positive numbers.
4. Implement Bucket Sort without using `Array.flat()`.
5. Find the minimum and maximum values before creating buckets.
6. Sort every bucket using Insertion Sort instead of JavaScript's `sort()`.
7. Count the number of elements inside each bucket.
8. Find the bucket containing the maximum number of elements.
9. Compare Bucket Sort with Counting Sort.
10. Explain why Bucket Sort performs well with uniformly distributed data.

## 17. Key Takeaways

- Bucket Sort distributes elements into multiple buckets.
- Each bucket stores elements from a particular range.
- Each bucket is sorted independently.
- All sorted buckets are combined to create the final array.
- Its average performance depends on suitable data distribution.
- Its worst-case time can become O(n²).
- It requires additional memory.
- It can handle decimal and negative numbers with suitable mapping.
- Stability depends on the internal sorting algorithm.

## 18. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Bucket Sort |
| Technique | Bucket Distribution |
| Algorithm Type | Non-Comparison-Based Distribution |
| Best Time | O(n + k) |
| Average Time | O(n + k), under assumptions |
| Worst Time | O(n²), with quadratic bucket sorting |
| Space | O(n + k) |
| Stable | Depends on internal sorting |
| In-place | No |
| Main Data Structure | Buckets |

---

