
# Part 24 – Two Pointers Technique

## 1. What is the Two Pointers Technique?

The Two Pointers Technique is an algorithmic approach that uses two variables (pointers) to traverse an array or string.

Instead of using nested loops, we use two pointers to examine elements from different positions.

The pointers can move:
- Towards each other.
- In the same direction.
- At different speeds.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

let left = 0;
let right = numbers.length - 1;
```

Here:

- `left` starts at index `0`.
- `right` starts at the last index.
- Both pointers move towards each other.

### Visual Representation

```text
Array: [10, 20, 30, 40, 50]

        L              R
        ↓              ↓
       10   20   30   40   50

After moving:

            L       R
            ↓       ↓
       10   20   30   40   50
```

---

## 2. Why Do We Use Two Pointers?

Consider a problem where we need to find two numbers whose sum equals a target.

A simple nested-loop solution checks every possible pair.

This takes O(n²) time.

Using two pointers on a sorted array, we can solve the same problem in O(n) time.

### Benefits

1. Reduces unnecessary comparisons.
2. Often improves time complexity.
3. Uses less additional memory.
4. Useful for sorted arrays and strings.
5. Helps solve many coding interview problems.

---

## 3. Types of Two Pointers

There are three common patterns.

### Type 1: Opposite Direction Pointers

One pointer starts at the beginning, and another starts at the end.

```javascript
let left = 0;
let right = arr.length - 1;
```

Useful for:
- Reversing an array.
- Checking palindromes.
- Finding pairs in sorted arrays.
- Container With Most Water.

### Type 2: Same Direction Pointers

Both pointers move from left to right, but at different positions.

```javascript
let slow = 0;
let fast = 0;
```

Useful for:
- Removing duplicates.
- Moving zeroes.
- Removing elements.
- Finding unique elements.

### Type 3: Fast and Slow Pointers

Two pointers move at different speeds.

```javascript
let slow = 0;
let fast = 1;
```

Useful for:
- Detecting cycles in linked lists.
- Finding the middle of a linked list.
- Finding repeated patterns.

---

## 4. Reverse an Array Using Two Pointers

This is one of the simplest Two Pointers problems.

### Problem

Reverse an array without creating another array.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];
```

Expected output:

```text
[50, 40, 30, 20, 10]
```

### Implementation

```javascript
function reverseArray(arr) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const temp = arr[left];

        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }

    return arr;
}

const numbers = [10, 20, 30, 40, 50];

console.log(reverseArray(numbers));
// [50, 40, 30, 20, 10]
```

### Explanation

1. Initialize `left` at the first index.
2. Initialize `right` at the last index.
3. Swap the elements at both positions.
4. Move `left` forward.
5. Move `right` backward.
6. Continue until the pointers meet or cross.

### Dry Run

```text
Original:
[10, 20, 30, 40, 50]

Step 1:
Swap 10 and 50

[50, 20, 30, 40, 10]

Step 2:
Swap 20 and 40

[50, 40, 30, 20, 10]

Step 3:
Pointers meet at 30.

Final:
[50, 40, 30, 20, 10]
```

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space.

Note: This solution modifies the original array.

---

## 5. Find a Pair With a Given Sum

### Problem

Given a sorted array and a target value, find two numbers whose sum equals the target.

### Example

```javascript
const numbers = [1, 2, 4, 6, 8, 9];
const target = 10;
```

Expected result:

```text
[2, 8]
```

### Implementation

```javascript
function findPair(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const sum = arr[left] + arr[right];

        if (sum === target) {
            return [arr[left], arr[right]];
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return null;
}

const numbers = [1, 2, 4, 6, 8, 9];

console.log(findPair(numbers, 10));
// [2, 8]
```

### Explanation

- If the sum equals the target, return the pair.
- If the sum is smaller than the target, move `left` forward to increase the sum.
- If the sum is larger than the target, move `right` backward to decrease the sum.

**Important:** This approach requires the array to be sorted in ascending order.

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space, excluding the returned pair.

---

## 6. Check Whether a String Is a Palindrome

### What is a Palindrome?

A palindrome is a word, number, or sequence that reads the same forward and backward.

Examples:

```text
madam
level
racecar
121
```

### Problem

Check whether a string is a palindrome using two pointers.

### Implementation

```javascript
function isPalindrome(str) {
    let left = 0;
    let right = str.length - 1;

    while (left < right) {
        if (str[left] !== str[right]) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}

console.log(isPalindrome("madam"));
// true

console.log(isPalindrome("hello"));
// false
```

### Explanation

1. Start one pointer from the beginning.
2. Start another pointer from the end.
3. Compare both characters.
4. If they are different, return `false`.
5. Move both pointers towards the center.
6. If all comparisons match, return `true`.

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space.

Note: This implementation is case-sensitive and considers spaces and punctuation.

---

## 7. Remove Duplicates From a Sorted Array

### Problem

Given a sorted array, remove duplicate values in place and return the number of unique elements.

### Example

```javascript
const numbers = [1, 1, 2, 2, 3, 4, 4, 5];
```

Expected unique values:

```text
[1, 2, 3, 4, 5]
```

### Implementation

```javascript
function removeDuplicates(arr) {
    if (arr.length === 0) {
        return 0;
    }

    let slow = 0;

    for (let fast = 1; fast < arr.length; fast++) {
        if (arr[fast] !== arr[slow]) {
            slow++;

            arr[slow] = arr[fast];
        }
    }

    return slow + 1;
}

const numbers = [1, 1, 2, 2, 3, 4, 4, 5];

const uniqueCount = removeDuplicates(numbers);

console.log(uniqueCount);
// 5

console.log(numbers.slice(0, uniqueCount));
// [1, 2, 3, 4, 5]
```

### Explanation

- `slow` points to the last unique element.
- `fast` scans the remaining elements.
- When a new unique value is found, move `slow` forward.
- Copy the new value into the `slow` position.
- Return the total number of unique elements.

**Important:** The array is modified in place. Elements beyond the returned count are not part of the valid result.

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space.

---

## 8. Move All Zeroes to the End

### Problem

Move all zeroes to the end of an array while maintaining the relative order of non-zero elements.

### Example

```javascript
const numbers = [0, 1, 0, 3, 12];
```

Expected output:

```text
[1, 3, 12, 0, 0]
```

### Implementation

```javascript
function moveZeroes(arr) {
    let slow = 0;

    for (let fast = 0; fast < arr.length; fast++) {
        if (arr[fast] !== 0) {
            const temp = arr[slow];

            arr[slow] = arr[fast];
            arr[fast] = temp;

            slow++;
        }
    }

    return arr;
}

const numbers = [0, 1, 0, 3, 12];

console.log(moveZeroes(numbers));
// [1, 3, 12, 0, 0]
```

### Explanation

- `fast` scans every element.
- `slow` tracks the next position where a non-zero value should be placed.
- When a non-zero value is found, swap it with the value at `slow`.
- Increment `slow`.

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space.

---

## 9. Find Two Numbers With a Target Difference

### Problem

Given a sorted array and a target difference, find two numbers whose absolute difference equals the target.

### Example

```javascript
const numbers = [1, 3, 5, 8, 10];
const target = 2;
```

Expected result:

```text
[1, 3]
```

### Implementation

```javascript
function findPairWithDifference(arr, target) {
    let left = 0;
    let right = 1;

    while (right < arr.length) {
        if (left === right) {
            right++;
            continue;
        }

        const difference = arr[right] - arr[left];

        if (difference === target) {
            return [arr[left], arr[right]];
        }

        if (difference < target) {
            right++;
        } else {
            left++;
        }
    }

    return null;
}

const numbers = [1, 3, 5, 8, 10];

console.log(findPairWithDifference(numbers, 2));
// [1, 3]
```

**Time Complexity:** O(n)

**Space Complexity:** O(1) auxiliary space.

This implementation assumes the array is sorted in ascending order and the target difference is non-negative.

---

## 10. Find the Intersection of Two Sorted Arrays

### Problem

Find the common elements between two sorted arrays.

### Example

```javascript
const arr1 = [1, 2, 3, 4, 5];
const arr2 = [2, 4, 6, 8];
```

Expected output:

```text
[2, 4]
```

### Implementation

```javascript
function intersection(arr1, arr2) {
    let i = 0;
    let j = 0;

    const result = [];

    while (i < arr1.length && j < arr2.length) {
        if (arr1[i] === arr2[j]) {
            result.push(arr1[i]);

            i++;
            j++;
        } else if (arr1[i] < arr2[j]) {
            i++;
        } else {
            j++;
        }
    }

    return result;
}

const arr1 = [1, 2, 3, 4, 5];
const arr2 = [2, 4, 6, 8];

console.log(intersection(arr1, arr2));
// [2, 4]
```

### Explanation

- `i` traverses the first array.
- `j` traverses the second array.
- If both values match, add the value to the result.
- If the first value is smaller, move `i`.
- Otherwise, move `j`.

**Time Complexity:** O(n + m)

**Space Complexity:** O(k) for the result, where `k` is the number of matching elements.

This implementation assumes both arrays are sorted in ascending order. It preserves duplicate matches according to their occurrences in both arrays.

---

## 11. Check Whether Two Strings Are Anagrams

### What is an Anagram?

Two strings are anagrams if they contain the same characters with the same frequency, regardless of their order.

Example:

```text
listen
silent
```

Both contain the same characters.

### Implementation Using Two Pointers

```javascript
function isAnagram(str1, str2) {
    if (str1.length !== str2.length) {
        return false;
    }

    const arr1 = str1.split("").sort();
    const arr2 = str2.split("").sort();

    let left = 0;

    while (left < arr1.length) {
        if (arr1[left] !== arr2[left]) {
            return false;
        }

        left++;
    }

    return true;
}

console.log(isAnagram("listen", "silent"));
// true

console.log(isAnagram("hello", "world"));
// false
```

### Explanation

1. Check whether both strings have equal lengths.
2. Convert both strings into character arrays.
3. Sort both arrays.
4. Compare corresponding characters.
5. If every character matches, they are anagrams.

**Time Complexity:** O(n log n), because sorting takes O(n log n).

**Space Complexity:** O(n) for the sorted character arrays.

Note: This example is case-sensitive and treats spaces as characters.

---

## 12. Find the Container With Most Water

This is a popular interview problem that uses two pointers.

### Problem

Given an array representing vertical line heights, find two lines that can hold the maximum amount of water.

### Example

```javascript
const heights = [1, 8, 6, 2, 5, 4, 8, 3, 7];
```

### Formula

```text
Area = Width × Height

Width = right - left

Height = Math.min(heights[left], heights[right])
```

### Implementation

```javascript
function maxArea(heights) {
    let left = 0;
    let right = heights.length - 1;

    let maxWater = 0;

    while (left < right) {
        const width = right - left;

        const height = Math.min(
            heights[left],
            heights[right]
        );

        const area = width * height;

        maxWater = Math.max(maxWater, area);

        if (heights[left] < heights[right]) {
            left++;
        } else {
            right--;
        }
    }

    return maxWater;
}

const heights = [1, 8, 6, 2, 5, 4, 8, 3, 7];

console.log(maxArea(heights));
// 49
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 13. Fast and Slow Pointers

Fast and Slow Pointers is another important pattern.

Two pointers move through a data structure at different speeds.

For example:

```javascript
let slow = 0;
let fast = 0;
```

In linked lists, the slow pointer usually moves one node at a time, while the fast pointer moves two nodes at a time.

### Common Applications

1. Finding the middle of a linked list.
2. Detecting cycles in a linked list.
3. Finding the starting point of a cycle.
4. Detecting repeated patterns.

We will explore linked-list-specific applications in the Linked List section of the DSA course.

---

## 14. Time and Space Complexity

The complexity depends on how the pointers move and how much additional memory is used.

| Problem | Time Complexity | Auxiliary Space |
|---|---|---|
| Reverse Array | O(n) | O(1) |
| Pair With Target Sum | O(n) | O(1) |
| Palindrome Check | O(n) | O(1) |
| Remove Duplicates | O(n) | O(1) |
| Move Zeroes | O(n) | O(1) |
| Pair With Difference | O(n) | O(1) |
| Intersection of Arrays | O(n + m) | O(k) |
| Anagram Check Using Sorting | O(n log n) | O(n) |
| Container With Most Water | O(n) | O(1) |

**Important:** Two Pointers does not automatically guarantee O(n) time. Complexity depends on the operations performed and pointer movement.

---

## 15. Advantages of Two Pointers

1. Often reduces time complexity.
2. Avoids unnecessary nested loops.
3. Can solve problems using constant auxiliary space.
4. Useful for sorted arrays and strings.
5. Commonly used in coding interviews.

## 16. Disadvantages of Two Pointers

1. Some approaches require sorted data.
2. Pointer movement logic can be difficult initially.
3. Not every array problem can be solved using this technique.
4. Incorrect pointer movement can skip valid answers.
5. Some variations require additional memory.

---

## 17. Two Pointers vs Nested Loops

Consider finding a pair with a target sum in a sorted array.

### Nested Loop Approach

```javascript
function findPairBruteForce(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        for (let j = i + 1; j < arr.length; j++) {
            if (arr[i] + arr[j] === target) {
                return [arr[i], arr[j]];
            }
        }
    }

    return null;
}
```

**Time Complexity:** O(n²)

### Two Pointers Approach

```javascript
function findPairOptimized(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const sum = arr[left] + arr[right];

        if (sum === target) {
            return [arr[left], arr[right]];
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return null;
}
```

**Time Complexity:** O(n)

### Comparison

| Approach | Time Complexity |
|---|---|
| Nested Loops | O(n²) |
| Two Pointers | O(n) |

The Two Pointers approach is more efficient for this sorted-array problem.

---

## 18. Important Interview Questions

### Q1. What is the Two Pointers Technique?

It is an algorithmic technique that uses two indexes or pointers to traverse a data structure efficiently.

### Q2. What are the common types of Two Pointers?

- Opposite Direction Pointers.
- Same Direction Pointers.
- Fast and Slow Pointers.

### Q3. Does Two Pointers always require a sorted array?

No. Some problems require sorted data, while others, such as reversing an array or checking a palindrome, do not.

### Q4. What is the time complexity of Two Pointers?

It depends on the problem. Many common implementations take O(n) time.

### Q5. How can Two Pointers optimize a nested-loop solution?

By moving pointers according to the problem's conditions, we can often avoid checking every possible pair.

### Q6. What is the difference between Two Pointers and Sliding Window?

Two Pointers is a general technique using two indexes. Sliding Window is a related pattern that maintains a continuous range of elements using boundary pointers.

### Q7. Can Two Pointers be used with strings?

Yes. It is useful for palindrome checks, reversing strings, and comparing character sequences.

### Q8. What is the Fast and Slow Pointers technique?

It uses two pointers moving at different speeds, commonly used in linked-list problems.

### Q9. What is the auxiliary space complexity when reversing an array using Two Pointers?

O(1), because the operation uses only a temporary variable and two indexes.

### Q10. When should we consider using Two Pointers?

When a problem involves arrays, strings, pairs, comparisons, or traversal from different positions, Two Pointers may be a useful approach.

---

## 19. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Reverse an array using Two Pointers.
2. Check whether a string is a palindrome.
3. Find two numbers with a target sum in a sorted array.
4. Remove duplicates from a sorted array.
5. Move all zeroes to the end.

### Intermediate Level

6. Find the first and last occurrence of a target.
7. Find a pair with a given difference.
8. Find the intersection of two sorted arrays.
9. Merge two sorted arrays.
10. Check whether two strings are anagrams.

### Challenge Level

11. Container With Most Water.
12. 3Sum.
13. 4Sum.
14. Trapping Rain Water.
15. Remove Nth Node From End of List.

---

## 20. Key Takeaways

- Two Pointers uses two indexes to traverse a data structure.
- It is commonly used with arrays and strings.
- Opposite-direction pointers move towards each other.
- Same-direction pointers move through the array.
- Fast and Slow Pointers move at different speeds.
- It can often reduce O(n²) solutions to O(n).
- Many Two Pointers solutions use O(1) auxiliary space.
- Sorted arrays are especially useful for pair-search problems.
- Correct pointer movement is the key to solving these problems.

---

## 21. Quick Revision

### Reverse an Array

```javascript
function reverseArray(arr) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        [arr[left], arr[right]] = [arr[right], arr[left]];

        left++;
        right--;
    }

    return arr;
}

console.log(reverseArray([10, 20, 30, 40, 50]));
// [50, 40, 30, 20, 10]
```

### Find a Pair With Target Sum

```javascript
function findPair(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const sum = arr[left] + arr[right];

        if (sum === target) {
            return [arr[left], arr[right]];
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return null;
}

console.log(findPair([1, 2, 4, 6, 8, 9], 10));
// [2, 8]
```

### Quick Reference

| Concept | Description |
|---|---|
| Two Pointers | Uses two indexes |
| Left Pointer | Usually starts at the beginning |
| Right Pointer | Usually starts at the end |
| Fast Pointer | Moves faster than the slow pointer |
| Common Time Complexity | O(n) |
| Common Auxiliary Space | O(1) |
| Main Applications | Arrays, Strings, Linked Lists |

---

