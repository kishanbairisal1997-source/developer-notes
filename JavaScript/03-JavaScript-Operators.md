# JavaScript – Part 03: Conditional Statements and Loops


## Table of Contents

1. Introduction to Conditional Statements
2. if Statement
3. if...else Statement
4. if...else if...else Statement
5. Nested if Statement
6. switch Statement
7. Introduction to Loops
8. for Loop
9. while Loop
10. do...while Loop
11. break Statement
12. continue Statement
13. for...of Loop
14. for...in Loop
15. Difference Between Loops
16. Practical Examples
17. Practice Questions
18. Coding Challenges
19. Interview Questions
20. React Native Connection
21. Learning Checklist

---

## 1. Introduction to Conditional Statements

### What are Conditional Statements?

Conditional statements allow a program to make decisions based on specified conditions.

They execute different blocks of code depending on whether a condition evaluates to `true` or `false`.

**Real-world example:**

Imagine a login screen:

- If the user enters valid credentials, show the home screen.
- Otherwise, display an error message.

### Types of Conditional Statements

1. `if`
2. `if...else`
3. `if...else if...else`
4. Nested `if`
5. `switch`

---

## 2. if Statement

The `if` statement executes a block of code only when the specified condition is true.

### Syntax

```javascript
if (condition) {
    // Code executes when condition is true
}
```

### Example

```javascript
let age = 29;

if (age >= 18) {
    console.log("Kishan is eligible to vote.");
}
```

**Output:**

```text
Kishan is eligible to vote.
```

### Example: Check Developer Experience

```javascript
let experience = 4.5;

if (experience >= 4) {
    console.log("Experienced Developer");
}
```

**Output:**

```text
Experienced Developer
```

**Important:** If the condition is false, the code inside the `if` block will not execute.

---

## 3. if...else Statement

The `if...else` statement executes one block when the condition is true and another block when it is false.

### Syntax

```javascript
if (condition) {
    // Executes when true
} else {
    // Executes when false
}
```

### Example

```javascript
let age = 16;

if (age >= 18) {
    console.log("Eligible to vote");
} else {
    console.log("Not eligible to vote");
}
```

**Output:**

```text
Not eligible to vote
```

### Example: Check Even or Odd

```javascript
let number = 25;

if (number % 2 === 0) {
    console.log("Even Number");
} else {
    console.log("Odd Number");
}
```

**Output:**

```text
Odd Number
```

---

## 4. if...else if...else Statement

When multiple conditions need to be checked, use `else if`.

### Syntax

```javascript
if (condition1) {
    // Code
} else if (condition2) {
    // Code
} else if (condition3) {
    // Code
} else {
    // Default code
}
```

### Example: Developer Experience Level

```javascript
let experience = 4.5;

if (experience < 1) {
    console.log("Fresher Developer");
} else if (experience < 3) {
    console.log("Junior Developer");
} else if (experience < 5) {
    console.log("Mid-Level Developer");
} else {
    console.log("Senior-Level Developer");
}
```

**Output:**

```text
Mid-Level Developer
```

### Example: Student Grade

```javascript
let marks = 85;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 75) {
    console.log("Grade B");
} else if (marks >= 60) {
    console.log("Grade C");
} else if (marks >= 40) {
    console.log("Grade D");
} else {
    console.log("Fail");
}
```

**Output:**

```text
Grade B
```

**Important:** JavaScript checks conditions from top to bottom. The first matching block executes, and the remaining conditions are skipped.

---

## 5. Nested if Statement

A nested `if` statement means placing one `if` statement inside another `if` statement.

### Syntax

```javascript
if (condition1) {
    if (condition2) {
        // Code
    }
}
```

### Example: Login Validation

```javascript
let isLoggedIn = true;
let hasPermission = true;

if (isLoggedIn) {
    if (hasPermission) {
        console.log("Welcome Kishan!");
    } else {
        console.log("Access Denied");
    }
} else {
    console.log("Please Login");
}
```

**Output:**

```text
Welcome Kishan!
```

### Example: Job Eligibility

```javascript
let experience = 4.5;
let hasReactNativeSkills = true;

if (experience >= 4) {
    if (hasReactNativeSkills) {
        console.log("Eligible for Interview");
    } else {
        console.log("React Native Skills Required");
    }
} else {
    console.log("More Experience Required");
}
```

**Output:**

```text
Eligible for Interview
```

---

## 6. switch Statement

The `switch` statement is used when you want to execute different blocks of code based on the value of an expression.

### Syntax

```javascript
switch (expression) {
    case value1:
        // Code
        break;

    case value2:
        // Code
        break;

    default:
        // Default code
}
```

### Example: Select Programming Language

```javascript
let technology = "React Native";

switch (technology) {
    case "JavaScript":
        console.log("Learning JavaScript");
        break;

    case "React":
        console.log("Learning React");
        break;

    case "React Native":
        console.log("Building Mobile Applications");
        break;

    default:
        console.log("Technology Not Found");
}
```

**Output:**

```text
Building Mobile Applications
```

### What is break?

The `break` statement stops execution inside the switch block and exits the switch statement.

Without `break`, execution continues into the following cases until a `break` or the end of the switch is reached.

### Example Without break

```javascript
let day = 2;

switch (day) {
    case 1:
        console.log("Monday");

    case 2:
        console.log("Tuesday");

    case 3:
        console.log("Wednesday");
        break;

    default:
        console.log("Invalid Day");
}
```

**Output:**

```text
Tuesday
Wednesday
```

This behavior is called **fall-through**.

### Example: Day Selection

```javascript
let day = 5;

switch (day) {
    case 1:
        console.log("Monday");
        break;
    case 2:
        console.log("Tuesday");
        break;
    case 3:
        console.log("Wednesday");
        break;
    case 4:
        console.log("Thursday");
        break;
    case 5:
        console.log("Friday");
        break;
    case 6:
        console.log("Saturday");
        break;
    case 7:
        console.log("Sunday");
        break;
    default:
        console.log("Invalid Day");
}
```

**Output:**

```text
Friday
```

**Important:** `switch` uses strict equality (`===`) when comparing the expression with case values.

---

## 7. Introduction to Loops

### What are Loops?

Loops are used to execute a block of code repeatedly while a specified condition is satisfied or while items remain in a collection.

**Without a loop:**

```javascript
console.log("Kishan");
console.log("Kishan");
console.log("Kishan");
console.log("Kishan");
console.log("Kishan");
```

**Using a loop:**

```javascript
for (let i = 1; i <= 5; i++) {
    console.log("Kishan");
}
```

**Output:**

```text
Kishan
Kishan
Kishan
Kishan
Kishan
```

### Types of Loops in JavaScript

1. `for`
2. `while`
3. `do...while`
4. `for...of`
5. `for...in`

---

## 8. for Loop

The `for` loop is commonly used when you know how many times you want to execute a block of code.

### Syntax

```javascript
for (initialization; condition; increment) {
    // Code to execute
}
```

### Three Main Parts

| Part | Description |
|---|---|
| Initialization | Runs once before the loop starts |
| Condition | Checked before every iteration |
| Increment/Decrement | Updates the loop variable after each iteration |

### Example

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

**Output:**

```text
1
2
3
4
5
```

### Example: Print Developer Name Five Times

```javascript
for (let i = 1; i <= 5; i++) {
    console.log("Kishan Bairisal");
}
```

### Example: Print Even Numbers

```javascript
for (let i = 2; i <= 10; i += 2) {
    console.log(i);
}
```

**Output:**

```text
2
4
6
8
10
```

### Example: Calculate Sum of Numbers

```javascript
let sum = 0;

for (let i = 1; i <= 5; i++) {
    sum += i;
}

console.log("Total:", sum);
```

**Output:**

```text
Total: 15
```

### Example: Reverse Loop

```javascript
for (let i = 5; i >= 1; i--) {
    console.log(i);
}
```

**Output:**

```text
5
4
3
2
1
```

---

## 9. while Loop

The `while` loop executes a block of code as long as the condition is true.

### Syntax

```javascript
while (condition) {
    // Code
    // Update condition variable
}
```

### Example

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

**Output:**

```text
1
2
3
4
5
```

### Example: Calculate Sum

```javascript
let i = 1;
let sum = 0;

while (i <= 5) {
    sum += i;
    i++;
}

console.log(sum);
```

**Output:**

```text
15
```

**Important:** Always make sure the condition can eventually become false. Otherwise, the loop may run indefinitely.

---

## 10. do...while Loop

The `do...while` loop executes the code block at least once before checking the condition.

### Syntax

```javascript
do {
    // Code
} while (condition);
```

### Example

```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

**Output:**

```text
1
2
3
4
5
```

### Important Difference

Even if the condition is false initially, the `do` block executes once.

```javascript
let i = 10;

do {
    console.log("Kishan");
} while (i < 5);
```

**Output:**

```text
Kishan
```

---

## 11. break Statement

The `break` statement immediately terminates the nearest enclosing loop or switch statement.

### Example

```javascript
for (let i = 1; i <= 10; i++) {
    if (i === 5) {
        break;
    }

    console.log(i);
}
```

**Output:**

```text
1
2
3
4
```

When `i` becomes 5, the loop stops completely.

### Real-World Example: Find a User

```javascript
const users = ["Amit", "Rahul", "Kishan", "Vishal"];

for (let i = 0; i < users.length; i++) {
    if (users[i] === "Kishan") {
        console.log("User Found");
        break;
    }
}
```

**Output:**

```text
User Found
```

---

## 12. continue Statement

The `continue` statement skips the current iteration and moves to the next iteration of the loop.

### Example

```javascript
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

**Output:**

```text
1
2
4
5
```

The value `3` is skipped, but the loop continues.

### Example: Print Only Odd Numbers

```javascript
for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
        continue;
    }

    console.log(i);
}
```

**Output:**

```text
1
3
5
7
9
```

### Difference Between break and continue

| break | continue |
|---|---|
| Terminates the loop | Skips the current iteration |
| Stops further iterations | Continues with the next iteration |
| Exits the nearest loop | Does not exit the loop |

---

## 13. for...of Loop

The `for...of` loop is used to iterate over iterable values such as arrays and strings.

### Example: Iterate an Array

```javascript
const skills = ["JavaScript", "React", "React Native"];

for (const skill of skills) {
    console.log(skill);
}
```

**Output:**

```text
JavaScript
React
React Native
```

### Example: Iterate a String

```javascript
const name = "Kishan";

for (const character of name) {
    console.log(character);
}
```

**Output:**

```text
K
i
s
h
a
n
```

### Example: Calculate Total Marks

```javascript
const marks = [80, 90, 75, 85];

let total = 0;

for (const mark of marks) {
    total += mark;
}

console.log("Total Marks:", total);
```

**Output:**

```text
Total Marks: 330
```

**Important:** `for...of` works with iterable values such as arrays, strings, maps, and sets. Plain objects are not directly iterable with `for...of`.

---

## 14. for...in Loop

The `for...in` loop iterates over the enumerable string-keyed properties of an object.

### Example: Iterate an Object

```javascript
const developer = {
    name: "Kishan Bairisal",
    role: "React Native Developer",
    experience: 4.5
};

for (const key in developer) {
    console.log(key);
}
```

**Output:**

```text
name
role
experience
```

### Access Object Values

```javascript
const developer = {
    name: "Kishan Bairisal",
    role: "React Native Developer",
    experience: 4.5
};

for (const key in developer) {
    console.log(key + ":", developer[key]);
}
```

**Output:**

```text
name: Kishan Bairisal
role: React Native Developer
experience: 4.5
```

### Important: for...in with Arrays

Although `for...in` can iterate over array indexes, prefer `for...of` or array methods for normal array iteration.

```javascript
const skills = ["JavaScript", "React", "React Native"];

for (const index in skills) {
    console.log(index, skills[index]);
}
```

**Output:**

```text
0 JavaScript
1 React
2 React Native
```

---

## 15. Difference Between Loops

| Loop | Main Purpose | Checks Condition |
|---|---|---|
| `for` | Repeated execution with initialization and update | Before execution |
| `while` | Repeats while a condition is true | Before execution |
| `do...while` | Executes at least once | After execution |
| `for...of` | Iterates over iterable values | Iterates through values |
| `for...in` | Iterates over enumerable object keys | Iterates through keys |

### Which Loop Should You Use?

- Use `for` when you need an index or a known iteration count.
- Use `while` when repetition depends on a condition.
- Use `do...while` when the code must execute at least once.
- Use `for...of` when iterating through array values or other iterables.
- Use `for...in` when iterating through object keys.

---

## 16. Practical Examples

### Example 1: Find the Largest Number

```javascript
const numbers = [10, 50, 25, 80, 40];

let largest = numbers[0];

for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > largest) {
        largest = numbers[i];
    }
}

console.log("Largest Number:", largest);
```

**Output:**

```text
Largest Number: 80
```

### Example 2: Count Even and Odd Numbers

```javascript
const numbers = [10, 15, 20, 25, 30, 35];

let evenCount = 0;
let oddCount = 0;

for (const number of numbers) {
    if (number % 2 === 0) {
        evenCount++;
    } else {
        oddCount++;
    }
}

console.log("Even:", evenCount);
console.log("Odd:", oddCount);
```

**Output:**

```text
Even: 3
Odd: 3
```

### Example 3: Search for a Skill

```javascript
const skills = [
    "HTML",
    "CSS",
    "JavaScript",
    "React",
    "React Native"
];

let isSkillFound = false;

for (const skill of skills) {
    if (skill === "React Native") {
        isSkillFound = true;
        break;
    }
}

if (isSkillFound) {
    console.log("React Native skill found");
} else {
    console.log("Skill not found");
}
```

**Output:**

```text
React Native skill found
```

### Example 4: Multiplication Table

```javascript
let number = 5;

for (let i = 1; i <= 10; i++) {
    console.log(`${number} x ${i} = ${number * i}`);
}
```

**Output:**

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Example 5: Nested Loops

A nested loop means placing one loop inside another loop.

```javascript
for (let i = 1; i <= 3; i++) {
    for (let j = 1; j <= 2; j++) {
        console.log(`i: ${i}, j: ${j}`);
    }
}
```

**Output:**

```text
i: 1, j: 1
i: 1, j: 2
i: 2, j: 1
i: 2, j: 2
i: 3, j: 1
i: 3, j: 2
```

**Important:** The inner loop completes all its iterations for every single iteration of the outer loop.

---

## 17. Practice Questions

### Basic Questions

1. What are conditional statements?
2. What is the difference between `if` and `if...else`?
3. When should you use `else if`?
4. What is a nested `if` statement?
5. What is the purpose of a `switch` statement?
6. Why is `break` used in a switch statement?
7. What are loops?
8. What is the difference between `for` and `while`?
9. What is the difference between `while` and `do...while`?
10. What is an infinite loop?
11. What is the difference between `break` and `continue`?
12. What is the difference between `for...of` and `for...in`?
13. Can you use `for...of` directly with a plain object?
14. What is a nested loop?
15. When should you use `for...of`?

---

## 18. Coding Challenges

Try solving these questions without looking at the examples above.

### Challenge 1: Positive, Negative or Zero

Create a number variable and check whether it is positive, negative, or zero.

### Challenge 2: Largest of Three Numbers

Create three variables and find the largest number using conditional statements.

### Challenge 3: Grade Calculator

Create a marks variable and calculate the grade using `if...else if...else`.

Use these conditions:

- 90 and above: Grade A
- 75 to 89: Grade B
- 60 to 74: Grade C
- 40 to 59: Grade D
- Below 40: Fail

### Challenge 4: Print Numbers

Print numbers from 1 to 100 using a `for` loop.

### Challenge 5: Even Numbers

Print all even numbers between 1 and 50.

### Challenge 6: Sum of Numbers

Calculate the sum of numbers from 1 to 100.

### Challenge 7: Reverse Counting

Print numbers from 100 to 1.

### Challenge 8: Multiplication Table

Print the multiplication table of 7.

### Challenge 9: Find a Number

Given an array:

```javascript
const numbers = [10, 20, 30, 40, 50];
```

Search for the number `30` using a loop.

### Challenge 10: Count Array Elements

Given an array of numbers, count how many numbers are even and how many are odd.

### Challenge 11: Sum of Array Elements

Calculate the total of all values in an array.

### Challenge 12: Object Properties

Create a developer object containing your name, role, experience, and skills. Print all its keys and values using `for...in`.

---

## 19. Interview Questions

| Question | Short Answer |
|---|---|
| What is an if statement? | Executes code when a condition is true. |
| What is else if? | Checks another condition when previous conditions are false. |
| What is a nested if? | An if statement inside another if statement. |
| What is switch? | Selects a code block based on a matching case value. |
| What is a loop? | Repeats a block of code. |
| Difference between for and while? | `for` combines initialization, condition, and update; `while` uses a condition separately. |
| Difference between while and do...while? | `do...while` executes at least once. |
| What does break do? | Terminates the nearest enclosing loop or switch. |
| What does continue do? | Skips the current loop iteration. |
| What is for...of? | Iterates over iterable values. |
| What is for...in? | Iterates over enumerable object keys. |
| What is an infinite loop? | A loop that does not terminate naturally. |
| What is a nested loop? | A loop inside another loop. |

---

## 20. React Native Connection

Conditional statements and loops are used regularly in React Native applications.

### Example 1: Conditional Rendering

```javascript
const isLoggedIn = true;

if (isLoggedIn) {
    console.log("Show Home Screen");
} else {
    console.log("Show Login Screen");
}
```

### Example 2: API Loading State

```javascript
const isLoading = false;
const hasError = false;

if (isLoading) {
    console.log("Loading...");
} else if (hasError) {
    console.log("Something went wrong");
} else {
    console.log("Show Data");
}
```

### Example 3: Rendering a List with map()

In React Native, the `map()` method is commonly used to transform an array into UI elements.

```jsx
const skills = ["JavaScript", "React", "React Native"];

function SkillList() {
    return (
        <>
            {skills.map((skill, index) => (
                <Text key={index}>
                    {skill}
                </Text>
            ))}
        </>
    );
}
```

**Note:** This example assumes that `Text` has been imported from `react-native`.

### Example 4: Conditional UI

```jsx
{isLoggedIn ? (
    <Text>Welcome Kishan!</Text>
) : (
    <Text>Please Login</Text>
)}
```

### Example 5: Optional List Rendering

```jsx
{skills.length > 0 ? (
    skills.map((skill, index) => (
        <Text key={index}>{skill}</Text>
    ))
) : (
    <Text>No Skills Available</Text>
)}
```

### Where You Will Use These in React Native

- Showing loading indicators
- Displaying error messages
- Conditional rendering
- Rendering API data
- Form validation
- User authentication checks
- Permission handling
- Filtering application data

---

## 21. Learning Checklist

- [ ] Understand the `if` statement.
- [ ] Practice `if...else`.
- [ ] Understand `else if`.
- [ ] Practice nested conditions.
- [ ] Understand the `switch` statement.
- [ ] Understand `break` in switch.
- [ ] Learn the `for` loop.
- [ ] Learn the `while` loop.
- [ ] Learn the `do...while` loop.
- [ ] Understand `break` and `continue`.
- [ ] Learn the `for...of` loop.
- [ ] Learn the `for...in` loop.
- [ ] Understand nested loops.
- [ ] Complete all coding challenges.
- [ ] Revise interview questions.
- [ ] Practice conditional rendering in React Native.

---

**Author:** Kishan Bairisal  
**Repository:** Developer Notes  
**Course:** JavaScript from Basics to Advanced
