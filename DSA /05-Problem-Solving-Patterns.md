# Chapter 05: Problem-Solving Patterns

## 1. Introduction to Problem-Solving Patterns

In the previous chapter, we learned a five-step approach to solving coding problems.

Now, we will learn common problem-solving patterns that help us solve programming challenges more efficiently.

A problem-solving pattern is a reusable technique or blueprint that helps us approach a particular type of problem.

Instead of solving every problem from scratch, we identify the problem type and apply a suitable strategy.

### Why Are Problem-Solving Patterns Important?

- Help reduce unnecessary nested loops.
- Improve time and space complexity.
- Make code easier to understand.
- Help recognize similar problems.
- Improve coding interview performance.

**Important:** These patterns are not magic solutions for every problem. They are techniques that can help solve certain categories of problems.

## 2. Common Problem-Solving Patterns

Some commonly used patterns include:

| Pattern | Purpose |
|---|---|
| Frequency Counter | Count and compare occurrences of values |
| Multiple Pointers | Use multiple indexes to solve problems efficiently |
| Sliding Window | Work with a continuous subset of an array or string |
| Divide and Conquer | Break a problem into smaller subproblems |
| Dynamic Programming | Store results of overlapping subproblems |
| Greedy Algorithms | Make locally optimal choices |
| Backtracking | Explore possible solutions and undo choices when needed |

### What Will We Learn in This Section?

For each pattern, we will:

1. Understand the concept.
2. Identify the type of problems it solves.
3. Explore a basic or inefficient solution.
4. Implement an optimized solution.
5. Analyze time and space complexity.
6. Practice coding challenges.

---

# Part 1: Frequency Counter Pattern

## 3. What Is the Frequency Counter Pattern?

The Frequency Counter Pattern uses an object to count how many times values appear in an array or string.

It is useful when we need to compare multiple pieces of data based on their values and frequencies.

Instead of repeatedly searching through data using nested loops, we create a frequency counter object and use it for quick lookups.

### Common Use Cases

- Comparing two arrays.
- Checking whether two strings are anagrams.
- Finding duplicate values.
- Comparing occurrences of characters.
- Checking whether two collections contain matching values.

### Basic Example

```javascript
const numbers = [1, 2, 2, 3, 3, 3];

function countFrequency(arr) {
  const frequency = {};

  for (const value of arr) {
    frequency[value] = (frequency[value] || 0) + 1;
  }

  return frequency;
}

console.log(countFrequency(numbers));
```

**Output:**

```javascript
{
  1: 1,
  2: 2,
  3: 3
}
```

### How Does It Work?

1. Create an empty object.
2. Loop through the array.
3. Check whether the current value already exists.
4. If it exists, increase its count.
5. Otherwise, initialize its count to 1.
6. Return the frequency object.

### Time and Space Complexity

- **Time Complexity:** O(n) average.
- **Space Complexity:** O(k), where k is the number of distinct values.

The frequency counter avoids repeatedly searching the array.

---

## 4. Frequency Counter: Same Squared Values Problem

### Problem Statement

Write a function called `same()` that accepts two arrays.

The function should check whether every value in the first array has its squared value in the second array.

The frequency of values must also match.

The order of elements does not matter.

### Examples

```javascript
same([1, 2, 3, 2], [1, 4, 9, 4]);
// true

same([1, 2, 3], [1, 9]);
// false

same([1, 2, 1], [1, 4, 4]);
// false
```

### Understanding the Problem

Example:

```javascript
arr1 = [1, 2, 3, 2];

arr2 = [1, 4, 9, 4];
```

Square every value in the first array:

```javascript
1 * 1 = 1
2 * 2 = 4
3 * 3 = 9
2 * 2 = 4
```

The resulting array is:

```javascript
[1, 4, 9, 4]
```

This matches the second array, including the frequency of each value.

Therefore, the result is `true`.

## 5. Naive Solution – O(n²)

A straightforward approach is to:

1. Check whether both arrays have equal lengths.
2. Loop through the first array.
3. Find the square of each value in the second array using `indexOf()`.
4. If found, remove that element using `splice()`.
5. If an element is not found, return `false`.
6. If all elements match, return `true`.

### Code

```javascript
function same(arr1, arr2) {
  if (arr1.length !== arr2.length) {
    return false;
  }

  for (let i = 0; i < arr1.length; i++) {
    const correctIndex = arr2.indexOf(arr1[i] ** 2);

    if (correctIndex === -1) {
      return false;
    }

    arr2.splice(correctIndex, 1);
  }

  return true;
}

console.log(same([1, 2, 3, 2], [1, 4, 9, 4]));
// true
```

### Why Is This Approach Inefficient?

- `indexOf()` may scan the entire array.
- We perform a search for every element.
- `splice()` may also shift remaining elements.

**Time Complexity:** O(n²) worst case.

**Important:** This implementation modifies `arr2`. That may be undesirable if the original array must remain unchanged.

---

## 6. Optimized Solution Using Frequency Counter – O(n)

Instead of searching repeatedly, create two frequency counter objects.

### Approach

1. Check whether both arrays have equal lengths.
2. Create `frequencyCounter1` for the first array.
3. Create `frequencyCounter2` for the second array.
4. Count the occurrences of each value.
5. Loop through the first frequency counter.
6. Check whether the squared key exists in the second counter.
7. Compare the frequencies.
8. Return `true` if all checks pass.

### Optimized Code

```javascript
function same(arr1, arr2) {
  if (arr1.length !== arr2.length) {
    return false;
  }

  const frequencyCounter1 = {};
  const frequencyCounter2 = {};

  // Count values in the first array
  for (const value of arr1) {
    frequencyCounter1[value] =
      (frequencyCounter1[value] || 0) + 1;
  }

  // Count values in the second array
  for (const value of arr2) {
    frequencyCounter2[value] =
      (frequencyCounter2[value] || 0) + 1;
  }

  // Compare squared values and their frequencies
  for (const key in frequencyCounter1) {
    const squaredKey = Number(key) ** 2;

    if (!(squaredKey in frequencyCounter2)) {
      return false;
    }

    if (
      frequencyCounter2[squaredKey] !==
      frequencyCounter1[key]
    ) {
      return false;
    }
  }

  return true;
}

console.log(same([1, 2, 3, 2], [1, 4, 9, 4]));
// true

console.log(same([1, 2, 3], [1, 9]));
// false

console.log(same([1, 2, 1], [1, 4, 4]));
// false
```

### Example Frequency Counters

For:

```javascript
arr1 = [1, 2, 3, 2];

arr2 = [1, 4, 9, 4];
```

The frequency counters are:

```javascript
frequencyCounter1 = {
  1: 1,
  2: 2,
  3: 1
};

frequencyCounter2 = {
  1: 1,
  4: 2,
  9: 1
};
```

Comparison:

| First Array Key | Squared Key | Frequency 1 | Frequency 2 | Match |
|---|---|---:|---:|---|
| 1 | 1 | 1 | 1 | Yes |
| 2 | 4 | 2 | 2 | Yes |
| 3 | 9 | 1 | 1 | Yes |

All values and frequencies match.

### Complexity Analysis

| Operation | Complexity |
|---|---|
| Create first frequency counter | O(n) |
| Create second frequency counter | O(n) |
| Compare frequency counters | O(n) |
| Total Time Complexity | O(n) |
| Space Complexity | O(k1 + k2) |

Here, k1 and k2 represent the number of distinct values in the two arrays.

### Comparison: Naive vs Optimized

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Naive | O(n²) worst case | O(1) auxiliary space, excluding input mutation |
| Frequency Counter | O(n) average | O(k1 + k2) |

**Key Takeaway:** Frequency Counter replaces repeated searching with object lookups and helps improve quadratic solutions to linear time in suitable problems.

---

## 7. Frequency Counter: Anagram Problem

### What Is an Anagram?

An anagram is a word formed by rearranging the letters of another word using all original letters exactly once.

Examples:

```text
listen → silent
rat → car
anagram → nagaram
```

- `listen` and `silent` are anagrams.
- `rat` and `car` are not anagrams.

### Problem Statement

Write a function called `validAnagram()` that accepts two strings and returns:

- `true` if both strings are anagrams.
- `false` if they are not anagrams.

### Examples

```javascript
validAnagram("", "");
// true

validAnagram("az", "za");
// true

validAnagram("anagram", "nagaram");
// true

validAnagram("rat", "car");
// false

validAnagram("cat", "cat");
// true

validAnagram("awesome", "awesom");
// false
```

**Assumption:** Both strings contain lowercase alphabetic characters only, without spaces, numbers, or punctuation.

## 8. Naive Approach

One possible approach is to sort both strings and compare the results.

```javascript
function validAnagram(first, second) {
  if (first.length !== second.length) {
    return false;
  }

  const sortedFirst = first.split("").sort().join("");
  const sortedSecond = second.split("").sort().join("");

  return sortedFirst === sortedSecond;
}

console.log(validAnagram("listen", "silent"));
// true
```

### Complexity Analysis

- Splitting strings: O(n).
- Sorting: O(n log n) typically.
- Joining strings: O(n).
- Comparing strings: up to O(n).

**Time Complexity:** O(n log n) typically.

This solution works, but we can use the Frequency Counter Pattern to solve the problem in linear time.

## 9. Optimized Anagram Solution – O(n)

### Approach

1. Check whether both strings have equal lengths.
2. Create an empty frequency counter object.
3. Loop through the first string.
4. Count the occurrences of every character.
5. Loop through the second string.
6. Check whether the character exists in the counter with a positive count.
7. Decrease the count for each matching character.
8. Return `true` if all checks pass.

### Code

```javascript
function validAnagram(first, second) {
  // Step 1: Check string lengths
  if (first.length !== second.length) {
    return false;
  }

  // Step 2: Create frequency counter
  const lookup = {};

  // Step 3: Count characters in the first string
  for (const letter of first) {
    lookup[letter] = (lookup[letter] || 0) + 1;
  }

  // Step 4: Validate characters in the second string
  for (const letter of second) {
    if (!lookup[letter]) {
      return false;
    }

    lookup[letter] -= 1;
  }

  return true;
}

console.log(validAnagram("anagram", "nagaram"));
// true

console.log(validAnagram("rat", "car"));
// false

console.log(validAnagram("aaz", "zza"));
// false
```

### Step-by-Step Walkthrough

Input:

```javascript
first = "anagram";
second = "nagaram";
```

After counting the first string:

```javascript
lookup = {
  a: 3,
  n: 1,
  g: 1,
  r: 1,
  m: 1
};
```

Now process the second string:

| Character | Previous Count | New Count |
|---|---:|---:|
| n | 1 | 0 |
| a | 3 | 2 |
| g | 1 | 0 |
| a | 2 | 1 |
| r | 1 | 0 |
| a | 1 | 0 |
| m | 1 | 0 |

All characters are found with sufficient counts.

Therefore:

```javascript
validAnagram("anagram", "nagaram");

// true
```

### Complexity Analysis

**Time Complexity: O(n)**

- First loop processes the first string.
- Second loop processes the second string.
- Both strings have equal lengths.

**Space Complexity: O(k)**

Where k is the number of distinct characters stored in the frequency counter.

For a fixed lowercase English alphabet, the counter can contain at most 26 distinct character keys.

### Benefits of Frequency Counter

- Avoids nested loops.
- Improves performance.
- Uses objects for efficient lookups.
- Makes the comparison logic easier to understand.
- Can be reused for arrays, strings, and other collections.

---

# Part 2: Multiple Pointers Pattern

## 10. What Is the Multiple Pointers Pattern?

The Multiple Pointers Pattern uses two or more pointers (usually indexes) to track positions in a linear data structure such as an array or string.

The pointers move through the data according to certain conditions.

They may:

- Move towards each other.
- Move in the same direction.
- Start at different positions.

This technique is particularly useful with sorted arrays and problems involving pairs or unique values.

### Key Idea

1. Create two pointers.
2. Assign starting positions.
3. Compare the values at those positions.
4. Move one or both pointers based on the condition.
5. Continue until the problem is solved or the pointers meet.

### When Should We Use It?

- When working with sorted arrays.
- When searching for pairs of values.
- When checking whether a pair satisfies a condition.
- When counting unique values.
- When trying to avoid nested loops.

---

## 11. Multiple Pointers: Sum Zero Problem

### Problem Statement

Write a function called `sumZero()` that accepts a sorted array of integers.

Find the first pair of values whose sum equals zero.

Return the pair as an array.

If no pair exists, return `undefined`.

### Examples

```javascript
sumZero([-3, -2, -1, 0, 1, 2, 3]);
// [-3, 3]

sumZero([-2, 0, 1, 3]);
// undefined

sumZero([1, 2, 3]);
// undefined
```

## 12. Naive Solution – O(n²)

Use nested loops to compare each element with the remaining elements.

```javascript
function sumZero(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] + arr[j] === 0) {
        return [arr[i], arr[j]];
      }
    }
  }

  return undefined;
}

console.log(sumZero([-3, -2, -1, 0, 1, 2, 3]));
// [-3, 3]
```

### Complexity Analysis

**Time Complexity:** O(n²) worst case.

The nested loops may compare many pairs before finding a result or finishing the search.

## 13. Optimized Solution Using Multiple Pointers – O(n)

Since the array is sorted, we can use two pointers.

- `left` starts at the beginning.
- `right` starts at the end.

Calculate the sum of the two values.

### Pointer Movement Rules

| Condition | Action |
|---|---|
| Sum equals 0 | Return the pair |
| Sum is greater than 0 | Move right pointer left |
| Sum is less than 0 | Move left pointer right |

### Code

```javascript
function sumZero(arr) {
  let left = 0;
  let right = arr.length - 1;

  while (left < right) {
    const sum = arr[left] + arr[right];

    if (sum === 0) {
      return [arr[left], arr[right]];
    } else if (sum > 0) {
      right--;
    } else {
      left++;
    }
  }

  return undefined;
}

console.log(sumZero([-4, -3, -2, -1, 0, 1, 2, 5]));
// [-2, 2]
```

### Example Walkthrough

Input:

```javascript
[-4, -3, -2, -1, 0, 1, 2, 5]
```

| Step | Left Value | Right Value | Sum | Action |
|---|---:|---:|---:|---|
| 1 | -4 | 5 | 1 | Move right left |
| 2 | -4 | 2 | -2 | Move left right |
| 3 | -3 | 2 | -1 | Move left right |
| 4 | -2 | 2 | 0 | Return pair |

Output:

```javascript
[-2, 2]
```

### Complexity Analysis

**Time Complexity:** O(n)

Each pointer moves through the array in one direction, so the total number of pointer movements is linear.

**Space Complexity:** O(1) auxiliary space.

### Advantages

- Avoids nested loops.
- Reduces time complexity from O(n²) to O(n).
- Works efficiently with sorted arrays.
- Reduces unnecessary comparisons.

---

## 14. Other Variations of Multiple Pointers

### 14.1 Pointers Moving Towards Each Other

One pointer starts at the beginning and another at the end.

Example:

```javascript
let left = 0;
let right = arr.length - 1;
```

Useful for:

- Finding pairs with a target sum.
- Checking palindromes.
- Comparing values from opposite ends.

### 14.2 Pointers Moving in the Same Direction

Both pointers start at different positions and move forward.

Example:

```javascript
let i = 0;
let j = 1;
```

Useful for:

- Counting unique values in sorted arrays.
- Removing duplicates.
- Comparing consecutive elements.

### 14.3 Sliding Window

Sliding Window is a variation where pointers define a window over a continuous portion of an array or string.

The window can move forward or change size depending on the problem.

Example:

Finding the longest substring without repeating characters.

We will study this pattern separately in more detail.

---

# Part 3: Important Interview Questions

## 15. Interview Questions and Answers

**Q1. What is a problem-solving pattern?**

A reusable approach or technique that helps solve a particular category of coding problems.

**Q2. What is the Frequency Counter Pattern?**

It uses an object or map to count the occurrences of values and compare their frequencies efficiently.

**Q3. Why is Frequency Counter better than nested loops in suitable problems?**

It can replace repeated searching with efficient lookups, reducing time complexity from O(n²) to O(n) on average.

**Q4. What is an anagram?**

An anagram is a word formed by rearranging all the letters of another word while preserving their frequencies.

**Q5. What is the Multiple Pointers Pattern?**

It uses multiple indexes to traverse and compare values in a data structure.

**Q6. When is Multiple Pointers useful?**

It is useful when working with sorted arrays or problems involving pairs, comparisons, and unique values.

**Q7. What is the difference between Frequency Counter and Multiple Pointers?**

- Frequency Counter stores occurrences in an object or map.
- Multiple Pointers uses indexes to navigate through data.

**Q8. What is the time complexity of the optimized sumZero solution?**

O(n), because the two pointers move through the array without repeatedly scanning it.

**Q9. What is Sliding Window?**

A technique that maintains a continuous range of elements and moves or resizes that range to solve a problem.

**Q10. Do problem-solving patterns work for every coding problem?**

No. Each pattern is useful for particular problem types. We need to understand the problem before selecting a pattern.

---

# Part 4: Coding Practice

## 16. Practice Questions

Try solving these problems yourself before checking the solutions.

### Question 1: same()

Write a function that checks whether every value in the first array has its squared value in the second array, including matching frequencies.

```javascript
// Input
same([1, 2, 3, 2], [1, 4, 9, 4]);

// Expected Output
true
```

### Question 2: validAnagram()

Write a function that checks whether two strings are anagrams.

```javascript
// Input
validAnagram("listen", "silent");

// Expected Output
true
```

### Question 3: sumZero()

Write a function that finds the first pair in a sorted array whose sum equals zero.

```javascript
// Input
sumZero([-4, -3, -2, -1, 0, 1, 2, 5]);

// Expected Output
[-2, 2]
```

### Question 4: Count Unique Values

Write a function called `countUniqueValues()` that accepts a sorted array and returns the number of unique values.

```javascript
// Input
countUniqueValues([1, 1, 2, 3, 3, 4]);

// Expected Output
4
```

### Question 5: areThereDuplicates()

Write a function that accepts a variable number of arguments and checks whether duplicates exist.

```javascript
// Input
areThereDuplicates(1, 2, 3);

// Expected Output
false

// Input
areThereDuplicates(1, 2, 2);

// Expected Output
true

// Input
areThereDuplicates("a", "b", "c", "a");

// Expected Output
true
```

---

## 17. Chapter Summary

### Frequency Counter Pattern

- Uses objects to count occurrences.
- Helps compare arrays and strings.
- Useful for anagrams and duplicate detection.
- Avoids nested loops in suitable problems.
- Can reduce O(n²) solutions to O(n).

### Multiple Pointers Pattern

- Uses two or more indexes.
- Works especially well with sorted arrays.
- Helps find pairs and unique values.
- Can reduce nested-loop solutions to linear time.

### Important Complexity Table

| Problem | Approach | Time Complexity |
|---|---|---|
| Count frequencies | Frequency Counter | O(n) average |
| Same squared values | Naive | O(n²) worst case |
| Same squared values | Frequency Counter | O(n) average |
| Anagram | Sorting | O(n log n) typically |
| Anagram | Frequency Counter | O(n) |
| Sum Zero | Nested Loops | O(n²) |
| Sum Zero | Multiple Pointers | O(n) |

## 18. Final Learning Checklist

- [ ] Understand what problem-solving patterns are.
- [ ] Understand the Frequency Counter Pattern.
- [ ] Solve the same squared values problem.
- [ ] Understand naive and optimized approaches.
- [ ] Solve the valid anagram problem.
- [ ] Understand the Multiple Pointers Pattern.
- [ ] Solve the Sum Zero problem.
- [ ] Understand pointer movement.
- [ ] Practice counting unique values.
- [ ] Practice duplicate detection.
- [ ] Analyze time and space complexity.

---
