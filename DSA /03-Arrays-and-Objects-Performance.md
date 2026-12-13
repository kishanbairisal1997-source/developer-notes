# Chapter 03: Analyzing Performance of Arrays and Objects

## 1. Introduction

In JavaScript, Arrays and Objects are two commonly used data structures.

Both are used to store and manage data, but their performance differs depending on the operation.

In this chapter, we will understand:

- Performance of Objects using Big O Notation.
- Performance of Arrays using Big O Notation.
- Time complexity of common operations.
- Advantages and disadvantages of Arrays and Objects.
- When to use Arrays and Objects in real applications.

**Prerequisite:** Chapter 02 – Big O Notation.

---

# Part 1: Performance of Objects in JavaScript

## 2. What is an Object?

An Object is a collection of key-value pairs.

Each property contains:

- **Key:** The name used to identify a property.
- **Value:** The data associated with that key.

### Example

```javascript
const user = {
  id: 1,
  name: "Kishan",
  role: "React Native Developer",
  age: 29,
};

console.log(user.name);

// Output: Kishan
```

In this example:

| Key | Value |
|---|---|
| id | 1 |
| name | Kishan |
| role | React Native Developer |
| age | 29 |

Objects are useful when we need to store related information using named properties.

## 3. Object Operations and Their Time Complexity

Let's understand the performance of common object operations.

| Operation | Time Complexity | Explanation |
|---|---|---|
| Insertion | O(1) average | Adds a key-value pair |
| Removal | O(1) average | Deletes a property |
| Access | O(1) average | Accesses a value using its key |
| Search by key | O(1) average | Direct property lookup |
| Search by value | O(n) | May require checking every property |
| Object.keys() | O(n) | Returns all property keys |
| Object.values() | O(n) | Returns all property values |
| Object.entries() | O(n) | Returns key-value pairs |

**Note:** These are typical average-case assumptions for ordinary object operations, not guaranteed worst-case bounds.

## 4. Object Insertion – O(1) Average

Adding a new key-value pair to an object is typically a constant-time operation on average.

### Example

```javascript
const user = {
  name: "Kishan",
  age: 29,
};

// Add a new property
user.role = "React Native Developer";

console.log(user);
```

**Output:**

```javascript
{
  name: "Kishan",
  age: 29,
  role: "React Native Developer"
}
```

**Time Complexity:** O(1) average.

## 5. Object Removal – O(1) Average

We can remove an object property using the `delete` operator.

### Example

```javascript
const user = {
  name: "Kishan",
  age: 29,
  role: "Developer",
};

delete user.age;

console.log(user);
```

**Output:**

```javascript
{
  name: "Kishan",
  role: "Developer"
}
```

**Time Complexity:** Typically O(1) average for this basic analysis.

## 6. Object Access – O(1) Average

We can access an object property directly using its key.

### Example

```javascript
const user = {
  id: 101,
  name: "Kishan",
  role: "React Native Developer",
};

console.log(user.name);
console.log(user["role"]);
```

**Output:**

```text
Kishan
React Native Developer
```

**Time Complexity:** O(1) average.

## 7. Searching in Objects

There are two different ways to think about searching in an object.

### 7.1 Search by Key – O(1) Average

When we know the property name, we can access it directly.

```javascript
const user = {
  id: 1,
  name: "Kishan",
  city: "Bengaluru",
};

console.log(user["city"]);

// Output: Bengaluru
```

**Time Complexity:** O(1) average.

### 7.2 Search by Value – O(n)

When we do not know the key and need to find a particular value, we may have to iterate through the object.

```javascript
const user = {
  id: 1,
  name: "Kishan",
  city: "Bengaluru",
};

function findValue(obj, target) {
  for (const key in obj) {
    if (obj[key] === target) {
      return key;
    }
  }

  return null;
}

console.log(findValue(user, "Bengaluru"));

// Output: city
```

**Time Complexity:** O(n).

Here, `n` represents the number of properties in the object.

## 8. Object.keys(), Object.values(), and Object.entries()

JavaScript provides built-in methods to retrieve object information.

### 8.1 Object.keys()

Returns an array containing all enumerable own string-keyed property names.

```javascript
const user = {
  name: "Kishan",
  age: 29,
  city: "Bengaluru",
};

console.log(Object.keys(user));
```

**Output:**

```javascript
["name", "age", "city"]
```

**Time Complexity:** O(n).

### 8.2 Object.values()

Returns an array containing all enumerable own string-keyed property values.

```javascript
const user = {
  name: "Kishan",
  age: 29,
  city: "Bengaluru",
};

console.log(Object.values(user));
```

**Output:**

```javascript
["Kishan", 29, "Bengaluru"]
```

**Time Complexity:** O(n).

### 8.3 Object.entries()

Returns an array containing key-value pairs.

```javascript
const user = {
  name: "Kishan",
  age: 29,
  city: "Bengaluru",
};

console.log(Object.entries(user));
```

**Output:**

```javascript
[
  ["name", "Kishan"],
  ["age", 29],
  ["city", "Bengaluru"]
]
```

**Time Complexity:** O(n).

## 9. Why Are Objects Efficient?

JavaScript objects provide efficient property access through their internal implementation.

They are commonly described as having hash-table-like behavior for basic performance analysis.

### Main Advantages

1. Fast key-based property access.
2. Efficient insertion and deletion on average.
3. Easy storage of related information.
4. Useful for mapping relationships.
5. Helpful for counting occurrences.

### Performance Trade-offs

**Efficient Use Cases:**

- Storing configuration settings.
- Mapping user IDs to user details.
- Storing product information.
- Counting occurrences of characters or numbers.
- Accessing information using known keys.

**Inefficient Use Cases:**

- Searching for a value without knowing its key.
- Repeatedly generating all keys or values for very large objects.
- Using objects when ordered collection behavior is the main requirement.

## 10. Common Use Cases of Objects

### Example 1: User Information

```javascript
const user = {
  id: 101,
  name: "Kishan",
  email: "kishan@example.com",
};

console.log(user.name);
```

### Example 2: Application Configuration

```javascript
const appConfig = {
  appName: "My Mobile App",
  version: "1.0.0",
  theme: "dark",
  notificationsEnabled: true,
};

console.log(appConfig.theme);
```

### Example 3: Counting Occurrences

```javascript
const names = ["Kishan", "Rahul", "Kishan", "Amit", "Rahul"];

function countNames(arr) {
  const frequency = {};

  for (const name of arr) {
    frequency[name] = (frequency[name] || 0) + 1;
  }

  return frequency;
}

console.log(countNames(names));
```

**Output:**

```javascript
{
  Kishan: 2,
  Rahul: 2,
  Amit: 1
}
```

**Time Complexity:** O(n) average, assuming typical constant-time object property operations.

---

# Part 2: Performance of Arrays in JavaScript

## 11. What is an Array?

An Array is an ordered collection of elements stored in a single variable.

Arrays allow us to store multiple values and access them using numeric indexes.

### Example

```javascript
const developers = [
  "Kishan",
  "Rahul",
  "Amit",
  "Vivek",
];

console.log(developers[0]);

// Output: Kishan
```

**Array Indexing:**

| Index | Value |
|---|---|
| 0 | Kishan |
| 1 | Rahul |
| 2 | Amit |
| 3 | Vivek |

Remember: JavaScript arrays use zero-based indexing.

## 12. Array Operations and Their Time Complexity

| Operation | Time Complexity | Explanation |
|---|---|---|
| Access by index | O(1) | Direct index access |
| Insertion at end | O(1) amortized | Adds an element using push |
| Insertion at beginning | O(n) | Existing elements must shift |
| Removal at end | O(1) | Removes the last element |
| Removal at beginning | O(n) | Remaining elements must shift |
| Search by value | O(n) | May check every element |
| Push | O(1) amortized | Adds an element at the end |
| Pop | O(1) | Removes the last element |
| Shift | O(n) | Removes the first element |
| Unshift | O(n) | Adds an element at the beginning |
| Slice | O(k) | Copies the selected elements |
| Splice | O(n) generally | May shift elements to modify the array |
| forEach | O(n) | Iterates over elements |
| Map | O(n) | Creates a transformed array |
| Filter | O(n) | Creates an array containing matching elements |
| Sort | O(n log n) typically | Sorting performance depends on implementation and input |

**Note:** Insertion at the end is amortized O(1) because occasional internal resizing can require additional work. For simple DSA analysis, push is commonly treated as O(1).

## 13. Array Access – O(1)

Accessing an element using its index is a constant-time operation.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

console.log(numbers[0]);
console.log(numbers[3]);
```

**Output:**

```text
10
40
```

**Explanation:**

- `numbers[0]` accesses the first element.
- `numbers[3]` accesses the fourth element.
- We do not need to iterate through the array.

**Time Complexity:** O(1).

## 14. Array Insertion

### 14.1 Insert at the End – O(1) Amortized

We use `push()` to add an element at the end.

```javascript
const numbers = [10, 20, 30];

numbers.push(40);

console.log(numbers);
```

**Output:**

```javascript
[10, 20, 30, 40]
```

**Time Complexity:** O(1) amortized.

### 14.2 Insert at the Beginning – O(n)

We use `unshift()` to add an element at the beginning.

```javascript
const numbers = [10, 20, 30];

numbers.unshift(5);

console.log(numbers);
```

**Output:**

```javascript
[5, 10, 20, 30]
```

**Explanation:**

Existing elements need to shift to make space for the new element.

**Time Complexity:** O(n).

## 15. Array Removal

### 15.1 Remove from the End – O(1)

We use `pop()` to remove the last element.

```javascript
const numbers = [10, 20, 30, 40];

numbers.pop();

console.log(numbers);
```

**Output:**

```javascript
[10, 20, 30]
```

**Time Complexity:** O(1).

### 15.2 Remove from the Beginning – O(n)

We use `shift()` to remove the first element.

```javascript
const numbers = [10, 20, 30, 40];

numbers.shift();

console.log(numbers);
```

**Output:**

```javascript
[20, 30, 40]
```

**Explanation:**

After removing the first element, the remaining elements need to shift to their new indexes.

**Time Complexity:** O(n).

## 16. Searching in Arrays – O(n)

Searching by value usually requires iterating through the array.

### Example

```javascript
const numbers = [10, 20, 30, 40, 50];

function findNumber(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }

  return -1;
}

console.log(findNumber(numbers, 30));

// Output: 2
```

**Explanation:**

- The function checks each element.
- It returns the index when the target is found.
- If the target is not found, it returns `-1`.

**Time Complexity:** O(n) worst case.

## 17. Common Array Methods and Their Performance

### 17.1 push()

Adds one or more elements at the end.

```javascript
const fruits = ["Apple", "Banana"];

fruits.push("Mango");

console.log(fruits);

// Output: ["Apple", "Banana", "Mango"]
```

**Time Complexity:** O(1) amortized.

### 17.2 pop()

Removes the last element.

```javascript
const fruits = ["Apple", "Banana", "Mango"];

fruits.pop();

console.log(fruits);

// Output: ["Apple", "Banana"]
```

**Time Complexity:** O(1).

### 17.3 shift()

Removes the first element.

```javascript
const fruits = ["Apple", "Banana", "Mango"];

fruits.shift();

console.log(fruits);

// Output: ["Banana", "Mango"]
```

**Time Complexity:** O(n).

### 17.4 unshift()

Adds an element at the beginning.

```javascript
const fruits = ["Banana", "Mango"];

fruits.unshift("Apple");

console.log(fruits);

// Output: ["Apple", "Banana", "Mango"]
```

**Time Complexity:** O(n).

### 17.5 slice()

Returns a shallow copy of a selected portion of an array without modifying the original array.

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers.slice(1, 4);

console.log(result);
console.log(numbers);
```

**Output:**

```javascript
[20, 30, 40]

[10, 20, 30, 40, 50]
```

**Time Complexity:** O(k), where `k` is the number of copied elements. Worst case: O(n).

### 17.6 splice()

Adds, removes, or replaces elements in an array.

```javascript
const numbers = [10, 20, 30, 40, 50];

// Remove 30
numbers.splice(2, 1);

console.log(numbers);

// Output: [10, 20, 40, 50]
```

**Time Complexity:** O(n) generally, because elements may need to shift.

**Important Difference:**

| Method | Modifies Original Array? |
|---|---|
| slice() | No |
| splice() | Yes |

### 17.7 forEach()

Executes a callback function for every array element.

```javascript
const numbers = [10, 20, 30];

numbers.forEach(number => {
  console.log(number);
});
```

**Output:**

```text
10
20
30
```

**Time Complexity:** O(n).

### 17.8 map()

Creates a new array by transforming every element.

```javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map(number => number * 2);

console.log(doubled);

// Output: [2, 4, 6, 8]
```

**Time Complexity:** O(n).

**Auxiliary Space:** O(n) for the resulting array.

### 17.9 filter()

Creates a new array containing elements that satisfy a condition.

```javascript
const numbers = [10, 15, 20, 25, 30];

const result = numbers.filter(number => number > 20);

console.log(result);

// Output: [25, 30]
```

**Time Complexity:** O(n).

**Auxiliary Space:** O(n) in the worst case.

### 17.10 sort()

Sorts the elements of an array in place.

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);

// Output: [10, 20, 30, 40]
```

**Time Complexity:** O(n log n) typically, depending on the JavaScript engine and input.

**Important:** Always provide a comparison function when sorting numbers because the default sort compares values as strings.

---

# Part 3: Objects vs Arrays

## 18. Key Differences Between Objects and Arrays

| Aspect | Objects | Arrays |
|---|---|---|
| Structure | Key-value pairs | Ordered collection |
| Access | O(1) average by key | O(1) by index |
| Insertion | O(1) average | O(1) amortized at end |
| Removal | O(1) average | O(1) at end, O(n) at beginning |
| Searching | O(n) by value | O(n) by value |
| Iteration | O(n) | O(n) |
| Best Use | Key-value storage | Ordered collections |

## 19. When Should We Use Objects?

Use Objects when:

- You need to store related information.
- You want to access values using known keys.
- You need a mapping between IDs and values.
- You need to store configuration data.
- You need to count the frequency of values.

### Example

```javascript
const userDetails = {
  id: 101,
  name: "Kishan",
  designation: "React Native Developer",
};

console.log(userDetails.name);
```

## 20. When Should We Use Arrays?

Use Arrays when:

- You need to store an ordered collection.
- You need to access elements by index.
- You frequently add or remove elements at the end.
- You need to iterate, filter, or transform data.
- You need to display lists in an application.

### Example

```javascript
const developers = [
  "Kishan",
  "Rahul",
  "Amit",
  "Vivek",
];

const updatedDevelopers = developers.filter(
  developer => developer !== "Amit"
);

console.log(updatedDevelopers);
```

---

# Part 4: Practical React Native Examples

## 21. Example 1: Product List Using Arrays

In a React Native application, product data is commonly stored in an array.

```javascript
const products = [
  { id: 1, name: "Mobile", price: 15000 },
  { id: 2, name: "Laptop", price: 50000 },
  { id: 3, name: "Tablet", price: 20000 },
];

const affordableProducts = products.filter(
  product => product.price < 25000
);

console.log(affordableProducts);
```

**Time Complexity:** O(n).

**Use Case:** Filtering products based on price.

## 22. Example 2: User Lookup Using Objects

When we know the user ID, we can use an object to look up user information.

```javascript
const users = {
  101: {
    name: "Kishan",
    role: "Developer",
  },
  102: {
    name: "Rahul",
    role: "Designer",
  },
};

console.log(users[101]);
```

**Output:**

```javascript
{
  name: "Kishan",
  role: "Developer"
}
```

**Average Time Complexity:** O(1).

**Use Case:** Looking up user information using a known ID.

## 23. Example 3: Counting Product Categories

```javascript
const categories = [
  "Mobile",
  "Laptop",
  "Mobile",
  "Tablet",
  "Laptop",
  "Mobile",
];

function countCategories(arr) {
  const result = {};

  for (const category of arr) {
    result[category] = (result[category] || 0) + 1;
  }

  return result;
}

console.log(countCategories(categories));
```

**Output:**

```javascript
{
  Mobile: 3,
  Laptop: 2,
  Tablet: 1
}
```

**Time Complexity:** O(n) average.

**Use Case:** Product category counts, dashboard statistics, and frequency analysis.

---

# Part 5: Important Interview Questions

## 24. Interview Questions and Answers

**Q1. What is the difference between an Array and an Object in JavaScript?**

An Array stores an ordered collection of elements accessed using indexes, whereas an Object stores key-value pairs accessed using property names.

**Q2. What is the time complexity of accessing an object property?**

O(1) average.

**Q3. What is the time complexity of searching for a value in an object?**

O(n), because we may need to iterate through all properties.

**Q4. What is the time complexity of accessing an array element by index?**

O(1).

**Q5. Why is push() generally faster than unshift()?**

`push()` adds an element at the end without shifting existing elements. `unshift()` adds an element at the beginning and requires existing elements to shift.

**Q6. What is the difference between pop() and shift()?**

- `pop()` removes the last element in O(1).
- `shift()` removes the first element in O(n).

**Q7. What is the time complexity of map()?**

O(n), because it processes each element.

**Q8. What is the difference between map() and forEach()?**

- `map()` returns a new array containing transformed values.
- `forEach()` executes a callback for each element and returns `undefined`.

**Q9. What is the difference between slice() and splice()?**

- `slice()` returns a shallow copy of a selected portion without changing the original array.
- `splice()` modifies the original array by adding, removing, or replacing elements.

**Q10. What is the time complexity of Object.keys()?**

O(n), because it processes all enumerable own string-keyed property names.

**Q11. What is the time complexity of sorting an array?**

O(n log n) is a typical complexity for efficient sorting, although the actual behavior depends on the implementation and input.

**Q12. When should you use an Object instead of an Array?**

Use an Object when you need key-value storage and direct access through known keys. Use an Array when you need an ordered collection of elements.

---

# Part 6: Practice Questions

## 25. Coding Practice

Try solving these problems yourself before checking the solutions.

### Question 1: Find the First Element

Write a function that returns the first element of an array.

```javascript
// Input
[10, 20, 30, 40]

// Expected Output
10
```

### Question 2: Add an Element at the End

Write a function that adds a new element at the end of an array.

```javascript
// Input
[10, 20, 30]

// Add 40

// Expected Output
[10, 20, 30, 40]
```

### Question 3: Remove the First Element

Write a function that removes the first element from an array.

```javascript
// Input
[10, 20, 30, 40]

// Expected Output
[20, 30, 40]
```

### Question 4: Find a User by ID

Write a function that returns a user's details using their ID.

```javascript
const users = {
  101: "Kishan",
  102: "Rahul",
  103: "Amit",
};

// Input
102

// Expected Output
"Rahul"
```

### Question 5: Count Array Elements

Write a function that counts how many times each element appears.

```javascript
// Input
["A", "B", "A", "C", "B", "A"]

// Expected Output
{
  A: 3,
  B: 2,
  C: 1
}
```

### Question 6: Find a Product by Name

Write a function that searches for a product by name.

```javascript
const products = [
  { id: 1, name: "Mobile" },
  { id: 2, name: "Laptop" },
  { id: 3, name: "Tablet" },
];

// Input
"Laptop"

// Expected Output
{ id: 2, name: "Laptop" }
```

## 26. Practice Solutions

### Solution 1: Find the First Element

```javascript
function getFirstElement(arr) {
  return arr[0];
}

console.log(getFirstElement([10, 20, 30, 40]));

// Output: 10
```

**Time Complexity:** O(1).

### Solution 2: Add an Element at the End

```javascript
function addElement(arr, value) {
  arr.push(value);
  return arr;
}

console.log(addElement([10, 20, 30], 40));

// Output: [10, 20, 30, 40]
```

**Time Complexity:** O(1) amortized.

### Solution 3: Remove the First Element

```javascript
function removeFirstElement(arr) {
  arr.shift();
  return arr;
}

console.log(removeFirstElement([10, 20, 30, 40]));

// Output: [20, 30, 40]
```

**Time Complexity:** O(n).

### Solution 4: Find a User by ID

```javascript
const users = {
  101: "Kishan",
  102: "Rahul",
  103: "Amit",
};

function findUser(id) {
  return users[id];
}

console.log(findUser(102));

// Output: Rahul
```

**Average Time Complexity:** O(1).

### Solution 5: Count Array Elements

```javascript
function countElements(arr) {
  const frequency = {};

  for (const item of arr) {
    frequency[item] = (frequency[item] || 0) + 1;
  }

  return frequency;
}

console.log(countElements(["A", "B", "A", "C", "B", "A"]));
```

**Output:**

```javascript
{
  A: 3,
  B: 2,
  C: 1
}
```

**Time Complexity:** O(n) average.

### Solution 6: Find a Product by Name

```javascript
const products = [
  { id: 1, name: "Mobile" },
  { id: 2, name: "Laptop" },
  { id: 3, name: "Tablet" },
];

function findProduct(products, productName) {
  return products.find(
    product => product.name === productName
  );
}

console.log(findProduct(products, "Laptop"));

// Output: { id: 2, name: "Laptop" }
```

**Time Complexity:** O(n) worst case.

---

# 27. Chapter Summary

## Important Concepts

- Objects store data in key-value pairs.
- Arrays store ordered collections of elements.
- Object insertion, deletion, and direct access are typically O(1) average.
- Searching for an object value is O(n).
- Object.keys(), Object.values(), and Object.entries() are O(n).
- Array access by index is O(1).
- push() and pop() are O(1) amortized and O(1), respectively.
- shift() and unshift() are O(n).
- Searching in an array is O(n).
- forEach(), map(), and filter() are O(n).
- Efficient sorting is typically O(n log n).

## Quick Revision Table

| Operation | Object | Array |
|---|---|---|
| Access | O(1) average by key | O(1) by index |
| Insertion | O(1) average | O(1) amortized at end |
| Removal | O(1) average | O(1) at end |
| Search | O(1) average by key, O(n) by value | O(n) |
| Iteration | O(n) | O(n) |

## Final Learning Checklist

- [ ] Understand Object operations and their complexity.
- [ ] Understand Array operations and their complexity.
- [ ] Know the difference between push() and unshift().
- [ ] Know the difference between pop() and shift().
- [ ] Understand slice() and splice().
- [ ] Understand map(), filter(), and forEach().
- [ ] Know when to use Objects and Arrays.
- [ ] Complete all six coding practice questions.
- [ ] Explain the complexity of each solution.

---
