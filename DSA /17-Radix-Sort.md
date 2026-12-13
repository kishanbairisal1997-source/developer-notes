# Part 17: Radix Sort

## 1. What is Radix Sort?

Radix Sort is a non-comparison-based sorting algorithm that sorts numbers digit by digit.

Instead of comparing complete numbers, it processes individual digits based on their position.

It generally starts from the least significant digit (LSD) and moves toward the most significant digit (MSD).

### Example

```javascript
let arr = [170, 45, 75, 90, 802, 24, 2, 66];

// Sorted Array
[2, 24, 45, 66, 75, 90, 170, 802]
```

### Key Concept

Radix Sort sorts numbers based on:

1. Units place
2. Tens place
3. Hundreds place
4. Thousands place
5. And so on...

Each digit position is sorted using a stable sorting algorithm, commonly Counting Sort.

## 2. How Does Radix Sort Work?

Radix Sort follows these steps:

1. Find the maximum number in the array.
2. Start with the units digit.
3. Sort all numbers according to their units digit.
4. Move to the tens digit.
5. Sort the numbers according to their tens digit.
6. Continue until all digit positions have been processed.

### Example

```javascript
let arr = [170, 45, 75, 90, 802, 24, 2, 66];
```

**Pass 1: Sort by Units Digit**

```text
170 → 0
90  → 0
802 → 2
2   → 2
24  → 4
45  → 5
75  → 5
66  → 6
```

After Pass 1:

```javascript
[170, 90, 802, 2, 24, 45, 75, 66]
```

**Pass 2: Sort by Tens Digit**

After sorting by tens digit:

```javascript
[802, 2, 24, 45, 66, 170, 75, 90]
```

**Pass 3: Sort by Hundreds Digit**

After sorting by hundreds digit:

```javascript
[2, 24, 45, 66, 75, 90, 170, 802]
```

Final Sorted Array:

```javascript
[2, 24, 45, 66, 75, 90, 170, 802]
```

## 3. Understanding Digit Positions

Before implementing Radix Sort, understand how to extract individual digits.

Consider:

```javascript
let num = 472;
```

| Position | Digit |
|---|---|
| Units | 2 |
| Tens | 7 |
| Hundreds | 4 |

We can extract digits using division and modulo.

### Units Digit

```javascript
Math.floor(472 / 1) % 10;

// Output: 2
```

### Tens Digit

```javascript
Math.floor(472 / 10) % 10;

// Output: 7
```

### Hundreds Digit

```javascript
Math.floor(472 / 100) % 10;

// Output: 4
```

### General Formula

```javascript
Math.floor(num / place) % 10;
```

Here, `place` represents:

```text
Units      = 1
Tens       = 10
Hundreds   = 100
Thousands  = 1000
```

## 4. Understanding Stable Sorting

Radix Sort depends on a stable sorting algorithm.

A stable sorting algorithm maintains the relative order of elements having the same sorting key.

For example:

```text
Input:

[21, 13, 11]
```

When sorting by the units digit:

```text
21 → 1
11 → 1
13 → 3
```

The two elements ending in `1` must maintain their original relative order.

Stable sorting ensures that previously processed digit positions remain correctly ordered.

This is why Counting Sort is commonly used inside Radix Sort.

## 5. Radix Sort Step-by-Step Dry Run

Consider:

```javascript
let arr = [170, 45, 75, 90, 802, 24, 2, 66];
```

### Step 1: Find Maximum Number

```javascript
let max = Math.max(...arr);

console.log(max);

// Output: 802
```

The maximum number has three digits.

Therefore, we need three passes:

```text
Units
Tens
Hundreds
```

### Step 2: First Pass - Units Digit

Sort according to the units digit.

```text
Input:
[170, 45, 75, 90, 802, 24, 2, 66]

After sorting by units:
[170, 90, 802, 2, 24, 45, 75, 66]
```

### Step 3: Second Pass - Tens Digit

Sort the updated array according to the tens digit.

```text
Input:
[170, 90, 802, 2, 24, 45, 75, 66]

After sorting by tens:
[802, 2, 24, 45, 66, 170, 75, 90]
```

### Step 4: Third Pass - Hundreds Digit

Sort the updated array according to the hundreds digit.

```text
Input:
[802, 2, 24, 45, 66, 170, 75, 90]

After sorting by hundreds:
[2, 24, 45, 66, 75, 90, 170, 802]
```

### Final Result

```javascript
[2, 24, 45, 66, 75, 90, 170, 802]
```

## 6. Radix Sort Implementation in JavaScript

We will implement Radix Sort using Counting Sort.

### Step 1: Create a Counting Sort Helper Function

This function sorts elements according to a specific digit position.

```javascript
function countingSortByDigit(arr, place) {

    let n = arr.length;

    let output = new Array(n);

    let count = new Array(10).fill(0);

    // Count digit occurrences
    for (let i = 0; i < n; i++) {

        let digit = Math.floor(arr[i] / place) % 10;

        count[digit]++;
    }

    // Calculate cumulative frequency
    for (let i = 1; i < 10; i++) {

        count[i] += count[i - 1];
    }

    // Build output array from right to left
    for (let i = n - 1; i >= 0; i--) {

        let digit = Math.floor(arr[i] / place) % 10;

        let position = count[digit] - 1;

        output[position] = arr[i];

        count[digit]--;
    }

    // Copy sorted values back
    for (let i = 0; i < n; i++) {

        arr[i] = output[i];
    }
}
```

### Step 2: Implement Radix Sort

```javascript
function radixSort(arr) {

    if (arr.length === 0) {
        return arr;
    }

    // Find maximum number
    let max = Math.max(...arr);

    // Sort by each digit position
    for (let place = 1;
         Math.floor(max / place) > 0;
         place *= 10) {

        countingSortByDigit(arr, place);
    }

    return arr;
}

function countingSortByDigit(arr, place) {

    let n = arr.length;

    let output = new Array(n);

    let count = new Array(10).fill(0);

    for (let i = 0; i < n; i++) {

        let digit = Math.floor(arr[i] / place) % 10;

        count[digit]++;
    }

    for (let i = 1; i < 10; i++) {

        count[i] += count[i - 1];
    }

    for (let i = n - 1; i >= 0; i--) {

        let digit = Math.floor(arr[i] / place) % 10;

        output[count[digit] - 1] = arr[i];

        count[digit]--;
    }

    for (let i = 0; i < n; i++) {

        arr[i] = output[i];
    }
}

let numbers = [170, 45, 75, 90, 802, 24, 2, 66];

console.log(radixSort(numbers));

// Output:
// [2, 24, 45, 66, 75, 90, 170, 802]
```

Note: The helper function is defined separately in the example. In your actual project, define it only once.

## 7. Understanding the Counting Sort Helper

Let's understand the important lines.

### A. Extract the Digit

```javascript
let digit = Math.floor(arr[i] / place) % 10;
```

This extracts the digit at the current position.

Example:

```javascript
let num = 472;

Math.floor(num / 10) % 10;

// Output: 7
```

### B. Create Count Array

```javascript
let count = new Array(10).fill(0);
```

We create an array of size 10 because decimal digits range from 0 to 9.

### C. Count Digit Frequencies

```javascript
count[digit]++;
```

This counts how many times each digit appears.

### D. Calculate Cumulative Frequency

```javascript
count[i] += count[i - 1];
```

This calculates the final position range for each digit in the output array.

### E. Build Output Array

```javascript
output[count[digit] - 1] = arr[i];

count[digit]--;
```

This places each number into its correct position.

Traversing from right to left makes the digit-based Counting Sort stable.

## 8. LSD vs MSD Radix Sort

Radix Sort has two common approaches.

### LSD (Least Significant Digit)

LSD starts sorting from the rightmost digit.

Example:

```text
472

First:  Units      → 2
Second: Tens       → 7
Third:  Hundreds   → 4
```

Characteristics:

- Starts from the units digit.
- Moves toward the most significant digit.
- Commonly uses stable sorting at each pass.
- Suitable for fixed-width numeric sorting.

### MSD (Most Significant Digit)

MSD starts sorting from the leftmost digit.

Example:

```text
472

First:  Hundreds   → 4
Second: Tens       → 7
Third:  Units      → 2
```

Characteristics:

- Starts from the most significant digit.
- Moves toward the least significant digit.
- Often uses recursive or bucket-based approaches.
- Can be useful for sorting strings and variable-length keys.

### LSD vs MSD Comparison

| Feature | LSD | MSD |
|---|---|---|
| Starting Position | Rightmost Digit | Leftmost Digit |
| Direction | Right to Left | Left to Right |
| Common Technique | Stable Digit Sorting | Recursive/Bucket Sorting |
| Implementation | Usually Iterative | Often Recursive |
| Use Cases | Fixed-width numbers | Strings and variable-length keys |

## 9. Handling Different Digit Lengths

Consider:

```javascript
let arr = [5, 25, 105, 2, 99];
```

Radix Sort handles different digit lengths by treating missing leading digits as zero.

For example:

```text
5   → 005
25  → 025
105 → 105
2   → 002
99  → 099
```

This allows every number to participate in the same number of digit passes.

The digit extraction formula naturally returns zero for missing leading positions.

## 10. Handling Negative Numbers

The basic Radix Sort implementation shown above supports only non-negative integers.

One simple way to support negative and positive integers is:

1. Separate negative and non-negative numbers.
2. Convert negative numbers to their absolute values.
3. Sort both groups using Radix Sort.
4. Reverse the sorted negative group.
5. Convert those values back to negative numbers.
6. Combine both groups.

### Implementation

```javascript
function radixSortWithNegatives(arr) {

    let negatives = [];
    let positives = [];

    // Separate negative and positive numbers
    for (let num of arr) {

        if (num < 0) {
            negatives.push(Math.abs(num));
        } else {
            positives.push(num);
        }
    }

    // Sort both groups
    radixSort(negatives);
    radixSort(positives);

    // Reverse negative values and restore their signs
    negatives.reverse();

    negatives = negatives.map(num => -num);

    return [...negatives, ...positives];
}

console.log(radixSortWithNegatives([-45, 170, -90, 24, -2, 66]));

// Output:
// [-90, -45, -2, 24, 66, 170]
```

This approach assumes all values are integers within JavaScript's safe integer range.

## 11. Time and Space Complexity

Let:

- `n` = Number of elements.
- `d` = Number of digits in the maximum absolute value.
- `b` = Base or number of possible digit values.

For decimal numbers:

```text
b = 10
```

### Time Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(d × (n + b)) |
| Average Case | O(d × (n + b)) |
| Worst Case | O(d × (n + b)) |

### Space Complexity

```text
O(n + b)
```

### Explanation

**Time Complexity: O(d × (n + b))**

- Each digit position requires one stable Counting Sort pass.
- Each pass processes all `n` elements.
- It also processes the digit count array of size `b`.
- There are `d` digit positions.

**Space Complexity: O(n + b)**

- Output array requires O(n) space.
- Count array requires O(b) space.

### Important Point

When the number of digits is small or bounded, Radix Sort can perform very efficiently.

## 12. Important Characteristics of Radix Sort

| Property | Radix Sort |
|---|---|
| Algorithm Type | Non-Comparison-Based |
| Technique | Digit-by-Digit Sorting |
| Stable | Yes, with stable digit sorting |
| In-place | No (Standard Implementation) |
| Best Time | O(d × (n + b)) |
| Average Time | O(d × (n + b)) |
| Worst Time | O(d × (n + b)) |
| Space | O(n + b) |
| Main Helper | Counting Sort |

## 13. Radix Sort vs Counting Sort

| Feature | Radix Sort | Counting Sort |
|---|---|---|
| Technique | Digit-by-Digit | Frequency Counting |
| Sorting Method | Multiple Digit Passes | Direct Frequency Counting |
| Time Complexity | O(d × (n + b)) | O(n + k) |
| Space Complexity | O(n + b) | O(n + k) Stable |
| Comparison-Based | No | No |
| Stable | With Stable Digit Sorting | Stable Version |
| Best Use | Multi-digit keys | Small integer ranges |

### Key Difference

Counting Sort sorts values using their frequencies.

Radix Sort sorts values one digit at a time and can use Counting Sort as its internal sorting algorithm.

## 14. Advantages of Radix Sort

1. Does not compare complete elements.
2. Can be efficient for large collections of integers.
3. Performs well when the number of digits is limited.
4. Can provide linear-time behavior for bounded digit lengths.
5. Can be stable when a stable sorting algorithm is used for every digit.
6. Can sort fixed-length strings using suitable digit processing.

## 15. Disadvantages of Radix Sort

1. Requires additional memory.
2. Usually requires a stable sorting algorithm for each digit pass.
3. Performance depends on the number of digits.
4. Not directly suitable for arbitrary floating-point values.
5. The basic implementation does not support negative values.
6. Less convenient than general-purpose sorting for many everyday use cases.

## 16. Radix Sort Interview Questions

### Q1. What is Radix Sort?

Radix Sort is a non-comparison-based sorting algorithm that sorts numbers digit by digit.

### Q2. What are LSD and MSD?

- LSD: Least Significant Digit, starts from the rightmost digit.
- MSD: Most Significant Digit, starts from the leftmost digit.

### Q3. What is the time complexity of Radix Sort?

O(d × (n + b)), where:

- n = Number of elements.
- d = Number of digit positions.
- b = Number of possible digit values.

### Q4. What is the space complexity?

O(n + b) for the standard stable Counting Sort-based implementation.

### Q5. Is Radix Sort stable?

Yes, when every digit-position sorting pass uses a stable sorting algorithm.

### Q6. Why does Radix Sort use Counting Sort?

Counting Sort efficiently and stably sorts elements according to a particular digit.

### Q7. Can Radix Sort handle negative numbers?

The basic implementation cannot. We can extend it by separating negative and non-negative values and sorting them independently.

### Q8. Is Radix Sort a comparison-based algorithm?

No. It processes individual digits instead of comparing complete elements.

### Q9. What is the difference between Radix Sort and Quick Sort?

Radix Sort processes digits without direct element comparisons, while Quick Sort uses partitioning and comparisons.

### Q10. When should we use Radix Sort?

When sorting large collections of integers or fixed-length keys with a manageable number of digits.

### Q11. Why is stability important in Radix Sort?

Stability preserves the ordering established by previously processed digit positions.

### Q12. Can Radix Sort sort strings?

Yes. It can sort strings by processing characters as digit-like keys, using a suitable character ordering and handling different string lengths.

## 17. Practice Problems

Try solving these problems without looking at the implementation.

1. Implement Radix Sort for positive integers.
2. Sort an array containing duplicate numbers.
3. Implement LSD Radix Sort.
4. Explain MSD Radix Sort.
5. Sort an array containing numbers with different digit lengths.
6. Implement Radix Sort with negative numbers.
7. Sort an array of three-digit numbers.
8. Implement Counting Sort as a helper function.
9. Find the maximum number of digits in an array.
10. Compare Radix Sort with Counting Sort.
11. Explain why stable sorting is required.
12. Calculate the time complexity for an array with `n` elements and `d` digits.

## 18. Key Takeaways

- Radix Sort is a non-comparison-based sorting algorithm.
- It sorts numbers digit by digit.
- LSD starts from the units digit.
- MSD starts from the most significant digit.
- Counting Sort is commonly used as a helper algorithm.
- Stability is important for correct LSD Radix Sort.
- Time complexity is O(d × (n + b)).
- Space complexity is O(n + b) in the standard implementation.
- The basic implementation supports non-negative integers.
- Negative numbers can be handled using a separate preprocessing approach.

## 19. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Radix Sort |
| Technique | Digit-by-Digit Sorting |
| Algorithm Type | Non-Comparison-Based |
| LSD | Least Significant Digit |
| MSD | Most Significant Digit |
| Best Time | O(d × (n + b)) |
| Average Time | O(d × (n + b)) |
| Worst Time | O(d × (n + b)) |
| Space | O(n + b) |
| Stable | Yes, with stable digit sorting |
| Main Helper | Counting Sort |

---
