# **Part 06: Arrays in JavaScript**

## **1. What is an Array?**

An array is a special object used to store multiple values in a single variable.

Instead of creating separate variables, we can store related values together.

**Without an array:**

```
const friend1 = "Rahul";
const friend2 = "Amit";
const friend3 = "Vishal";
```

**With an array:**

```
const friends = ["Rahul", "Amit", "Vishal"];

console.log(friends);
```

An array can store different data types:

```
const myDetails = ["Kishan", 29, true, null];

console.log(myDetails);
```

## **2. Accessing Array Elements**

Array indexes start from `0`.

```
const friends = ["Rahul", "Amit", "Vishal", "Karan"];

console.log(friends[0]); // Rahul
console.log(friends[1]); // Amit
console.log(friends[2]); // Vishal
```

To access the last element:

```
console.log(friends[friends.length - 1]); // Karan
```

**Remember:**

- First index = `0`
- Last index = `length - 1`
- Array length = total number of elements

## **3. Array Length**

The `length` property returns the total number of elements.

```
const friends = ["Rahul", "Amit", "Vishal"];

console.log(friends.length); // 3
```

## **4. Traversing an Array**

Traversing means accessing array elements one by one.

### **A. For Loop**

```
const friends = ["Rahul", "Amit", "Vishal"];

for (let i = 0; i < friends.length; i++) {
  console.log(friends[i]);
}
```

### **B. For...in Loop**

Returns the array indexes.

```
const friends = ["Rahul", "Amit", "Vishal"];

for (let index in friends) {
  console.log(index);
}
```

### **C. For...of Loop**

Returns the array values.

```
const friends = ["Rahul", "Amit", "Vishal"];

for (let friend of friends) {
  console.log(friend);
}
```

### **D. forEach()**

Executes a callback function for every array element.

```
const friends = ["Rahul", "Amit", "Vishal"];

friends.forEach((element, index, array) => {
  console.log(element, index);
});
```

The callback receives:

- `element`: Current value.
- `index`: Current element's index.
- `array`: Original array.

**Important:** `forEach()` does not return a new array. Use `map()` when you need a transformed array.

## **5. Searching in an Array**

### **A.&#x20;**`indexOf()`

Returns the first matching element's index. Returns `-1` if the value is not found.

```
const friends = ["Rahul", "Amit", "Vishal", "Amit"];

console.log(friends.indexOf("Amit")); // 1
console.log(friends.indexOf("Karan")); // -1
```

### **B.&#x20;**`lastIndexOf()`

Returns the last matching element's index.

```
const friends = ["Rahul", "Amit", "Vishal", "Amit"];

console.log(friends.lastIndexOf("Amit")); // 3
```

### **C.&#x20;**`includes()`

Checks whether an array contains a particular value.

Returns `true` or `false`.

```
const friends = ["Rahul", "Amit", "Vishal"];

console.log(friends.includes("Amit")); // true
console.log(friends.includes("Karan")); // false
```

### **D.&#x20;**`find()`

Returns the first element that satisfies the given condition.

```
const prices = [200, 300, 350, 400, 450, 500];

const result = prices.find(price => price < 400);

console.log(result); // 200
```

If no element matches, `find()` returns `undefined`.

## **6. Sorting and Reversing Arrays**

### **A.&#x20;**`sort()`

Sorts array elements in place.

**Sorting strings:**

```
const fruits = ["Banana", "Orange", "Apple", "Mango"];

fruits.sort();

console.log(fruits);
// ["Apple", "Banana", "Mango", "Orange"]
```

**Sorting numbers in ascending order:**

```
const numbers = [25, 100, 5, 40, 10];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [5, 10, 25, 40, 100]
```

**Sorting numbers in descending order:**

```
const numbers = [25, 100, 5, 40, 10];

numbers.sort((a, b) => b - a);

console.log(numbers);
// [100, 40, 25, 10, 5]
```

**Important:** Without a compare function, `sort()` sorts values as strings. This can produce unexpected results with numbers.

### **B.&#x20;**`reverse()`

Reverses the order of array elements.

```
const fruits = ["Apple", "Banana", "Mango"];

fruits.reverse();

console.log(fruits);
// ["Mango", "Banana", "Apple"]
```

Both `sort()` and `reverse()` modify the original array.

## **7. Adding and Removing Array Elements**

These methods are commonly used for array CRUD operations.

### **A.&#x20;**`push()`

Adds one or more elements at the end of an array.

```
const animals = ["Dog", "Cat"];

animals.push("Cow");

console.log(animals);
// ["Dog", "Cat", "Cow"]
```

Returns the new array length.

### **B.&#x20;**`unshift()`

Adds one or more elements at the beginning.

```
const animals = ["Dog", "Cat"];

animals.unshift("Cow");

console.log(animals);
// ["Cow", "Dog", "Cat"]
```

Returns the new array length.

### **C.&#x20;**`pop()`

Removes the last element and returns the removed element.

```
const animals = ["Dog", "Cat", "Cow"];

const removed = animals.pop();

console.log(removed); // Cow
console.log(animals); // ["Dog", "Cat"]
```

### **D.&#x20;**`shift()`

Removes the first element and returns the removed element.

```
const animals = ["Dog", "Cat", "Cow"];

const removed = animals.shift();

console.log(removed); // Dog
console.log(animals); // ["Cat", "Cow"]
```

### **Quick Comparison**

| Method      | Action | Position  |
| ----------- | ------ | --------- |
| `push()`    | Add    | End       |
| `unshift()` | Add    | Beginning |
| `pop()`     | Remove | End       |
| `shift()`   | Remove | Beginning |

## **8.&#x20;**`splice()`**&#x20;Method**

The `splice()` method adds, removes, or replaces elements in an array.

**Syntax:**

```
array.splice(start, deleteCount, item1, item2);
```

### **A. Add an Element**

```
const months = ["Jan", "Feb", "March"];

months.splice(3, 0, "April");

console.log(months);
// ["Jan", "Feb", "March", "April"]
```

### **B. Update an Element**

```
const months = ["Jan", "march", "April", "June"];

const index = months.indexOf("march");

if (index !== -1) {
  months.splice(index, 1, "March");
}

console.log(months);
// ["Jan", "March", "April", "June"]
```

### **C. Delete an Element**

```
const months = ["Jan", "Feb", "March", "April"];

months.splice(1, 1);

console.log(months);
// ["Jan", "March", "April"]
```

**Important:**

- `splice()` modifies the original array.
- It returns an array containing the removed elements.
- If no elements are removed, it returns an empty array.

## **9.&#x20;**`map()`**&#x20;Method**

The `map()` method executes a callback for every element and returns a new array containing the callback results.

**Example: Multiply each number by 2**

```
const numbers = [2, 3, 4, 5];

const result = numbers.map(num => num * 2);

console.log(result);
// [4, 6, 8, 10]
```

**Example: Square root of each number**

```
const numbers = [25, 36, 49, 64];

const result = numbers.map(num => Math.sqrt(num));

console.log(result);
// [5, 6, 7, 8]
```

**Important:**

- `map()` returns a new array.
- It does not modify the original array.
- Always return the value you want in the new array.

## **10.&#x20;**`map()`**&#x20;vs&#x20;**`forEach()`

| Feature        | `map()`                           | `forEach()`                        |
| -------------- | --------------------------------- | ---------------------------------- |
| Purpose        | Transform elements                | Perform an action for each element |
| Returns        | New array                         | `undefined`                        |
| Original array | Not modified by the method itself | Not modified by the method itself  |
| Common use     | Creating a new list               | Logging or performing actions      |

**Example:**

```
const numbers = [1, 2, 3];

const mapped = numbers.map(num => num * 2);

const forEachResult = numbers.forEach(num => num * 2);

console.log(mapped);         // [2, 4, 6]
console.log(forEachResult);  // undefined
```

## **Quick Revision**

| Method          | Purpose                           |
| --------------- | --------------------------------- |
| `length`        | Get array length                  |
| `indexOf()`     | Find first matching index         |
| `lastIndexOf()` | Find last matching index          |
| `includes()`    | Check whether a value exists      |
| `find()`        | Find first matching element       |
| `forEach()`     | Execute callback for each element |
| `sort()`        | Sort array elements               |
| `reverse()`     | Reverse array order               |
| `push()`        | Add at the end                    |
| `unshift()`     | Add at the beginning              |
| `pop()`         | Remove from the end               |
| `shift()`       | Remove from the beginning         |
| `splice()`      | Add, remove, or replace elements  |
| `map()`         | Create a new transformed array    |

## **Practice Questions**

1. Create an array containing five of your favourite programming languages.
2. Print every element using a `for` loop.
3. Print every element using `forEach()`.
4. Find the last element using the `length` property.
5. Check whether `"JavaScript"` exists using `includes()`.
6. Find the first number greater than 50 using `find()`.
7. Sort an array of numbers in ascending and descending order.
8. Add an element at the beginning and end of an array.
9. Remove the first and last elements.
10. Use `splice()` to add, update, and delete an element.
11. Use `map()` to multiply every number by 2.

## **Interview Points**

- What is an array in JavaScript?
- What is the difference between `for...in` and `for...of`?
- What is the difference between `map()` and `forEach()`?
- What is the difference between `splice()` and `slice()`?
- What is the difference between `push()` and `unshift()`?
- Does `sort()` modify the original array?
- What does `find()` return when no element matches?

