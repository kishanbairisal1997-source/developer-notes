
# Part 25 – Sliding Window Technique

## 1. What is Sliding Window?

Sliding Window is an algorithmic technique used to process a continuous portion of an array or string.

Instead of recalculating values for every possible subarray, we maintain a window and move it through the data.

A window represents a range of elements.

### Example

Consider this array:

```javascript
const numbers = [2, 1, 5, 1, 3, 2];
```

Suppose we want to find the maximum sum of any subarray containing 3 consecutive elements.

The possible windows are:

```text
Window 1: [2, 1, 5] = 8
Window 2:    [1, 5, 1] = 7
Window 3:       [5, 1, 3] = 9
Window 4:          [1, 3, 2] = 6
```

Maximum sum = 9.

Instead of calculating every window from scratch, Sliding Window reuses the previous window's sum.

---

## 2. Why Do We Use Sliding Window?

Consider an array with 1,000 elements.

If we calculate every possible subarray sum independently, we may perform many repeated operations.

Sliding Window avoids unnecessary calculations by:

1. Maintaining a current window.
2. Adding the newly included element.
3. Removing the element that leaves the window.
4. Updating the result.

### Benefits

- Reduces repeated calculations.
- Often improves O(n²) solutions to O(n).
- Useful for arrays and strings.
- Helps solve contiguous subarray and substring problems.
- Can use constant auxiliary space in many problems.

---

## 3. Types of Sliding Window

There are two major types.

### Type 1: Fixed-Size Sliding Window

The window size remains constant.

Example:

Find the maximum sum of 3 consecutive elements.

```text
Array: [2, 1, 5, 1, 3, 2]

Window size = 3

[2, 1, 5]  1   3   2
 2  [1, 5, 1]  3   2
 2   1  [5, 1, 3]  2
 2   1   5  [1, 3, 2]
```

Common applications:

- Maximum sum of K consecutive elements.
- Average of every subarray of size K.
- First negative number in every window of size K.
- Maximum value in every window.

### Type 2: Variable-Size Sliding Window

The window size changes according to a condition.

Example:

Find the smallest subarray whose sum is greater than or equal to a target.

Common applications:

- Minimum size subarray sum.
- Longest substring without repeating characters.
- Longest subarray satisfying a condition.
- Smallest substring containing all required characters.

---

## 4. Fixed-Size Sliding Window – Maximum Sum of K Elements

### Problem

Given an array and a number K, find the maximum sum of K consecutive elements.

### Example

```javascript
const numbers = [2, 1, 5, 1, 3, 2];
const k = 3;
```

Expected output:

```text
9
```

Because:

```text
[2, 1, 5] = 8
[1, 5, 1] = 7
[5, 1, 3] = 9
[1, 3, 2] = 6
```

### Brute Force Approach

```javascript
function maxSumBruteForce(arr, k) {
    let maxSum = -Infinity;

    for (let i = 0; i <= arr.length - k; i++) {
        let currentSum = 0;

        for (let j = i; j < i + k; j++) {
            currentSum += arr[j];
        }

        maxSum = Math.max(maxSum, currentSum);
    }

    return maxSum;
}

console.log(maxSumBruteForce([2, 1, 5, 1, 3, 2], 3));
// 9
```

**Time Complexity:** O(n × k)

### Optimized Sliding Window Approach

```javascript
function maxSumSubarray(arr, k) {
    if (k <= 0 || k > arr.length) {
        return null;
    }

    let windowSum = 0;

    // Calculate the first window sum.
    for (let i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    let maxSum = windowSum;

    // Slide the window.
    for (let i = k; i < arr.length; i++) {
        windowSum += arr[i];
        windowSum -= arr[i - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}

const numbers = [2, 1, 5, 1, 3, 2];

console.log(maxSumSubarray(numbers, 3));
// 9
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

### Explanation

1. Calculate the sum of the first K elements.
2. Store it as the initial maximum sum.
3. Add the next element to the window.
4. Remove the element that is no longer inside the window.
5. Update the maximum sum.
6. Repeat until the array ends.

---

## 5. Dry Run – Fixed-Size Sliding Window

Array:

```javascript
const arr = [2, 1, 5, 1, 3, 2];
const k = 3;
```

### Initial Window

```text
[2, 1, 5]  1   3   2

Window Sum = 2 + 1 + 5 = 8
Maximum Sum = 8
```

### Step 1

Remove `2`, add `1`.

```text
 2  [1, 5, 1]  3   2

Window Sum = 8 - 2 + 1 = 7
Maximum Sum = 8
```

### Step 2

Remove `1`, add `3`.

```text
 2   1  [5, 1, 3]  2

Window Sum = 7 - 1 + 3 = 9
Maximum Sum = 9
```

### Step 3

Remove `5`, add `2`.

```text
 2   1   5  [1, 3, 2]

Window Sum = 9 - 5 + 2 = 6
Maximum Sum = 9
```

Final Answer:

```text
9
```

---

## 6. Find the Average of Every Subarray of Size K

### Problem

Given an array and K, calculate the average of every consecutive subarray of size K.

### Example

```javascript
const numbers = [1, 3, 2, 6, -1, 4, 1, 8, 2];
const k = 5;
```

Expected output:

```text
[2.2, 2.8, 2.4, 3.6, 2.8]
```

### Implementation

```javascript
function findAverages(arr, k) {
    if (k <= 0 || k > arr.length) {
        return [];
    }

    const result = [];

    let windowSum = 0;
    let windowStart = 0;

    for (let windowEnd = 0; windowEnd < arr.length; windowEnd++) {
        windowSum += arr[windowEnd];

        if (windowEnd >= k - 1) {
            result.push(windowSum / k);

            windowSum -= arr[windowStart];
            windowStart++;
        }
    }

    return result;
}

const numbers = [1, 3, 2, 6, -1, 4, 1, 8, 2];

console.log(findAverages(numbers, 5));
// [2.2, 2.8, 2.4, 3.6, 2.8]
```

**Time Complexity:** O(n)

**Space Complexity:** O(k) for the returned result.

---

## 7. Variable-Size Sliding Window – Minimum Size Subarray Sum

### Problem

Given an array of positive integers and a target sum, find the minimum length of a contiguous subarray whose sum is greater than or equal to the target.

Return `0` if no such subarray exists.

### Example

```javascript
const numbers = [2, 3, 1, 2, 4, 3];
const target = 7;
```

Expected output:

```text
2
```

Because:

```text
[4, 3] = 7
```

The minimum length is 2.

### Implementation

```javascript
function minSubArrayLength(target, arr) {
    let windowStart = 0;
    let windowSum = 0;

    let minLength = Infinity;

    for (let windowEnd = 0; windowEnd < arr.length; windowEnd++) {
        windowSum += arr[windowEnd];

        while (windowSum >= target) {
            const currentLength = windowEnd - windowStart + 1;

            minLength = Math.min(minLength, currentLength);

            windowSum -= arr[windowStart];
            windowStart++;
        }
    }

    return minLength === Infinity ? 0 : minLength;
}

const numbers = [2, 3, 1, 2, 4, 3];

console.log(minSubArrayLength(7, numbers));
// 2
```

### Explanation

1. Expand the window by moving `windowEnd`.
2. Add the new element to `windowSum`.
3. When the sum reaches the target, calculate the window length.
4. Update the minimum length.
5. Shrink the window from the left.
6. Continue while the sum still meets the target.

**Time Complexity:** O(n)

**Space Complexity:** O(1)

**Important:** This approach relies on positive array elements. With negative numbers, shrinking the window does not necessarily decrease its sum.

---

## 8. Longest Substring Without Repeating Characters

This is a very common interview problem.

### Problem

Given a string, find the length of the longest substring without repeating characters.

### Example

```javascript
const str = "abcabcbb";
```

Expected output:

```text
3
```

Because the longest substring without repeating characters is:

```text
"abc"
```

### Implementation Using Set

```javascript
function lengthOfLongestSubstring(str) {
    let left = 0;
    let maxLength = 0;

    const seen = new Set();

    for (let right = 0; right < str.length; right++) {
        while (seen.has(str[right])) {
            seen.delete(str[left]);
            left++;
        }

        seen.add(str[right]);

        maxLength = Math.max(
            maxLength,
            right - left + 1
        );
    }

    return maxLength;
}

console.log(lengthOfLongestSubstring("abcabcbb"));
// 3

console.log(lengthOfLongestSubstring("bbbbb"));
// 1

console.log(lengthOfLongestSubstring("pwwkew"));
// 3
```

### Explanation

- `left` represents the beginning of the window.
- `right` represents the end of the window.
- `seen` stores the characters currently inside the window.
- If a repeated character appears, remove characters from the left until the duplicate is removed.
- Update the maximum window length.

**Time Complexity:** O(n) average-case with JavaScript Set operations.

**Space Complexity:** O(min(n, character set size)).

---

## 9. Longest Subarray With Sum Less Than or Equal to K

### Problem

Given an array of positive integers and a target K, find the maximum length of a contiguous subarray whose sum is less than or equal to K.

### Example

```javascript
const numbers = [1, 2, 1, 0, 1, 1, 0];
const k = 4;
```

Expected output:

```text
5
```

One valid longest subarray is:

```text
[1, 0, 1, 1, 0]
```

Its sum is 3 and its length is 5.

### Implementation

```javascript
function longestSubarrayWithSumAtMostK(arr, k) {
    let left = 0;
    let windowSum = 0;
    let maxLength = 0;

    for (let right = 0; right < arr.length; right++) {
        windowSum += arr[right];

        while (windowSum > k) {
            windowSum -= arr[left];
            left++;
        }

        maxLength = Math.max(
            maxLength,
            right - left + 1
        );
    }

    return maxLength;
}

const numbers = [1, 2, 1, 0, 1, 1, 0];

console.log(longestSubarrayWithSumAtMostK(numbers, 4));
// 5
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

**Important:** This implementation assumes non-negative array elements.

---

## 10. Maximum Number in Every Sliding Window

### Problem

Given an array and a window size K, find the maximum element in every consecutive window.

### Example

```javascript
const numbers = [1, 3, -1, -3, 5, 3, 6, 7];
const k = 3;
```

Expected output:

```text
[3, 3, 5, 5, 6, 7]
```

This problem can be optimized using a **Monotonic Deque**.

A deque is a double-ended queue that allows insertion and removal from both ends.

### Implementation

```javascript
function maxSlidingWindow(arr, k) {
    if (k <= 0 || k > arr.length) {
        return [];
    }

    const deque = [];
    const result = [];

    for (let i = 0; i < arr.length; i++) {

        // Remove indexes outside the current window.
        while (deque.length && deque[0] <= i - k) {
            deque.shift();
        }

        // Remove smaller elements from the back.
        while (
            deque.length &&
            arr[deque[deque.length - 1]] <= arr[i]
        ) {
            deque.pop();
        }

        deque.push(i);

        // Add the maximum once the first window is complete.
        if (i >= k - 1) {
            result.push(arr[deque[0]]);
        }
    }

    return result;
}

const numbers = [1, 3, -1, -3, 5, 3, 6, 7];

console.log(maxSlidingWindow(numbers, 3));
// [3, 3, 5, 5, 6, 7]
```

**Important:** This educational implementation uses `shift()`, which moves the remaining array elements. Therefore, it does not guarantee O(n) total time in JavaScript.

For a truly O(n) implementation, use a deque with a head index or a dedicated deque data structure.

---

## 11. Sliding Window Using a Frequency Map

Some string problems require tracking how many times each character appears.

JavaScript provides `Map` to store character frequencies.

### Example: Check Whether a String Contains a Permutation

Given two strings, check whether the second string contains any permutation of the first string as a substring.

```javascript
function containsPermutation(s1, s2) {
    if (s1.length > s2.length) {
        return false;
    }

    const required = new Map();

    for (const char of s1) {
        required.set(
            char,
            (required.get(char) || 0) + 1
        );
    }

    const window = new Map();
    const k = s1.length;

    for (let i = 0; i < s2.length; i++) {
        const rightChar = s2[i];

        window.set(
            rightChar,
            (window.get(rightChar) || 0) + 1
        );

        if (i >= k) {
            const leftChar = s2[i - k];
            const count = window.get(leftChar);

            if (count === 1) {
                window.delete(leftChar);
            } else {
                window.set(leftChar, count - 1);
            }
        }

        if (i >= k - 1 && mapsEqual(required, window)) {
            return true;
        }
    }

    return false;
}

function mapsEqual(map1, map2) {
    if (map1.size !== map2.size) {
        return false;
    }

    for (const [key, value] of map1) {
        if (map2.get(key) !== value) {
            return false;
        }
    }

    return true;
}

console.log(containsPermutation("ab", "eidbaooo"));
// true

console.log(containsPermutation("ab", "eidboaoo"));
// false
```

This version compares the frequency maps for each complete window.

**Time Complexity:** O(n × k) in the worst case for this implementation, where k is the length of the first string.

**Space Complexity:** O(k) for the frequency maps.

An optimized implementation can maintain a running match count to achieve linear time for a fixed character set.

---

## 12. Fixed-Size vs Variable-Size Sliding Window

| Feature | Fixed-Size Window | Variable-Size Window |
|---|---|---|
| Window Size | Constant | Changes |
| Window Movement | One position at a time | Based on a condition |
| Common Loop | for loop | for + while |
| Example | Maximum sum of K elements | Minimum size subarray sum |
| Main Purpose | Process equal-sized ranges | Find the best valid range |

### Fixed-Size Pattern

```javascript
for (let right = 0; right < arr.length; right++) {
    windowSum += arr[right];

    if (right >= k - 1) {
        // Process complete window.

        windowSum -= arr[right - k + 1];
    }
}
```

### Variable-Size Pattern

```javascript
let left = 0;
let windowSum = 0;

for (let right = 0; right < arr.length; right++) {
    windowSum += arr[right];

    while (/* window condition is invalid */) {
        windowSum -= arr[left];
        left++;
    }

    // Process current valid window.
}
```

---

## 13. Sliding Window vs Two Pointers

Both techniques use pointers, but they are not exactly the same.

| Feature | Two Pointers | Sliding Window |
|---|---|---|
| Main Idea | Use two indexes | Maintain a continuous range |
| Window Required | Not Always | Yes |
| Common Movement | Opposite or same direction | Expand and shrink |
| Applications | Pair sum, palindrome | Subarray sum, substring |
| Time Complexity | Often O(n) | Often O(n) |

### Remember

Every Sliding Window approach uses boundaries or pointers to represent a range, but not every Two Pointers problem is a Sliding Window problem.

---

## 14. Time and Space Complexity

Complexity depends on the specific problem.

| Problem | Time Complexity | Auxiliary Space |
|---|---|---|
| Maximum Sum of K Elements | O(n) | O(1) |
| Average of Every K Elements | O(n) | O(k) for result |
| Minimum Size Subarray Sum | O(n) | O(1) |
| Longest Substring Without Repeating Characters | O(n) average | O(min(n, character set size)) |
| Longest Subarray With Sum At Most K | O(n) | O(1) |
| Maximum in Every Window | O(n) with efficient deque | O(k) |
| Permutation in String | O(n × k) in the shown implementation | O(k) |

---

## 15. Advantages of Sliding Window

1. Avoids repeated calculations.
2. Often reduces O(n²) solutions to O(n).
3. Works well with arrays and strings.
4. Useful for contiguous subarray problems.
5. Can use constant auxiliary space in many problems.

## 16. Disadvantages of Sliding Window

1. Not suitable for every array problem.
2. Some variable-size approaches require positive or non-negative numbers.
3. Window conditions can be difficult to design.
4. Frequency-based problems may require additional memory.
5. Incorrect shrinking or expanding logic can produce wrong answers.

---

## 17. Important Interview Questions

### Q1. What is Sliding Window?

Sliding Window is an algorithmic technique that maintains a continuous range of elements and moves that range through an array or string.

### Q2. What are the two main types of Sliding Window?

- Fixed-Size Sliding Window.
- Variable-Size Sliding Window.

### Q3. What is a fixed-size window?

A window that always contains a constant number of elements.

### Q4. What is a variable-size window?

A window that expands or shrinks according to a particular condition.

### Q5. What is the time complexity of Sliding Window?

Many common Sliding Window algorithms take O(n) time, but the complexity depends on the implementation.

### Q6. Why is Sliding Window more efficient than brute force?

It reuses information from the previous window instead of recalculating everything.

### Q7. What is the difference between a subarray and a subsequence?

A subarray contains consecutive elements. A subsequence preserves relative order but does not need to be consecutive.

### Q8. Can Sliding Window work with negative numbers?

Some Sliding Window algorithms can, but common variable-size sum techniques that shrink when the sum exceeds a target generally rely on non-negative values.

### Q9. What is a Monotonic Deque?

A deque that maintains elements in increasing or decreasing order to support efficient range queries.

### Q10. When should we use Sliding Window?

When a problem asks about contiguous subarrays or substrings, especially with a fixed size or a condition that determines the window boundaries.

---

## 18. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Find the maximum sum of K consecutive elements.
2. Find the average of every subarray of size K.
3. Find the minimum sum of K consecutive elements.
4. Find the first negative number in every window of size K.
5. Find the maximum number in every window of size K.

### Intermediate Level

6. Find the minimum size subarray with sum greater than or equal to a target.
7. Find the longest substring without repeating characters.
8. Find the longest subarray with sum less than or equal to K.
9. Check whether a string contains a permutation of another string.
10. Find the longest substring with at most K distinct characters.

### Challenge Level

11. Minimum Window Substring.
12. Sliding Window Maximum.
13. Longest Repeating Character Replacement.
14. Permutation in String.
15. Subarrays With K Different Integers.

---

## 19. Key Takeaways

- Sliding Window is used for continuous ranges of elements.
- There are two main types: fixed-size and variable-size.
- Fixed-size windows maintain a constant number of elements.
- Variable-size windows expand and shrink according to conditions.
- Sliding Window often reduces O(n²) solutions to O(n).
- Two pointers are commonly used to maintain the window boundaries.
- Positive or non-negative values are important assumptions in many sum-based variable-window problems.
- Frequency maps and deques help solve advanced Sliding Window problems.

---

## 20. Quick Revision

### Fixed-Size Sliding Window

```javascript
function maxSumSubarray(arr, k) {
    if (k <= 0 || k > arr.length) {
        return null;
    }

    let windowSum = 0;

    for (let i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    let maxSum = windowSum;

    for (let i = k; i < arr.length; i++) {
        windowSum += arr[i];
        windowSum -= arr[i - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}

console.log(maxSumSubarray([2, 1, 5, 1, 3, 2], 3));
// 9
```

### Variable-Size Sliding Window

```javascript
function minSubArrayLength(target, arr) {
    let left = 0;
    let sum = 0;
    let minLength = Infinity;

    for (let right = 0; right < arr.length; right++) {
        sum += arr[right];

        while (sum >= target) {
            minLength = Math.min(
                minLength,
                right - left + 1
            );

            sum -= arr[left];
            left++;
        }
    }

    return minLength === Infinity ? 0 : minLength;
}

console.log(minSubArrayLength(7, [2, 3, 1, 2, 4, 3]));
// 2
```

### Quick Reference

| Concept | Description |
|---|---|
| Sliding Window | Maintains a continuous range |
| Fixed Window | Constant window size |
| Variable Window | Dynamic window size |
| Expand Window | Move right pointer |
| Shrink Window | Move left pointer |
| Common Time Complexity | O(n) |
| Common Applications | Arrays and Strings |

---
