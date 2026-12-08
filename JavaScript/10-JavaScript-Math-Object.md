# **Part 10: Math Object in JavaScript**

## **1. What is the Math Object?**

The JavaScript `Math` object provides built-in properties and methods for performing mathematical operations.

Example:

```
console.log(Math.PI);
// 3.141592653589793
```

**Note:** You don't need to create a Math object using `new`.

## **2.&#x20;**`Math.round()`

Rounds a number to the nearest integer.

```
console.log(Math.round(10.501)); // 11
console.log(Math.round(10.4));   // 10
console.log(Math.round(10.5));   // 11
```

## **3.&#x20;**`Math.pow()`

Returns a number raised to a specified power.

```
console.log(Math.pow(2, 3));
// 8
```

You can also use the exponentiation operator:

```
console.log(2 ** 3);
// 8
```

## **4.&#x20;**`Math.sqrt()`

Returns the square root of a number.

```
console.log(Math.sqrt(25)); // 5
console.log(Math.sqrt(81)); // 9
console.log(Math.sqrt(64)); // 8
```

## **5.&#x20;**`Math.abs()`

Returns the absolute value of a number (removes its negative sign).

```
console.log(Math.abs(-55));   // 55
console.log(Math.abs(-55.5)); // 55.5
console.log(Math.abs(4 - 6)); // 2
```

## **6.&#x20;**`Math.ceil()`

Rounds a number **up** to the nearest integer.

```
console.log(Math.ceil(4.51)); // 5
console.log(Math.ceil(99.01)); // 100
console.log(Math.ceil(4.1)); // 5
```

## **7.&#x20;**`Math.floor()`

Rounds a number **down** to the nearest integer.

```
console.log(Math.floor(4.7)); // 4
console.log(Math.floor(99.1)); // 99
console.log(Math.floor(4.1)); // 4
```

## **8.&#x20;**`Math.min()`

Returns the smallest value from the given numbers.

```
console.log(Math.min(0, 150, 30, 20, -8, -200));

// -200
```

## **9.&#x20;**`Math.max()`

Returns the largest value from the given numbers.

```
console.log(Math.max(0, 150, 30, 20, -8, -200));

// 150
```

## **10.&#x20;**`Math.random()`

Returns a random decimal number greater than or equal to `0` and less than `1`.

```
console.log(Math.random());
```

### **Generate a random number from 0 to 9**

```
const randomNumber = Math.floor(Math.random() * 10);

console.log(randomNumber);
```

### **Generate a random number from 1 to 10**

```
const randomNumber = Math.floor(Math.random() * 10) + 1;

console.log(randomNumber);
```

### **Generate a random number between any two integers**

```
const min = 5;
const max = 15;

const randomNumber =
  Math.floor(Math.random() * (max - min + 1)) + min;

console.log(randomNumber);
```

## **11.&#x20;**`Math.trunc()`

Removes the decimal part of a number and returns its integer part.

```
console.log(Math.trunc(4.6));   // 4
console.log(Math.trunc(-99.1)); // -99
```

**Important difference:**

- For positive numbers, `Math.trunc()` behaves like `Math.floor()`.
- For negative numbers, `Math.trunc()` behaves like `Math.ceil()`.

## **12. Important Math Methods — Quick Table**

| Method          | Purpose                   |
| --------------- | ------------------------- |
| `Math.PI`       | Returns the value of PI   |
| `Math.round()`  | Rounds to nearest integer |
| `Math.pow()`    | Calculates power          |
| `Math.sqrt()`   | Calculates square root    |
| `Math.abs()`    | Returns absolute value    |
| `Math.ceil()`   | Rounds upward             |
| `Math.floor()`  | Rounds downward           |
| `Math.min()`    | Returns smallest value    |
| `Math.max()`    | Returns largest value     |
| `Math.random()` | Generates random decimal  |
| `Math.trunc()`  | Removes decimal part      |

## **13. Practice Challenges**

**Challenge 1:** Round `12.7` to the nearest integer.

**Challenge 2:** Find the square root of `144`.

**Challenge 3:** Find the largest and smallest values.

```
const numbers = [10, 25, 5, 80, 45];
```

**Challenge 4:** Generate a random number between 1 and 100.

**Challenge 5:** Find the absolute value of `-250`.

## **14. Interview Questions**

1. What is the JavaScript Math object?
2. What is the difference between `Math.round()` and `Math.floor()`?
3. What is the difference between `Math.ceil()` and `Math.trunc()`?
4. How does `Math.random()` work?
5. How can you generate a random number between 1 and 10?
6. What is the difference between `Math.pow()` and `**`?

## **15. Quick Revision**

- `Math` provides mathematical properties and methods.
- `Math.round()` rounds to the nearest integer.
- `Math.ceil()` rounds upward.
- `Math.floor()` rounds downward.
- `Math.trunc()` removes the decimal part.
- `Math.abs()` returns an absolute value.
- `Math.sqrt()` calculates square roots.
- `Math.random()` generates random decimals between 0 and 1.
