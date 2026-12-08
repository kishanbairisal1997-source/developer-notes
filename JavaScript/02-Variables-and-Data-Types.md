# JavaScript – Part 02: Operators

## Table of Contents

1. Introduction to Operators
2. Arithmetic Operators
3. Assignment Operators
4. Comparison Operators
5. Equality Operators
6. Logical Operators
7. Increment and Decrement Operators
8. String Operators
9. Ternary Operator
10. Nullish Coalescing Operator
11. Optional Chaining Operator
12. Type Operators
13. Operator Precedence
14. Practical Examples
15. Practice Questions
16. Coding Challenges
17. Interview Questions
18. React Native Connection
19. Learning Checklist

---

## 1. Introduction to Operators

### What are Operators?

Operators are special symbols or keywords used to perform operations on values and variables.

**Example:**

```javascript
let a = 10;
let b = 5;

let result = a + b;

console.log(result);
```

**Output:**

```text
15
```

Here:

- `a` and `b` are operands.
- `+` is the operator.
- `15` is the result.

### Types of JavaScript Operators

1. Arithmetic Operators
2. Assignment Operators
3. Comparison Operators
4. Equality Operators
5. Logical Operators
6. Increment and Decrement Operators
7. String Operators
8. Ternary Operator
9. Nullish Coalescing Operator
10. Optional Chaining Operator
11. Type Operators

---

## 2. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2` |
| `%` | Modulus | `10 % 3` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |

### Example

```javascript
let a = 20;
let b = 10;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
console.log(a ** 2);
```

**Output:**

```text
30
10
200
2
0
400
```

### Understanding Modulus (%)

The modulus operator returns the remainder after division.

```javascript
console.log(10 % 3);
console.log(15 % 4);
console.log(20 % 5);
```

**Output:**

```text
1
3
0
```

**Real-world example: Check Even or Odd**

```javascript
let number = 25;

console.log(number % 2 === 0);
```

**Output:**

```text
false
```

If the remainder after dividing by 2 is zero, the number is even. Otherwise, it is odd.

---

## 3. Assignment Operators

Assignment operators assign values to variables.

| Operator | Example | Equivalent To |
|---|---|---|
| `=` | `a = 10` | `a = 10` |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |
| `**=` | `a **= 2` | `a = a ** 2` |

### Example

```javascript
let experience = 4;

experience += 1;

console.log(experience);
```

**Output:**

```text
5
```

### More Examples

```javascript
let number = 20;

number -= 5;
console.log(number);

number *= 2;
console.log(number);

number /= 5;
console.log(number);
```

**Output:**

```text
15
30
6
```

---

## 4. Comparison Operators

Comparison operators compare two values and return a Boolean value (`true` or `false`).

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `>` | Greater than | `10 > 5` | `true` |
| `<` | Less than | `10 < 5` | `false` |
| `>=` | Greater than or equal | `10 >= 10` | `true` |
| `<=` | Less than or equal | `5 <= 10` | `true` |
| `==` | Loose equality | `10 == "10"` | `true` |
| `===` | Strict equality | `10 === "10"` | `false` |
| `!=` | Loose inequality | `10 != "5"` | `true` |
| `!==` | Strict inequality | `10 !== "10"` | `true` |

### Example

```javascript
let age = 29;

console.log(age > 18);
console.log(age < 18);
console.log(age >= 29);
console.log(age <= 25);
```

**Output:**

```text
true
false
true
false
```

---

## 5. Equality Operators

JavaScript provides two important equality operators.

### 5.1 Loose Equality (==)

The `==` operator compares values after performing type conversion when necessary.

```javascript
console.log(10 == "10");
console.log(1 == true);
console.log(null == undefined);
```

**Output:**

```text
true
true
true
```

### 5.2 Strict Equality (===)

The `===` operator compares both value and data type without performing type conversion.

```javascript
console.log(10 === "10");
console.log(1 === true);
console.log(10 === 10);
```

**Output:**

```text
false
false
true
```

### Difference Between == and ===

| `==` | `===` |
|---|---|
| Loose equality | Strict equality |
| Performs type conversion when necessary | Does not perform type conversion |
| Compares values after conversion | Compares value and type |
| Can produce unexpected results | More predictable |

**Best Practice:** Prefer `===` and `!==` in modern JavaScript unless loose equality is specifically required.

---

## 6. Logical Operators

Logical operators combine or reverse Boolean expressions.

| Operator | Name | Description |
|---|---|---|
| `&&` | AND | True when both operands are truthy |
| `||` | OR | True when at least one operand is truthy |
| `!` | NOT | Reverses truthiness |

### 6.1 Logical AND (&&)

Returns the first falsy operand, or the last operand if all operands are truthy.

```javascript
let age = 29;
let hasExperience = true;

console.log(age >= 18 && hasExperience);
```

**Output:**

```text
true
```

Both conditions must be truthy for the result to be truthy.

### 6.2 Logical OR (||)

Returns the first truthy operand, or the last operand if all operands are falsy.

```javascript
let userName = "";
let displayName = userName || "Kishan";

console.log(displayName);
```

**Output:**

```text
Kishan
```

### 6.3 Logical NOT (!)

Converts a value to its Boolean equivalent and reverses it.

```javascript
let isLoggedIn = false;

console.log(!isLoggedIn);
```

**Output:**

```text
true
```

### Truth Table

| A | B | A && B | A \|\| B |
|---|---|---|---|
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

---

## 7. Increment and Decrement Operators

These operators increase or decrease a numeric variable by one.

### Increment (++)

```javascript
let count = 5;

count++;

console.log(count);
```

**Output:**

```text
6
```

### Decrement (--)

```javascript
let count = 5;

count--;

console.log(count);
```

**Output:**

```text
4
```

### Pre-Increment (++variable)

The value is increased first, then returned.

```javascript
let a = 5;

console.log(++a);
console.log(a);
```

**Output:**

```text
6
6
```

### Post-Increment (variable++)

The current value is returned first, then increased.

```javascript
let a = 5;

console.log(a++);
console.log(a);
```

**Output:**

```text
5
6
```

### Pre-Decrement (--variable)

```javascript
let a = 5;

console.log(--a);
```

**Output:**

```text
4
```

### Post-Decrement (variable--)

```javascript
let a = 5;

console.log(a--);
console.log(a);
```

**Output:**

```text
5
4
```

### Difference Between Pre and Post

| Pre-Increment | Post-Increment |
|---|---|
| `++a` | `a++` |
| Increases first | Returns current value first |
| Then returns updated value | Then increases the variable |

---

## 8. String Operators

JavaScript uses the `+` operator to concatenate strings.

### String Concatenation

```javascript
let firstName = "Kishan";
let lastName = "Bairisal";

let fullName = firstName + " " + lastName;

console.log(fullName);
```

**Output:**

```text
Kishan Bairisal
```

### String Concatenation with Numbers

```javascript
let name = "Kishan";
let experience = 4.5;

console.log(name + " has " + experience + " years of experience.");
```

**Output:**

```text
Kishan has 4.5 years of experience.
```

**Important:** The `+` operator can perform addition or string concatenation depending on the operands.

```javascript
console.log(10 + 20);
console.log("10" + 20);
```

**Output:**

```text
30
1020
```

---

## 9. Ternary Operator

The ternary operator is a short alternative to a simple `if...else` statement.

### Syntax

```javascript
condition ? expressionIfTrue : expressionIfFalse;
```

### Example

```javascript
let age = 29;

let result = age >= 18 ? "Eligible" : "Not Eligible";

console.log(result);
```

**Output:**

```text
Eligible
```

### Traditional if...else

```javascript
let experience = 4.5;
let level;

if (experience >= 4) {
    level = "Experienced Developer";
} else {
    level = "Beginner";
}

console.log(level);
```

### Using Ternary Operator

```javascript
let experience = 4.5;

let level = experience >= 4
    ? "Experienced Developer"
    : "Beginner";

console.log(level);
```

**Output:**

```text
Experienced Developer
```

**Best Practice:** Use ternary operators for simple conditions. Use `if...else` when the logic becomes complex.

---

## 10. Nullish Coalescing Operator (??)

The nullish coalescing operator returns the right-hand value only when the left-hand value is `null` or `undefined`.

### Example

```javascript
let userName = null;

let displayName = userName ?? "Kishan";

console.log(displayName);
```

**Output:**

```text
Kishan
```

### Difference Between || and ??

The logical OR operator uses any falsy value as a reason to select the fallback.

The nullish coalescing operator only uses `null` or `undefined`.

```javascript
let userName = "";

console.log(userName || "Guest");
console.log(userName ?? "Guest");
```

**Output:**

```text
Guest

```

The second output is an empty string.

### More Examples

```javascript
console.log(0 || 100);
console.log(0 ?? 100);

console.log(false || true);
console.log(false ?? true);
```

**Output:**

```text
100
0
true
false
```

**When to use:**

Use `??` when `0`, `false`, or `""` are valid values and should not be replaced by a default.

---

## 11. Optional Chaining Operator (?.)

Optional chaining allows you to safely access nested object properties.

It prevents an error when an intermediate property is `null` or `undefined`.

### Without Optional Chaining

```javascript
const developer = {
    name: "Kishan",
    address: {
        city: "Bengaluru"
    }
};

console.log(developer.address.city);
```

### With Optional Chaining

```javascript
const developer = {
    name: "Kishan"
};

console.log(developer.address?.city);
```

**Output:**

```text
undefined
```

Without `?.`, accessing `developer.address.city` would throw an error because `address` is undefined.

### Optional Chaining with API Data

```javascript
const user = {
    profile: {
        name: "Kishan"
    }
};

console.log(user.profile?.name);
console.log(user.profile?.email);
console.log(user.account?.details?.id);
```

**Output:**

```text
Kishan
undefined
undefined
```

**Important:** Optional chaining prevents errors caused by accessing properties through `null` or `undefined`. It does not validate the data or guarantee that a property exists.

---

## 12. Type Operators

JavaScript provides operators to work with data types.

### 12.1 typeof

The `typeof` operator returns the type of a value.

```javascript
let name = "Kishan";
let age = 29;

console.log(typeof name);
console.log(typeof age);
```

**Output:**

```text
string
number
```

### 12.2 instanceof

The `instanceof` operator checks whether an object belongs to a particular constructor's prototype chain.

```javascript
let skills = ["JavaScript", "React Native"];

console.log(skills instanceof Array);
console.log(skills instanceof Object);
```

**Output:**

```text
true
true
```

---

## 13. Operator Precedence

Operator precedence determines the order in which operators are evaluated in an expression.

### Example

```javascript
let result = 10 + 5 * 2;

console.log(result);
```

**Output:**

```text
20
```

Multiplication is performed before addition.

### Using Parentheses

```javascript
let result = (10 + 5) * 2;

console.log(result);
```

**Output:**

```text
30
```

Parentheses can change the order of evaluation.

### Common Precedence Order

| Priority | Operators | Description |
|---|---|---|
| High | `()` | Grouping |
| High | `++`, `--`, `!`, `typeof` | Unary operators |
| High | `**` | Exponentiation |
| Medium | `*`, `/`, `%` | Multiplication and division |
| Medium | `+`, `-` | Addition and subtraction |
| Medium | `<`, `>`, `<=`, `>=` | Relational |
| Medium | `==`, `===`, `!=`, `!==` | Equality |
| Low | `&&` | Logical AND |
| Low | `||` | Logical OR |
| Low | `??` | Nullish coalescing |
| Low | `?:` | Ternary |
| Low | `=`, `+=`, `-=` | Assignment |

**Note:** This is a simplified reference, not the complete JavaScript precedence table. When expressions become complex, use parentheses to make the intended order clear.

---

## 14. Practical Examples

### Example 1: Calculate Developer Experience

```javascript
let joiningYear = 2022;
let currentYear = 2026;

let experience = currentYear - joiningYear;

console.log(`Experience: ${experience} years`);
```

**Output:**

```text
Experience: 4 years
```

### Example 2: Check Login Eligibility

```javascript
let isLoggedIn = true;
let hasAccount = true;

let canAccess = isLoggedIn && hasAccount;

console.log(canAccess);
```

**Output:**

```text
true
```

### Example 3: Calculate Product Discount

```javascript
let productPrice = 2000;
let discount = 10;

let discountAmount = productPrice * discount / 100;
let finalPrice = productPrice - discountAmount;

console.log("Discount:", discountAmount);
console.log("Final Price:", finalPrice);
```

**Output:**

```text
Discount: 200
Final Price: 1800
```

### Example 4: Default User Name

```javascript
let userName = undefined;

let displayName = userName ?? "Kishan Bairisal";

console.log(displayName);
```

**Output:**

```text
Kishan Bairisal
```

---

## 15. Practice Questions

1. What are operators in JavaScript?
2. What is the difference between `+` and `-`?
3. What does the modulus operator do?
4. What is the difference between `=` and `==`?
5. What is the difference between `==` and `===`?
6. What are logical operators?
7. What is the difference between `&&` and `||`?
8. What is the difference between pre-increment and post-increment?
9. What is a ternary operator?
10. What is the difference between `||` and `??`?
11. What is optional chaining?
12. What is operator precedence?
13. What does `instanceof` do?
14. What is the result of `10 + "20"`?
15. What is the result of `10 + 5 * 2`?

---

## 16. Coding Challenges

### Challenge 1: Even or Odd

Create a variable named `number` and check whether it is even or odd using the modulus operator.

### Challenge 2: Age Eligibility

Create an age variable and check whether the person is eligible to vote using the ternary operator.

### Challenge 3: Comparison

Compare two numbers and print whether the first number is greater than, less than, or equal to the second number.

### Challenge 4: Increment and Decrement

Create a variable with the value `10`. Perform pre-increment, post-increment, pre-decrement and post-decrement.

Predict the output before executing the code.

### Challenge 5: Discount Calculator

Create variables for product price and discount percentage. Calculate the discount amount and final price.

### Challenge 6: Default Values

Create a variable with `null`, `undefined`, `0`, `false`, and an empty string. Compare the results of `||` and `??`.

### Challenge 7: User Access

Create two Boolean variables:

- `isLoggedIn`
- `hasPermission`

Allow access only when both conditions are true.

---

## 17. Interview Questions

| Question | Short Answer |
|---|---|
| What are operators? | Symbols or keywords used to perform operations on values. |
| What is the modulus operator? | Returns the remainder after division. |
| Difference between `==` and `===`? | `==` allows type conversion; `===` checks value and type. |
| What is a logical AND operator? | Returns a truthy result only when both operands are truthy. |
| What is a logical OR operator? | Returns the first truthy operand or the last operand. |
| What is the ternary operator? | A short conditional expression. |
| What is `??`? | Returns a fallback when the left operand is null or undefined. |
| What is `?.`? | Safely accesses nested properties. |
| What is `instanceof`? | Checks an object's prototype chain against a constructor's prototype. |
| What is operator precedence? | Determines the order in which operators are evaluated. |

---

## 18. React Native Connection

Operators are used throughout React Native applications.

### Example 1: Conditional Rendering

```javascript
const isLoggedIn = true;

const message = isLoggedIn
    ? "Welcome Kishan!"
    : "Please Login";

console.log(message);
```

### Example 2: API Default Values

```javascript
const user = {
    name: "Kishan",
    email: null
};

const email = user.email ?? "Email not available";

console.log(email);
```

### Example 3: Safe API Data Access

```javascript
const response = {
    data: {
        user: {
            name: "Kishan Bairisal"
        }
    }
};

const userName = response.data?.user?.name;

console.log(userName);
```

### Example 4: Permission Check

```javascript
const isLoggedIn = true;
const hasPermission = false;

const canOpenScreen = isLoggedIn && hasPermission;

console.log(canOpenScreen);
```

### Where You Will Use These in React Native

- Conditional rendering
- API response handling
- Default values
- User authentication
- Permission checks
- Form validation
- Navigation conditions
- Application state management

---

## 19. Learning Checklist

- [ ] Understand arithmetic operators.
- [ ] Practice assignment operators.
- [ ] Understand comparison operators.
- [ ] Learn loose and strict equality.
- [ ] Understand logical operators.
- [ ] Practice increment and decrement.
- [ ] Understand string concatenation.
- [ ] Learn the ternary operator.
- [ ] Understand nullish coalescing (`??`).
- [ ] Learn optional chaining (`?.`).
- [ ] Understand `typeof` and `instanceof`.
- [ ] Practice operator precedence.
- [ ] Complete all coding challenges.
- [ ] Revise interview questions.

---


**Author:** Kishan Bairisal  
**Repository:** Developer Notes  
**Course:** JavaScript from Basics to Advanced
