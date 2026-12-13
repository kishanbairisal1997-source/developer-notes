
# Part 26 – Prefix Sum Technique

## 1. What is Prefix Sum?

Prefix Sum is a technique in which we create an additional array that stores the cumulative sum of elements from the beginning of the original array.

Instead of repeatedly calculating the sum of multiple elements, we calculate cumulative sums once and reuse them.

### Example

Original Array:

```javascript
const numbers = [2, 4, 6, 8, 10];
```

Prefix Sum Array:

```text
Index:       0   1   2   3   4

Original:    2   4   6   8   10

Prefix Sum:  2   6   12  20  30
```

Calculation:

```text
prefix[0] = 2

prefix[1] = 2 + 4 = 6

prefix[2] = 2 + 4 + 6 = 12

prefix[3] = 2 + 4 + 6 + 8 = 20

prefix[4] = 2 + 4 + 6 + 8 + 10 = 30
```

**Formula:**

```text
prefix[i] = prefix[i - 1] + arr[i]
```

For the first element:

```text
prefix[0] = arr[0]
```

---

## 2. Why Do We Use Prefix Sum?

Consider an array:

```javascript
const numbers = [2, 4, 6, 8, 10];
```

Suppose we need to calculate the sum between different index ranges:

- Index 1 to 3
- Index 0 to 4
- Index 2 to 4

Using a normal loop, we calculate each range separately.

If there are many queries, this becomes inefficient.

Prefix Sum allows us to calculate the prefix array once and answer each range-sum query in O(1) time.

### Benefits

1. Faster range-sum queries.
2. Avoids repeated calculations.
3. Useful for subarray problems.
4. Works with positive and negative numbers.
5. Commonly used in coding interviews.

---

## 3. Build a Prefix Sum Array

Let's implement Prefix Sum using JavaScript.

```javascript
function buildPrefixSum(arr) {
    const prefix = [];

    let sum = 0;

    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];

        prefix[i] = sum;
    }

    return prefix;
}

const numbers = [2, 4, 6, 8, 10];

console.log(buildPrefixSum(numbers));
// [2, 6, 12, 20, 30]
```

### Explanation

1. Create an empty prefix array.
2. Initialize `sum = 0`.
3. Traverse the original array.
4. Add the current element to `sum`.
5. Store the cumulative sum at the current index.
6. Return the prefix array.

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 4. Prefix Sum Formula

The most important concept is understanding how to calculate the sum of a range.

Suppose:

```javascript
const arr = [2, 4, 6, 8, 10];
```

Prefix Sum:

```text
Index:       0   1   2   3   4

Prefix:      2   6   12  20  30
```

We want the sum from index `1` to index `3`.

Original elements:

```text
[4, 6, 8]
```

Expected sum:

```text
4 + 6 + 8 = 18
```

### Formula

For an inclusive range from `left` to `right`:

```text
If left === 0:

Range Sum = prefix[right]

Otherwise:

Range Sum = prefix[right] - prefix[left - 1]
```

### Example

```text
prefix[3] = 20

prefix[0] = 2

Range Sum = 20 - 2

Range Sum = 18
```

---

## 5. Range Sum Query Using Prefix Sum

### Problem

Given an array, answer multiple queries asking for the sum between two indexes.

### Implementation

```javascript
function buildPrefixSum(arr) {
    const prefix = [];

    let sum = 0;

    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];

        prefix[i] = sum;
    }

    return prefix;
}

function rangeSum(prefix, left, right) {
    if (
        left < 0 ||
        right >= prefix.length ||
        left > right
    ) {
        return null;
    }

    if (left === 0) {
        return prefix[right];
    }

    return prefix[right] - prefix[left - 1];
}

const numbers = [2, 4, 6, 8, 10];

const prefix = buildPrefixSum(numbers);

console.log(rangeSum(prefix, 1, 3));
// 18

console.log(rangeSum(prefix, 0, 4));
// 30

console.log(rangeSum(prefix, 2, 4));
// 24
```

### Explanation

- Build the prefix array once.
- Use the range-sum formula for every query.
- No need to traverse the original array again.

**Complexity:**

| Operation | Time Complexity |
|---|---|
| Build Prefix Sum | O(n) |
| Each Range Query | O(1) |
| q Range Queries | O(q) |

Total time complexity:

```text
O(n + q)
```

---

## 6. Prefix Sum Using an Extra Zero

Another common approach is to create a prefix array with an extra zero at the beginning.

This makes the range-sum formula simpler.

### Example

Original Array:

```text
[2, 4, 6, 8, 10]
```

Prefix Array:

```text
Index:       0   1   2   3   4   5

Prefix:      0   2   6   12  20  30
```

### Formula

For a range from index `left` to `right`, both inclusive:

```text
Range Sum = prefix[right + 1] - prefix[left]
```

### Implementation

```javascript
function buildPrefixSum(arr) {
    const prefix = new Array(arr.length + 1).fill(0);

    for (let i = 0; i < arr.length; i++) {
        prefix[i + 1] = prefix[i] + arr[i];
    }

    return prefix;
}

function rangeSum(prefix, left, right) {
    if (
        left < 0 ||
        right >= prefix.length - 1 ||
        left > right
    ) {
        return null;
    }

    return prefix[right + 1] - prefix[left];
}

const numbers = [2, 4, 6, 8, 10];

const prefix = buildPrefixSum(numbers);

console.log(prefix);
// [0, 2, 6, 12, 20, 30]

console.log(rangeSum(prefix, 1, 3));
// 18
```

**Why is this approach useful?**

We do not need a separate condition for `left === 0`.

This is a common implementation pattern in DSA problems.

---

## 7. Find the Equilibrium Index

### What is an Equilibrium Index?

An equilibrium index is an index where the sum of all elements on the left equals the sum of all elements on the right.

The element at the equilibrium index is excluded from both sums.

### Example

```javascript
const numbers = [1, 3, 5, 2, 2];
```

At index `2`:

```text
Left Sum  = 1 + 3 = 4

Right Sum = 2 + 2 = 4
```

Therefore, the equilibrium index is `2`.

### Implementation

```javascript
function findEquilibriumIndex(arr) {
    let totalSum = 0;

    for (let i = 0; i < arr.length; i++) {
        totalSum += arr[i];
    }

    let leftSum = 0;

    for (let i = 0; i < arr.length; i++) {
        const rightSum = totalSum - leftSum - arr[i];

        if (leftSum === rightSum) {
            return i;
        }

        leftSum += arr[i];
    }

    return -1;
}

const numbers = [1, 3, 5, 2, 2];

console.log(findEquilibriumIndex(numbers));
// 2
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 8. Prefix Sum With Negative Numbers

Prefix Sum also works with negative numbers.

### Example

```javascript
const numbers = [3, -2, 5, -1, 6];
```

Prefix Sum:

```text
[3, 1, 6, 5, 11]
```

The formula remains the same.

For the range from index `1` to index `3`:

```text
Original elements:

[-2, 5, -1]

Sum = -2 + 5 - 1

Sum = 2
```

Using Prefix Sum:

```text
prefix[3] - prefix[0]

5 - 3 = 2
```

**Important:** Prefix Sum works with positive numbers, negative numbers, and zero.

---

## 9. Subarray Sum Equals K

This is one of the most important Prefix Sum interview problems.

### Problem

Given an array of integers and a target K, find the total number of contiguous subarrays whose sum equals K.

### Example

```javascript
const numbers = [1, 2, 3];
const k = 3;
```

Valid subarrays:

```text
[1, 2] = 3

[3] = 3
```

Expected output:

```text
2
```

### Brute Force Approach

```javascript
function subarraySumBruteForce(arr, k) {
    let count = 0;

    for (let i = 0; i < arr.length; i++) {
        let sum = 0;

        for (let j = i; j < arr.length; j++) {
            sum += arr[j];

            if (sum === k) {
                count++;
            }
        }
    }

    return count;
}

console.log(subarraySumBruteForce([1, 2, 3], 3));
// 2
```

**Time Complexity:** O(n²)

### Optimized Prefix Sum + Hash Map

```javascript
function subarraySum(arr, k) {
    const prefixCount = new Map();

    prefixCount.set(0, 1);

    let prefixSum = 0;
    let count = 0;

    for (let i = 0; i < arr.length; i++) {
        prefixSum += arr[i];

        const required = prefixSum - k;

        if (prefixCount.has(required)) {
            count += prefixCount.get(required);
        }

        prefixCount.set(
            prefixSum,
            (prefixCount.get(prefixSum) || 0) + 1
        );
    }

    return count;
}

console.log(subarraySum([1, 2, 3], 3));
// 2

console.log(subarraySum([1, 1, 1], 2));
// 2
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

### How Does It Work?

The important formula is:

```text
Current Prefix Sum - Previous Prefix Sum = K
```

Rearranging:

```text
Previous Prefix Sum = Current Prefix Sum - K
```

We store previous prefix sums and their frequencies in a Map.

Whenever the required previous prefix sum exists, we add its frequency to the answer.

**Important:** Initializing the map with `prefixCount.set(0, 1)` handles subarrays that start at index `0`.

---

## 10. Find the Longest Subarray With Sum K

### Problem

Given an array of integers and a target K, find the length of the longest contiguous subarray whose sum equals K.

This approach works with positive and negative numbers.

### Example

```javascript
const numbers = [10, 5, 2, 7, 1, -10];
const k = 15;
```

Expected output:

```text
6
```

The entire array sums to 15.

### Implementation

```javascript
function longestSubarraySumK(arr, k) {
    const firstOccurrence = new Map();

    let prefixSum = 0;
    let maxLength = 0;

    for (let i = 0; i < arr.length; i++) {
        prefixSum += arr[i];

        if (prefixSum === k) {
            maxLength = i + 1;
        }

        const required = prefixSum - k;

        if (firstOccurrence.has(required)) {
            const length = i - firstOccurrence.get(required);

            maxLength = Math.max(maxLength, length);
        }

        // Store only the first occurrence.
        if (!firstOccurrence.has(prefixSum)) {
            firstOccurrence.set(prefixSum, i);
        }
    }

    return maxLength;
}

const numbers = [10, 5, 2, 7, 1, -10];

console.log(longestSubarraySumK(numbers, 15));
// 6
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 11. Find Whether an Array Contains a Subarray With Sum Zero

### Problem

Check whether an array contains a non-empty contiguous subarray whose sum is zero.

### Example

```javascript
const numbers = [4, 2, -3, 1, 6];
```

Expected output:

```text
true
```

Because:

```text
[2, -3, 1] = 0
```

### Implementation

```javascript
function hasZeroSumSubarray(arr) {
    const seen = new Set();

    let prefixSum = 0;

    for (let i = 0; i < arr.length; i++) {
        prefixSum += arr[i];

        if (prefixSum === 0 || seen.has(prefixSum)) {
            return true;
        }

        seen.add(prefixSum);
    }

    return false;
}

console.log(hasZeroSumSubarray([4, 2, -3, 1, 6]));
// true

console.log(hasZeroSumSubarray([1, 2, 3]));
// false
```

### Explanation

If the same prefix sum occurs twice, the elements between those positions have a sum of zero.

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 12. Two-Dimensional Prefix Sum (Matrix)

Prefix Sum can also be applied to 2D arrays or matrices.

It helps calculate the sum of a rectangular region efficiently.

### Example

```javascript
const matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];
```

### Build a 2D Prefix Sum Matrix

We create an extra row and column filled with zeroes.

```javascript
function build2DPrefixSum(matrix) {
    const rows = matrix.length;
    const cols = matrix[0].length;

    const prefix = Array.from(
        { length: rows + 1 },
        () => new Array(cols + 1).fill(0)
    );

    for (let i = 1; i <= rows; i++) {
        for (let j = 1; j <= cols; j++) {
            prefix[i][j] =
                matrix[i - 1][j - 1] +
                prefix[i - 1][j] +
                prefix[i][j - 1] -
                prefix[i - 1][j - 1];
        }
    }

    return prefix;
}

const matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

console.log(build2DPrefixSum(matrix));
```

### Query the Sum of a Rectangle

The coordinates below are zero-based and inclusive.

```javascript
function sumRegion(prefix, row1, col1, row2, col2) {
    return (
        prefix[row2 + 1][col2 + 1] -
        prefix[row1][col2 + 1] -
        prefix[row2 + 1][col1] +
        prefix[row1][col1]
    );
}

const prefix = build2DPrefixSum(matrix);

console.log(sumRegion(prefix, 0, 0, 1, 1));
// 12
```

The selected rectangle is:

```text
1  2
4  5

Sum = 1 + 2 + 4 + 5 = 12
```

**Time Complexity:**

- Building the matrix: O(rows × columns).
- Each rectangle query: O(1).

**Space Complexity:** O(rows × columns).

---

## 13. Difference Array Basics

A Difference Array is a technique related to Prefix Sum.

It is useful when we need to perform multiple range updates efficiently.

### Problem

Given an array, add a value to every element between two indexes.

For example:

```javascript
const arr = [1, 2, 3, 4, 5];
```

Add `10` to indexes `1` through `3`.

Expected result:

```text
[1, 12, 13, 14, 5]
```

### Difference Array Approach

```javascript
function rangeUpdates(arr, updates) {
    const n = arr.length;

    const diff = new Array(n + 1).fill(0);

    for (let i = 0; i < n; i++) {
        diff[i] = arr[i] - (i > 0 ? arr[i - 1] : 0);
    }

    for (const [left, right, value] of updates) {
        diff[left] += value;
        diff[right + 1] -= value;
    }

    const result = new Array(n);

    let current = 0;

    for (let i = 0; i < n; i++) {
        current += diff[i];
        result[i] = current;
    }

    return result;
}

const numbers = [1, 2, 3, 4, 5];

const updates = [
    [1, 3, 10]
];

console.log(rangeUpdates(numbers, updates));
// [1, 12, 13, 14, 5]
```

### Explanation

For every range update:

```text
diff[left] += value

diff[right + 1] -= value
```

After processing all updates, calculate the prefix sum of the difference array to get the final values.

**Time Complexity:** O(n + q), where q is the number of range updates.

**Space Complexity:** O(n).

---

## 14. Prefix Sum vs Sliding Window

Both techniques are useful for array and subarray problems, but they solve different types of problems.

| Feature | Prefix Sum | Sliding Window |
|---|---|---|
| Main Idea | Store cumulative sums | Maintain a moving range |
| Extra Storage | Usually O(n) | Often O(1) |
| Range Sum Query | O(1) after preprocessing | Depends on window |
| Negative Numbers | Supported | Some sum-window patterns are restricted |
| Common Use | Range queries, subarray sums | Contiguous windows |
| Preprocessing | Usually required | Usually not required |

### When Should You Use Prefix Sum?

- Multiple range-sum queries.
- Subarray sum equals K.
- Longest subarray with a given sum.
- Problems involving positive and negative values.

### When Should You Use Sliding Window?

- Maximum sum of K consecutive elements.
- Minimum size subarray with a target sum, under suitable assumptions.
- Longest substring without repeating characters.
- Contiguous ranges with a window condition.

---

## 15. Time and Space Complexity

| Problem | Time Complexity | Space Complexity |
|---|---|---|
| Build Prefix Sum | O(n) | O(n) |
| Range Sum Query | O(1) | O(1) per query |
| Equilibrium Index | O(n) | O(1) |
| Subarray Sum Equals K | O(n) average | O(n) |
| Longest Subarray Sum K | O(n) average | O(n) |
| Zero Sum Subarray | O(n) average | O(n) |
| Build 2D Prefix Sum | O(rows × columns) | O(rows × columns) |
| 2D Range Query | O(1) | O(1) per query |
| Difference Array Updates | O(n + q) | O(n) |

---

## 16. Advantages of Prefix Sum

1. Makes repeated range-sum queries efficient.
2. Reduces repeated calculations.
3. Works with negative numbers.
4. Useful for many subarray problems.
5. Can be extended to 2D matrices.
6. Combines effectively with Hash Maps.

## 17. Disadvantages of Prefix Sum

1. Usually requires additional memory.
2. Initial preprocessing is required.
3. Updating original array elements can make the prefix array outdated.
4. More advanced prefix-sum problems require Hash Maps and additional logic.

---

## 18. Important Interview Questions

### Q1. What is Prefix Sum?

Prefix Sum stores cumulative sums of array elements so that range sums can be calculated efficiently.

### Q2. What is the Prefix Sum formula?

```text
prefix[i] = prefix[i - 1] + arr[i]
```

### Q3. How do you calculate a range sum?

For an inclusive range:

```text
If left === 0:

Sum = prefix[right]

Otherwise:

Sum = prefix[right] - prefix[left - 1]
```

### Q4. What is the time complexity of building a Prefix Sum array?

O(n).

### Q5. What is the time complexity of a range-sum query after preprocessing?

O(1).

### Q6. Can Prefix Sum work with negative numbers?

Yes. Prefix Sum works with positive numbers, negative numbers, and zero.

### Q7. What is Subarray Sum Equals K?

It is a problem that asks us to count contiguous subarrays whose sum equals a given target.

### Q8. Why do we use a Hash Map with Prefix Sum?

A Hash Map stores previous prefix sums and their frequencies, helping us count or locate subarrays efficiently.

### Q9. Why initialize the Hash Map with `0: 1`?

It handles subarrays that start at index `0`.

### Q10. What is a Difference Array?

A Difference Array efficiently represents range updates so that multiple additions can be processed without updating every element individually.

---

## 19. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Build a Prefix Sum array.
2. Find the sum of elements between two indexes.
3. Find the equilibrium index.
4. Find the sum of all elements in an array.
5. Find the prefix sum of an array containing negative numbers.

### Intermediate Level

6. Count subarrays whose sum equals K.
7. Find the longest subarray whose sum equals K.
8. Check whether a zero-sum subarray exists.
9. Find the number of subarrays with an even sum.
10. Answer multiple range-sum queries efficiently.

### Challenge Level

11. Maximum size subarray sum equals K.
12. Count subarrays with XOR equal to K.
13. Find the number of subarrays divisible by K.
14. Range Sum Query 2D – Immutable.
15. Corporate Flight Bookings using Difference Array.

---

## 20. Key Takeaways

- Prefix Sum stores cumulative sums.
- It helps calculate range sums in O(1) after preprocessing.
- Building a Prefix Sum array takes O(n) time.
- Prefix Sum works with negative numbers.
- Prefix Sum combined with Hash Maps solves many subarray problems.
- A zero-initialized extra prefix element simplifies range queries.
- Difference Arrays help process multiple range updates.
- 2D Prefix Sum is useful for matrix range queries.

---

## 21. Quick Revision

### Build Prefix Sum

```javascript
function buildPrefixSum(arr) {
    const prefix = new Array(arr.length + 1).fill(0);

    for (let i = 0; i < arr.length; i++) {
        prefix[i + 1] = prefix[i] + arr[i];
    }

    return prefix;
}

const numbers = [2, 4, 6, 8, 10];

const prefix = buildPrefixSum(numbers);

console.log(prefix);
// [0, 2, 6, 12, 20, 30]
```

### Range Sum Query

```javascript
function rangeSum(prefix, left, right) {
    return prefix[right + 1] - prefix[left];
}

console.log(rangeSum(prefix, 1, 3));
// 18
```

### Subarray Sum Equals K

```javascript
function subarraySum(arr, k) {
    const map = new Map();

    map.set(0, 1);

    let prefixSum = 0;
    let count = 0;

    for (const num of arr) {
        prefixSum += num;

        const required = prefixSum - k;

        count += map.get(required) || 0;

        map.set(
            prefixSum,
            (map.get(prefixSum) || 0) + 1
        );
    }

    return count;
}

console.log(subarraySum([1, 2, 3], 3));
// 2
```

### Quick Reference

| Concept | Complexity / Detail |
|---|---|
| Build Prefix Sum | O(n) |
| Range Sum Query | O(1) |
| Subarray Sum Equals K | O(n) average |
| Longest Subarray Sum K | O(n) average |
| Prefix Sum Space | O(n) |
| Difference Array | Efficient range updates |
| Negative Numbers | Supported |

---
