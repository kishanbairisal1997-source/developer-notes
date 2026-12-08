# **Part 07: JavaScript Array Methods —&#x20;**`map()`**,&#x20;**`filter()`**,&#x20;**`reduce()`**&#x20;and Chaining**

## **1. Quick Recap:&#x20;**`map()`

The `map()` method executes a callback function for every array element and returns a **new array**.

```
const numbers = [1, 2, 3, 4];

const doubled = numbers.map((num) => num * 2);

console.log(doubled);
// [2, 4, 6, 8]
```

## **2.&#x20;**`filter()`**&#x20;Method**

The `filter()` method creates a new array containing only the elements that satisfy a condition.

**Syntax:**

```
array.filter((currentValue, index, array) => {
  return condition;
});
```

**Example: Find numbers greater than 10**

```
const numbers = [5, 10, 15, 20, 25];

const result = numbers.filter((num) => {
  return num > 10;
});

console.log(result);
// [15, 20, 25]
```

**Remember:**

- `filter()` returns a new array.
- It can return multiple matching elements.
- If no elements match, it returns an empty array `[]`.
- It does not modify the original array.

## **3.&#x20;**`reduce()`**&#x20;Method**

The `reduce()` method executes a callback for each array element and combines the results into a **single value**.

For example, we can use it to calculate the sum of an array.

**Syntax:**

```
array.reduce((accumulator, currentValue, index, array) => {
  return updatedAccumulator;
}, initialValue);
```

### **Important callback parameters**

| Parameter      | Meaning                       |
| -------------- | ----------------------------- |
| `accumulator`  | Stores the accumulated result |
| `currentValue` | Current array element         |
| `index`        | Current element's index       |
| `array`        | Original array                |

### **Example: Calculate the sum**

```
const numbers = [5, 6, 2];

const sum = numbers.reduce((accumulator, currentValue) => {
  return accumulator + currentValue;
}, 7);

console.log(sum);
// 20
```

**How it works:**

- Initial accumulator = `7`
- Add `5` → `12`
- Add `6` → `18`
- Add `2` → `20`

The final result is `20`.

**Important:** The initial value is optional, but providing one is generally a good practice. It also makes the behavior predictable for empty arrays.

## **4. Method Chaining**

Method chaining means calling multiple array methods one after another.

The output of one method becomes the input of the next method.

### **Example: Multiply by 2, filter values greater than 10, and calculate their sum**

```
const numbers = [2, 3, 4, 6, 8];

const result = numbers
  .map((num) => num * 2)
  .filter((num) => num > 10)
  .reduce((accumulator, num) => accumulator + num, 0);

console.log(result);
// 28
```

**Step-by-step execution:**

**Original array**

# **&#x20;[2, 3, 4, 6, 8]**

`map()`**&#x20;— multiply each element by 2**

## **[4, 6, 8, 12, 16]**

`filter()`**&#x20;— keep values greater than 10**

## **[12, 16]**

`reduce()`**&#x20;— calculate the sum**

# **28**

## **5. Flattening an Array**

Flattening means converting a nested array into a single-dimensional array.

JavaScript provides the `flat()` method.

```
const numbers = [
  [1, 2],
  [3, 4],
  [5, [6, 7]]
];

console.log(numbers.flat());
// [1, 2, 3, 4, 5, [6, 7]]
```

By default, `flat()` flattens one level.

To flatten all nested levels, use `Infinity`:

```
console.log(numbers.flat(Infinity));

// [1, 2, 3, 4, 5, 6, 7]
```

## **6. Important Differences**

| Method      | Purpose                             | Returns                  |
| ----------- | ----------------------------------- | ------------------------ |
| `forEach()` | Performs an action for each element | `undefined`              |
| `map()`     | Transforms each element             | New array                |
| `filter()`  | Selects matching elements           | New array                |
| `reduce()`  | Combines elements into a result     | Single accumulated value |

## **7. Practice Challenges**

**Challenge 1: Find the square root of each element.**

```
const numbers = [25, 36, 49, 64, 81];

// Expected: [5, 6, 7, 8, 9]
```

**Challenge 2: Multiply each element by 2 and return only values greater than 10.**

```
const numbers = [2, 3, 4, 6, 8];

// Expected: [12, 16]
```

**Challenge 3: Calculate the sum of all array elements using&#x20;**`reduce()`**.**

```
const numbers = [10, 20, 30, 40];

// Expected: 100
```

**Challenge 4: Flatten a nested array.**

```
const numbers = [[1, 2], [3, [4, 5]]];

// Expected: [1, 2, 3, 4, 5]
```

## **8. Interview Questions**

1. What is the difference between `map()` and `forEach()`?
2. What is the purpose of `filter()`?
3. What is an accumulator in `reduce()`?
4. What happens if `filter()` finds no matching elements?
5. What is method chaining?
6. What is array flattening?
7. What is the difference between `flat()` and `flat(Infinity)`?

## **9. Quick Revision**

- `map()` transforms array elements.
- `filter()` selects elements based on a condition.
- `reduce()` combines array elements into one result.
- Method chaining combines multiple methods.
- `flat()` converts nested arrays into a flatter array.
- These methods generally do not modify the original array.

