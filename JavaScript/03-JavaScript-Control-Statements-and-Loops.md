# JavaScript Control Statements and Loops

## 1. What Are Control Statements?

Control statements control the flow of program execution.

They help JavaScript decide:
- Which code should execute.
- When code should execute.
- How many times code should repeat.

## 2. If...Else Statement

The `if...else` statement executes code based on a condition.

**Example:**

```javascript
let weather = "rain";

if (weather === "rain") {
  console.log("Take a raincoat");
} else {
  console.log("No need for a raincoat");
}
```

### If...Else If...Else

Use `else if` when you have multiple conditions.

```javascript
let marks = 75;

if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 75) {
  console.log("Grade B");
} else if (marks >= 50) {
  console.log("Grade C");
} else {
  console.log("Fail");
}
```

## 3. Leap Year Program

A leap year has 366 days instead of 365.

Rules:
1. A year divisible by 400 is a leap year.
2. A year divisible by 100 but not 400 is not a leap year.
3. A year divisible by 4 but not 100 is a leap year.
4. Other years are not leap years.

```javascript
let year = 2024;

if (year % 400 === 0) {
  console.log("Leap year");
} else if (year % 100 === 0) {
  console.log("Not a leap year");
} else if (year % 4 === 0) {
  console.log("Leap year");
} else {
  console.log("Not a leap year");
}
```

## 4. Truthy and Falsy Values

JavaScript evaluates values as either truthy or falsy when used in conditions.

### Falsy Values

There are exactly seven falsy values in JavaScript:

```javascript
false
0
-0
0n
""
null
undefined
NaN
```

### Truthy Values

Values that are not falsy are truthy.

Examples:

```javascript
if ("Kishan") {
  console.log("This is truthy");
}

if ([]) {
  console.log("Empty array is truthy");
}

if ({}) {
  console.log("Empty object is truthy");
}
```

**Important:** Empty arrays and empty objects are truthy in JavaScript.

## 5. Ternary Operator

The ternary operator is a shorter way to write a simple `if...else` condition.

**Syntax:**

```javascript
condition ? expressionIfTrue : expressionIfFalse;
```

**Example:**

```javascript
let age = 20;

let result = age >= 18
  ? "You can vote"
  : "You cannot vote";

console.log(result);
```

Use ternary operators for simple conditions. For complex logic, prefer `if...else`.

## 6. Switch Statement

The `switch` statement executes a matching case based on an expression.

**Example:**

```javascript
let area = "circle";

let PI = 3.14;
let radius = 5;
let length = 10;
let breadth = 5;

switch (area) {
  case "circle":
    console.log(PI * radius ** 2);
    break;

  case "rectangle":
    console.log(length * breadth);
    break;

  case "triangle":
    console.log((length * breadth) / 2);
    break;

  default:
    console.log("Please enter valid data");
}
```

### What Is Break?

`break` terminates the current `switch` or loop.

Without `break`, execution continues into the following cases. This is called fall-through.

### What Is Default?

`default` executes when no case matches.

## 7. Break and Continue

Both statements are used inside loops, but they work differently.

### Break

Stops the entire loop.

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    break;
  }

  console.log(i);
}

// Output: 1, 2
```

### Continue

Skips the current iteration and moves to the next iteration.

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue;
  }

  console.log(i);
}

// Output: 1, 2, 4, 5
```

## 8. While Loop

A `while` loop executes code as long as its condition is true.

**Syntax:**

```javascript
while (condition) {
  // Code to execute
}
```

**Example:**

```javascript
let num = 1;

while (num <= 5) {
  console.log(num);
  num++;
}
```

Output:

```text
1
2
3
4
5
```

**Important:** Always update the loop variable when necessary. Otherwise, you may create an infinite loop.

## 9. Do...While Loop

A `do...while` loop executes its code at least once, even if the condition is false.

**Syntax:**

```javascript
do {
  // Code to execute
} while (condition);
```

**Example:**

```javascript
let num = 10;

do {
  console.log(num);
  num++;
} while (num <= 5);
```

Output:

```text
10
```

The code runs once before JavaScript checks the condition.

## 10. For Loop

A `for` loop is useful when you know how many times you want to repeat something.

**Syntax:**

```javascript
for (initialization; condition; increment) {
  // Code to execute
}
```

**Example:**

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

The three parts:

1. Initialization: `let i = 1`
2. Condition: `i <= 5`
3. Update: `i++`

## 11. Multiplication Table Using a For Loop

Let's print the multiplication table of 12.

```javascript
let tableOf = 12;

for (let num = 1; num <= 10; num++) {
  console.log(
    tableOf + " * " + num + " = " + tableOf * num
  );
}
```

### Using Template Literals

```javascript
let tableOf = 12;

for (let num = 1; num <= 10; num++) {
  console.log(`${tableOf} * ${num} = ${tableOf * num}`);
}
```

Template literals make it easier to combine strings and variables.

## 12. Difference Between Loops

| Loop | When to Use |
|---|---|
| `for` | When the number of iterations is known |
| `while` | When repetition depends on a condition |
| `do...while` | When code must execute at least once |

## Quick Revision

| Concept | Remember |
|---|---|
| `if` | Executes code when condition is truthy |
| `else` | Executes when the `if` condition is falsy |
| `else if` | Checks additional conditions |
| Ternary | Short form of simple `if...else` |
| `switch` | Matches a value against cases |
| `break` | Stops a loop or switch |
| `continue` | Skips the current loop iteration |
| `while` | Checks condition before execution |
| `do...while` | Executes once before checking condition |
| `for` | Uses initialization, condition, and update |

## Practice Questions

1. Write a program to check whether a number is positive, negative, or zero.
2. Write a program to check whether a year is a leap year.
3. Write a program to find the largest of three numbers.
4. Write a program to check whether a person is eligible to vote.
5. Print numbers from 1 to 100 using a `for` loop.
6. Print all even numbers between 1 and 50.
7. Print the multiplication table of 7.
8. Find the sum of numbers from 1 to 10.
9. Explain the difference between `while` and `do...while`.
10. Explain the difference between `break` and `continue`.

## Interview Points

- What are control statements?
- What is the difference between `if...else` and `switch`?
- What are truthy and falsy values?
- Why does a `do...while` loop execute at least once?
- What causes an infinite loop?
- What is the difference between `break` and `continue`?

