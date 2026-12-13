
# Part 27 – Hashing and Hash Tables

## 1. What is Hashing?

Hashing is a technique used to convert a key into an index or hash value using a Hash Function.

This allows data to be stored and retrieved efficiently.

Instead of searching through every element in an array, hashing helps us access values using keys.

### Example

Suppose we want to store employee information.

```javascript
const employee = {
    id: 101,
    name: "Kishan",
    role: "React Native Developer"
};

console.log(employee.name);
// Kishan
```

Here:

- `id`, `name`, and `role` are keys.
- Their associated values are stored against those keys.

A Hash Table uses a similar key-value concept internally.

---

## 2. What is a Hash Table?

A Hash Table is a data structure that stores information in key-value pairs.

It uses a Hash Function to determine where a key should be stored.

### Example

```javascript
const employee = new Map();

employee.set("id", 101);
employee.set("name", "Kishan");
employee.set("role", "React Native Developer");

console.log(employee.get("name"));
// Kishan
```

### Common Operations

| Operation | Description |
|---|---|
| Insert | Add a key-value pair |
| Search | Find a value using its key |
| Update | Change an existing value |
| Delete | Remove a key-value pair |

Average time complexity for common Hash Table operations is O(1).

Worst-case complexity can be O(n), depending on collisions and implementation.

---

## 3. What is a Hash Function?

A Hash Function converts a key into a numeric hash value.

That value is used to determine the storage location in a Hash Table.

### Example

A simplified Hash Function:

```javascript
function hash(key, size) {
    let total = 0;

    for (let i = 0; i < key.length; i++) {
        total += key.charCodeAt(i);
    }

    return total % size;
}

console.log(hash("Kishan", 10));
```

### Explanation

1. Receive a key.
2. Convert each character into its character code.
3. Add the character codes.
4. Use the modulo operator to calculate an index.
5. Return the index.

Formula:

```text
Hash Index = Hash Value % Table Size
```

**Important:** This is a simple educational example, not a production-quality hash function. Real hash functions need better distribution and collision handling.

---

## 4. What is a Hash Collision?

A Hash Collision occurs when two different keys produce the same storage index.

### Example

Suppose our Hash Table has 10 positions.

```text
Hash("AB") = 131
Hash("BA") = 131
```

Both keys produce the same hash value because the character codes are added in the same way.

Therefore:

```text
Index = 131 % 10

Index = 1
```

Both keys want to use index 1.

This is called a collision.

### Why Do Collisions Happen?

- Different keys can produce the same hash value.
- The Hash Table has a limited number of storage positions.
- A hash function may not distribute keys evenly.

Collisions are normal in Hash Tables. A good implementation must handle them.

---

## 5. Collision Handling Techniques

There are two commonly taught approaches.

### A. Separate Chaining

Separate Chaining stores multiple entries at the same index using a collection such as a linked list.

Example:

```text
Index 0: Empty

Index 1: AB → BA → CA

Index 2: Empty

Index 3: DE

Index 4: Empty
```

If multiple keys produce the same index, they are stored together.

### B. Open Addressing

Open Addressing stores all entries directly inside the Hash Table.

If a position is already occupied, the implementation searches for another available position.

Common techniques:

1. Linear Probing.
2. Quadratic Probing.
3. Double Hashing.

---

## 6. Linear Probing

Linear Probing is an Open Addressing technique.

If the calculated position is occupied, check the next position until an empty position is found.

### Example

```text
Hash Table Size = 5

Key A → Index 2

Key B → Index 2

Key C → Index 2
```

Storage:

```text
Index 0: Empty

Index 1: Empty

Index 2: A

Index 3: B

Index 4: C
```

### Formula

```text
New Index = (Hash Index + i) % Table Size
```

Where `i` starts from 0 and increases after each collision.

### Advantages

- Simple to understand.
- Does not require linked lists.
- Can be memory efficient.

### Disadvantages

- Can create clusters of occupied positions.
- Performance decreases as the table becomes crowded.

---

## 7. JavaScript Map

JavaScript provides a built-in `Map` object for storing key-value pairs.

A Map remembers the insertion order of its keys and supports keys of different data types.

### Creating a Map

```javascript
const employee = new Map();
```

### Adding Elements

```javascript
employee.set("name", "Kishan");
employee.set("age", 29);
employee.set("role", "React Native Developer");
```

### Accessing Elements

```javascript
console.log(employee.get("name"));
// Kishan
```

### Checking Whether a Key Exists

```javascript
console.log(employee.has("age"));
// true
```

### Updating Elements

```javascript
employee.set("age", 30);

console.log(employee.get("age"));
// 30
```

### Deleting Elements

```javascript
employee.delete("role");

console.log(employee.has("role"));
// false
```

### Getting Map Size

```javascript
console.log(employee.size);
// 2
```

### Iterating Over a Map

```javascript
const employee = new Map();

employee.set("name", "Kishan");
employee.set("age", 29);
employee.set("role", "React Native Developer");

for (const [key, value] of employee) {
    console.log(key, value);
}
```

Output:

```text
name Kishan
age 29
role React Native Developer
```

### Clear a Map

```javascript
employee.clear();

console.log(employee.size);
// 0
```

---

## 8. JavaScript Set

A Set is a built-in JavaScript data structure that stores unique values.

Duplicate values are automatically ignored.

### Example

```javascript
const numbers = new Set();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(10);

console.log(numbers);
// Set(3) {10, 20, 30}
```

The duplicate `10` is stored only once.

### Common Set Operations

```javascript
const numbers = new Set([10, 20, 30]);

// Add
numbers.add(40);

// Check
console.log(numbers.has(20));
// true

// Delete
numbers.delete(10);

// Size
console.log(numbers.size);
// 3

// Iterate
for (const number of numbers) {
    console.log(number);
}

// Clear
numbers.clear();
```

### Map vs Set

| Feature | Map | Set |
|---|---|---|
| Stores | Key-value pairs | Unique values |
| Duplicate Keys | Not allowed | Not applicable |
| Duplicate Values | Allowed | Not allowed |
| Access | get(key) | has(value) |
| Insert | set(key, value) | add(value) |
| Delete | delete(key) | delete(value) |

---

## 9. Frequency Counting Using Hash Map

Frequency Counting is one of the most common Hashing patterns.

It helps us count how many times each element appears.

### Problem

Given an array, count the frequency of every element.

### Example

```javascript
const numbers = [1, 2, 2, 3, 1, 1, 4];
```

Expected output:

```text
1 → 3 times
2 → 2 times
3 → 1 time
4 → 1 time
```

### Implementation

```javascript
function countFrequency(arr) {
    const frequency = new Map();

    for (const num of arr) {
        frequency.set(
            num,
            (frequency.get(num) || 0) + 1
        );
    }

    return frequency;
}

const numbers = [1, 2, 2, 3, 1, 1, 4];

console.log(countFrequency(numbers));
```

### Explanation

1. Create an empty Map.
2. Traverse the array.
3. Check whether the current element already exists.
4. If it exists, increase its count.
5. Otherwise, initialize its count to 1.

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 10. Find Duplicate Elements

### Problem

Given an array, return all elements that appear more than once.

### Example

```javascript
const numbers = [1, 2, 3, 2, 4, 1, 5];
```

Expected output:

```text
[1, 2]
```

### Implementation Using Set

```javascript
function findDuplicates(arr) {
    const seen = new Set();
    const duplicates = new Set();

    for (const num of arr) {
        if (seen.has(num)) {
            duplicates.add(num);
        } else {
            seen.add(num);
        }
    }

    return [...duplicates];
}

console.log(findDuplicates([1, 2, 3, 2, 4, 1, 5]));
// [2, 1]
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 11. Remove Duplicates From an Array

### Problem

Remove duplicate values from an array.

### Example

```javascript
const numbers = [1, 2, 2, 3, 4, 4, 5];
```

Expected output:

```text
[1, 2, 3, 4, 5]
```

### Implementation

```javascript
function removeDuplicates(arr) {
    return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5]));
// [1, 2, 3, 4, 5]
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 12. Two Sum Problem Using Hash Map

This is one of the most popular DSA interview questions.

### Problem

Given an array and a target value, return the indexes of two numbers whose sum equals the target.

Assume exactly one valid answer exists and the same element cannot be used twice.

### Example

```javascript
const numbers = [2, 7, 11, 15];
const target = 9;
```

Expected output:

```text
[0, 1]
```

Because:

```text
2 + 7 = 9
```

### Brute Force Approach

```javascript
function twoSumBruteForce(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        for (let j = i + 1; j < arr.length; j++) {
            if (arr[i] + arr[j] === target) {
                return [i, j];
            }
        }
    }

    return [];
}

console.log(twoSumBruteForce([2, 7, 11, 15], 9));
// [0, 1]
```

**Time Complexity:** O(n²).

### Optimized Approach Using Map

```javascript
function twoSum(arr, target) {
    const map = new Map();

    for (let i = 0; i < arr.length; i++) {
        const complement = target - arr[i];

        if (map.has(complement)) {
            return [map.get(complement), i];
        }

        map.set(arr[i], i);
    }

    return [];
}

console.log(twoSum([2, 7, 11, 15], 9));
// [0, 1]
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

### Dry Run

```text
Array = [2, 7, 11, 15]

Target = 9
```

Step 1:

```text
Current Number = 2

Complement = 9 - 2 = 7

Map = {}
```

7 is not found.

Store:

```text
Map = {2 → 0}
```

Step 2:

```text
Current Number = 7

Complement = 9 - 7 = 2
```

2 exists in the Map at index 0.

Return:

```text
[0, 1]
```

---

## 13. First Non-Repeating Character

### Problem

Given a string, find the first character that appears only once.

### Example

```javascript
const str = "aabbcde";
```

Expected output:

```text
c
```

### Implementation

```javascript
function firstNonRepeatingCharacter(str) {
    const frequency = new Map();

    for (const char of str) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    for (const char of str) {
        if (frequency.get(char) === 1) {
            return char;
        }
    }

    return null;
}

console.log(firstNonRepeatingCharacter("aabbcde"));
// c
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

---

## 14. Check Whether Two Strings Are Anagrams

### What is an Anagram?

Two strings are anagrams if they contain exactly the same characters with the same frequencies, but possibly in a different order.

### Example

```javascript
const str1 = "listen";
const str2 = "silent";
```

Expected output:

```text
true
```

### Implementation Using Map

```javascript
function isAnagram(str1, str2) {
    if (str1.length !== str2.length) {
        return false;
    }

    const frequency = new Map();

    for (const char of str1) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    for (const char of str2) {
        if (!frequency.has(char)) {
            return false;
        }

        frequency.set(
            char,
            frequency.get(char) - 1
        );

        if (frequency.get(char) === 0) {
            frequency.delete(char);
        }
    }

    return frequency.size === 0;
}

console.log(isAnagram("listen", "silent"));
// true

console.log(isAnagram("hello", "world"));
// false
```

**Time Complexity:** O(n) average-case.

**Space Complexity:** O(n).

Note: This implementation is case-sensitive and treats spaces as characters.

---

## 15. Find the Intersection of Two Arrays

### Problem

Given two arrays, return their unique common elements.

### Example

```javascript
const arr1 = [1, 2, 2, 3, 4];
const arr2 = [2, 2, 4, 5];
```

Expected output:

```text
[2, 4]
```

### Implementation

```javascript
function intersection(arr1, arr2) {
    const set1 = new Set(arr1);
    const result = new Set();

    for (const num of arr2) {
        if (set1.has(num)) {
            result.add(num);
        }
    }

    return [...result];
}

console.log(
    intersection([1, 2, 2, 3, 4], [2, 2, 4, 5])
);
// [2, 4]
```

**Time Complexity:** O(n + m) average-case.

**Space Complexity:** O(n + m) including the result.

---

## 16. Group Anagrams

### Problem

Given an array of strings, group words that are anagrams of one another.

### Example

```javascript
const words = [
    "eat",
    "tea",
    "tan",
    "ate",
    "nat",
    "bat"
];
```

Expected output:

```text
[
    ["eat", "tea", "ate"],
    ["tan", "nat"],
    ["bat"]
]
```

### Implementation

```javascript
function groupAnagrams(words) {
    const groups = new Map();

    for (const word of words) {
        const key = word
            .split("")
            .sort()
            .join("");

        if (!groups.has(key)) {
            groups.set(key, []);
        }

        groups.get(key).push(word);
    }

    return [...groups.values()];
}

const words = [
    "eat",
    "tea",
    "tan",
    "ate",
    "nat",
    "bat"
];

console.log(groupAnagrams(words));
```

**Time Complexity:** O(n × k log k), where:

- n = number of words.
- k = maximum word length.

**Space Complexity:** O(n × k) for the stored groups and keys.

---

## 17. JavaScript Object vs Map

JavaScript objects can also store key-value pairs.

However, Map provides some additional behavior.

| Feature | Object | Map |
|---|---|---|
| Key Types | Mainly strings and symbols | Any value |
| Insertion Order | Has defined property ordering rules | Preserves insertion order |
| Size Property | No direct size property | Has size |
| Iteration | Object.keys(), Object.entries() | Directly iterable |
| Built-in Methods | General object methods | set(), get(), has(), delete() |
| Typical Use | Structured records | Dynamic key-value collections |

### Object Example

```javascript
const employee = {
    name: "Kishan",
    role: "React Native Developer"
};

console.log(employee.name);
```

### Map Example

```javascript
const employee = new Map();

employee.set("name", "Kishan");
employee.set("role", "React Native Developer");

console.log(employee.get("name"));
```

Use the data structure that best fits the problem.

---

## 18. Hashing Time Complexity

Average-case and worst-case complexity are different.

| Operation | Average Case | Worst Case |
|---|---|---|
| Insert | O(1) | O(n) |
| Search | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Update | O(1) | O(n) |

These are typical Hash Table complexity expectations, not guaranteed performance for every JavaScript Map or Set operation.

### Why Can Worst-Case Complexity Become O(n)?

Because collisions can cause multiple keys to compete for the same storage area.

If many keys collide, the implementation may need to examine several entries.

---

## 19. Advantages of Hashing

1. Fast average-case lookup.
2. Efficient insertion and deletion.
3. Useful for frequency counting.
4. Helps solve duplicate-related problems.
5. Reduces many brute-force O(n²) problems to O(n).
6. Useful for caching and indexing.
7. Works effectively with arrays and strings.

## 20. Disadvantages of Hashing

1. Collisions can occur.
2. Requires additional memory.
3. Worst-case operations can take O(n).
4. Hash functions need good distribution.
5. Hash Tables do not automatically maintain sorted order.
6. Custom Hash Tables require collision-handling logic.

---

## 21. Important Interview Questions

### Q1. What is Hashing?

Hashing converts a key into a hash value that helps determine where data should be stored in a Hash Table.

### Q2. What is a Hash Table?

A Hash Table is a data structure that stores key-value pairs and supports efficient average-case lookup.

### Q3. What is a Hash Function?

A Hash Function converts a key into a numeric value or index used for storage.

### Q4. What is a Collision?

A collision occurs when different keys map to the same storage position.

### Q5. What is Separate Chaining?

Separate Chaining handles collisions by storing multiple entries at the same index using a collection such as a linked list.

### Q6. What is Linear Probing?

Linear Probing searches for the next available position when a collision occurs.

### Q7. What is the average time complexity of Hash Table lookup?

O(1) average-case.

### Q8. What is the worst-case lookup complexity?

O(n) in a collision-heavy worst case.

### Q9. What is the difference between Map and Set?

Map stores key-value pairs, while Set stores unique values.

### Q10. Why is Hashing useful in DSA?

It helps optimize searching, frequency counting, duplicate detection, and subarray problems.

### Q11. Can a Map have duplicate keys?

No. Setting an existing key updates its value.

### Q12. Can a Set contain duplicate values?

No. Duplicate values are ignored.

---

## 22. Practice Problems

Try solving these problems without looking at the solutions.

### Beginner Level

1. Count the frequency of every array element.
2. Remove duplicates from an array.
3. Find duplicate elements in an array.
4. Find the first non-repeating character.
5. Check whether two strings are anagrams.

### Intermediate Level

6. Two Sum.
7. Intersection of Two Arrays.
8. Find the missing number.
9. Group Anagrams.
10. Find the majority element.
11. Find the longest consecutive sequence.
12. Find the first repeating element.

### Challenge Level

13. Subarray Sum Equals K.
14. Longest Substring Without Repeating Characters.
15. Top K Frequent Elements.
16. Four Sum.
17. Longest Consecutive Sequence.
18. Minimum Window Substring.

---

## 23. Key Takeaways

- Hashing stores and retrieves data using keys.
- A Hash Function converts keys into hash values.
- A Collision happens when different keys map to the same position.
- Separate Chaining and Open Addressing are collision-handling techniques.
- JavaScript provides Map and Set.
- Map stores key-value pairs.
- Set stores unique values.
- Frequency Counting is a common Hashing pattern.
- Two Sum can be optimized from O(n²) to O(n) average-case.
- Hashing is widely used in arrays, strings, and interview problems.

---

## 24. Quick Revision

### Frequency Counter

```javascript
function frequencyCounter(arr) {
    const map = new Map();

    for (const num of arr) {
        map.set(num, (map.get(num) || 0) + 1);
    }

    return map;
}

console.log(
    [...frequencyCounter([1, 2, 2, 3, 1])]
);
// [[1, 2], [2, 2], [3, 1]]
```

### Two Sum

```javascript
function twoSum(arr, target) {
    const map = new Map();

    for (let i = 0; i < arr.length; i++) {
        const complement = target - arr[i];

        if (map.has(complement)) {
            return [map.get(complement), i];
        }

        map.set(arr[i], i);
    }

    return [];
}

console.log(twoSum([2, 7, 11, 15], 9));
// [0, 1]
```

### Remove Duplicates

```javascript
function removeDuplicates(arr) {
    return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3, 3, 4]));
// [1, 2, 3, 4]
```

### Quick Reference

| Concept | Description |
|---|---|
| Hashing | Converts keys into hash values |
| Hash Table | Stores key-value pairs |
| Hash Function | Generates a hash value |
| Collision | Two keys map to the same position |
| Separate Chaining | Stores colliding entries together |
| Linear Probing | Searches for another available position |
| Map | Key-value collection |
| Set | Unique-value collection |
| Average Lookup | O(1) |
| Worst-Case Lookup | O(n) |

---
