
# Part 22 – Linear Search

## 1. What is Linear Search?

Linear Search is a simple searching algorithm that checks each element of an array one by one until the target element is found or the array ends.

It is also called **Sequential Search**.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

const target = 30;
```

We want to find `30`.

Linear Search checks:

1. Is `10` equal to `30`? No.
2. Is `20` equal to `30`? No.
3. Is `30` equal to `30`? Yes!

The target is found at index `2`.

---

## 2. How Does Linear Search Work?

The algorithm follows these steps:

1. Start from the first element (index 0).
2. Compare the current element with the target.
3. If both are equal, return the current index.
4. Otherwise, move to the next element.
5. Repeat until the target is found or the array ends.
6. If the target is not found, return `-1`.

### Visual Representation

```text
Array:  [10, 20, 30, 40, 50]
Target: 30

Step 1:
[10]  20   30   40   50
  |
  Compare 10 with 30 → Not Found

Step 2:
 10  [20]  30   40   50
      |
      Compare 20 with 30 → Not Found

Step 3:
 10   20  [30]  40   50
           |
           Compare 30 with 30 → Found!

Result: Index 2
```

---

## 3. Basic Linear Search Implementation

Let's implement Linear Search using JavaScript.

```javascript
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 40, 50];

console.log(linearSearch(numbers, 30)); // 2
console.log(linearSearch(numbers, 100)); // -1
```

### Explanation

- `arr`: The array in which we want to search.
- `target`: The value we want to find.
- `i`: Current index of the array.
- `arr[i] === target`: Checks whether the current element matches the target.
- `return i`: Returns the index when the target is found.
- `return -1`: Indicates that the target does not exist.

---

## 4. Dry Run of Linear Search

Consider this array:

```javascript
const arr = [10, 25, 30, 45, 50];
const target = 45;
```

### Step-by-Step Execution

| Step | Index | Current Element | Target | Result |
|---|---:|---:|---:|---|
| 1 | 0 | 10 | 45 | Not Found |
| 2 | 1 | 25 | 45 | Not Found |
| 3 | 2 | 30 | 45 | Not Found |
| 4 | 3 | 45 | 45 | Found |

### Final Output

```javascript
3
```

The target element `45` is found at index `3`.

---

## 5. Linear Search – Find the First Occurrence

If an array contains duplicate values, the basic Linear Search returns the index of the first occurrence.

```javascript
function findFirstOccurrence(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 20, 40];

console.log(findFirstOccurrence(numbers, 20));
// 1
```

**Output:** `1`

The first occurrence of `20` is at index `1`.

---

## 6. Linear Search – Find the Last Occurrence

To find the last occurrence, we traverse the entire array and update the result whenever the target is found.

```javascript
function findLastOccurrence(arr, target) {
    let result = -1;

    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            result = i;
        }
    }

    return result;
}

const numbers = [10, 20, 30, 20, 40, 20];

console.log(findLastOccurrence(numbers, 20));
// 5
```

**Output:** `5`

---

## 7. Linear Search – Find All Occurrences

Sometimes we need every index where the target appears.

```javascript
function findAllOccurrences(arr, target) {
    const result = [];

    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            result.push(i);
        }
    }

    return result;
}

const numbers = [10, 20, 30, 20, 40, 20];

console.log(findAllOccurrences(numbers, 20));
// [1, 3, 5]
```

**Output:** `[1, 3, 5]`

---

## 8. Linear Search – Count Occurrences

We can also count how many times a particular element appears.

```javascript
function countOccurrences(arr, target) {
    let count = 0;

    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            count++;
        }
    }

    return count;
}

const numbers = [10, 20, 30, 20, 40, 20];

console.log(countOccurrences(numbers, 20));
// 3
```

**Output:** `3`

---

## 9. Linear Search in an Array of Strings

Linear Search also works with strings.

```javascript
function searchString(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}

const names = ["Kishan", "Rahul", "Amit", "Vishal"];

console.log(searchString(names, "Amit"));
// 2
```

**Output:** `2`

Note: String comparison using `===` is case-sensitive.

---

## 10. Linear Search in an Array of Objects

In real-world applications, we often search for data inside objects.

For example, finding a user by their ID.

```javascript
const users = [
    { id: 101, name: "Kishan" },
    { id: 102, name: "Rahul" },
    { id: 103, name: "Amit" },
];

function searchUser(users, targetId) {
    for (let i = 0; i < users.length; i++) {
        if (users[i].id === targetId) {
            return users[i];
        }
    }

    return null;
}

console.log(searchUser(users, 102));
// { id: 102, name: "Rahul" }
```

**Real-world use cases:**

- Searching for a user by ID.
- Finding a product by its ID.
- Searching for a transaction.
- Finding a particular record in a list.

---

## 11. Linear Search Using While Loop

Linear Search can also be implemented using a `while` loop.

```javascript
function linearSearch(arr, target) {
    let i = 0;

    while (i < arr.length) {
        if (arr[i] === target) {
            return i;
        }

        i++;
    }

    return -1;
}

const numbers = [5, 10, 15, 20, 25];

console.log(linearSearch(numbers, 15));
// 2
```

Both `for` and `while` loops can implement Linear Search.

---

## 12. Recursive Linear Search

Linear Search can also be implemented using recursion.

```javascript
function recursiveLinearSearch(arr, target, index = 0) {
    if (index >= arr.length) {
        return -1;
    }

    if (arr[index] === target) {
        return index;
    }

    return recursiveLinearSearch(arr, target, index + 1);
}

const numbers = [10, 20, 30, 40, 50];

console.log(recursiveLinearSearch(numbers, 40));
// 3
```

### Explanation

1. Check whether the current index is outside the array.
2. If yes, return `-1`.
3. Compare the current element with the target.
4. If matched, return the index.
5. Otherwise, call the function with the next index.

**Important:** Recursive Linear Search uses O(n) call-stack space in the worst case, unlike the iterative implementation, which uses O(1) auxiliary space.

---

## 13. Time Complexity of Linear Search

Linear Search checks elements one by one.

Its performance depends on the position of the target.

### Best Case – O(1)

The target is found at the first index.

```javascript
const arr = [10, 20, 30, 40, 50];

// Target = 10
```

Only one comparison is required.

### Average Case – O(n)

The target is generally found somewhere in the middle, or the search requires examining a substantial portion of the array.

### Worst Case – O(n)

The target is at the last index or is not present.

```javascript
const arr = [10, 20, 30, 40, 50];

// Target = 100
```

All five elements must be checked.

### Complexity Table

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |

### Space Complexity

For the iterative implementation:

```javascript
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}
```

Only a constant amount of extra memory is used.

**Space Complexity: O(1)**

---

## 14. Advantages of Linear Search

1. Easy to understand and implement.
2. Works with sorted and unsorted arrays.
3. Does not require additional memory.
4. Useful for small datasets.
5. Can search arrays of numbers, strings, and objects.

## 15. Disadvantages of Linear Search

1. Slow for large datasets.
2. May require checking every element.
3. Less efficient than Binary Search on suitable sorted arrays.
4. Performance increases linearly as the array grows.

---

## 16. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Searching Method | Sequential | Divide and Conquer |
| Sorted Array Required | No | Yes |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Implementation | Simple | Comparatively complex |
| Suitable For | Small or unsorted data | Large sorted data |

### Example

Linear Search:

```javascript
[10, 20, 30, 40, 50]
```

Checks elements one by one.

Binary Search:

```javascript
[10, 20, 30, 40, 50]
```

Checks the middle element and eliminates half of the remaining search range in each step.

**Remember:** Binary Search requires sorted data, while Linear Search does not.

---

## 17. Important Interview Questions

### Q1. What is Linear Search?

Linear Search is a searching algorithm that checks each element sequentially until the target is found or the collection ends.

### Q2. Does Linear Search require a sorted array?

No. Linear Search works with both sorted and unsorted arrays.

### Q3. What is the worst-case time complexity?

O(n), because it may need to check every element.

### Q4. What is the best-case time complexity?

O(1), when the target is found at the first position.

### Q5. What does Linear Search return if an element is not found?

It returns `-1` in our implementation.

### Q6. Can Linear Search find duplicate elements?

Yes. We can modify the algorithm to find the first occurrence, last occurrence, all occurrences, or count the occurrences.

### Q7. What is the space complexity of iterative Linear Search?

O(1), because it uses constant extra memory.

### Q8. Can Linear Search be implemented using recursion?

Yes. However, recursive implementation uses O(n) call-stack space in the worst case.

### Q9. When should we use Linear Search?

Use it for small datasets, unsorted arrays, or situations where a simple sequential scan is sufficient.

### Q10. What is the difference between Linear Search and Binary Search?

Linear Search checks elements sequentially and works without sorting. Binary Search repeatedly divides the search range in half and requires sorted data.

---

## 18. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Search for an element in an array.
2. Find the first occurrence of an element.
3. Find the last occurrence of an element.
4. Count how many times an element appears.
5. Find all indexes of a given element.

### Intermediate Level

6. Find the smallest element in an array.
7. Find the largest element in an array.
8. Find the second-largest element.
9. Search for a particular name in an array of strings.
10. Find a user by ID in an array of objects.

### Challenge Level

11. Find the first repeating element.
12. Find the first non-repeating element.
13. Find all duplicate elements.
14. Find the missing number in an array containing numbers from 1 to n.
15. Find the intersection of two arrays.

---

## 19. Key Takeaways

- Linear Search is also called Sequential Search.
- It checks elements one by one.
- It works on sorted and unsorted arrays.
- It returns the matching index or `-1`.
- Best-case time complexity is O(1).
- Average and worst-case time complexity are O(n).
- Iterative space complexity is O(1).
- It is useful for small datasets and simple searching operations.

---

## 20. Quick Revision

```javascript
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 40, 50];

console.log(linearSearch(numbers, 30));
// Output: 2
```

| Concept | Complexity / Detail |
|---|---|
| Best Time | O(1) |
| Average Time | O(n) |
| Worst Time | O(n) |
| Iterative Space | O(1) |
| Sorted Array Required | No |
| Search Technique | Sequential |

---
