# JavaScript Operators and Expressions

## 1. What Are Operators?

Operators are special symbols used to perform operations on values and variables.

**Example:**

```javascript
let a = 10;
let b = 5;

console.log(a + b); // 15
```

Here, `+` is an operator.

## 2. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2` |
| `%` | Remainder | `10 % 3` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |

```javascript
let a = 10;
let b = 3;

console.log(a + b);  // 13
console.log(a - b);  // 7
console.log(a * b);  // 30
console.log(a / b);  // 3.333...
console.log(a % b);  // 1
console.log(a ** b); // 1000
```

**Important:** The remainder operator `%` returns the remainder after division.

## 3. Increment and Decrement Operators

These operators increase or decrease a variable's value by one.

| Operator | Meaning |
|---|---|
| `++` | Increment by 1 |
| `--` | Decrement by 1 |

### Postfix: `num++`

The current value is used first. Then the variable is updated.

```javascript
let num = 15;

let result = num++ + 5;

console.log(result); // 20
console.log(num);    // 16
```

### Prefix: `++num`

The variable is updated first. Then the new value is used.

```javascript
let num = 15;

let result = ++num + 5;

console.log(result); // 21
console.log(num);    // 16
```

**Remember:**
- `num++`: Use first, increment later.
- `++num`: Increment first, use later.

The same rule applies to `num--` and `--num`.

## 4. Assignment Operators

Assignment operators assign values to variables.

| Operator | Example | Equivalent |
|---|---|---|
| `=` | `a = 10` | Assign 10 |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 3` | `a = a % 3` |

```javascript
let num = 10;

num += 5;
console.log(num); // 15

num *= 2;
console.log(num); // 30
```

## 5. Comparison Operators

Comparison operators compare two values and return a Boolean result: `true` or `false`.

| Operator | Meaning |
|---|---|
| `==` | Equal value |
| `===` | Equal value and type |
| `!=` | Not equal value |
| `!==` | Not equal value or type |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```javascript
let a = 10;
let b = 20;

console.log(a > b);  // false
console.log(a < b);  // true
console.log(a == 10); // true
console.log(a === "10"); // false
```

### Difference Between `==` and `===`

`==` compares values after possible type conversion.

`===` compares both value and data type without type conversion.

```javascript
console.log(10 == "10");  // true
console.log(10 === "10"); // false
```

**Best Practice:** Prefer `===` and `!==` to avoid unexpected type conversions.

## 6. Logical Operators

Logical operators combine or reverse conditions.

| Operator | Name | Meaning |
|---|---|---|
| `&&` | AND | All conditions must be true |
| `||` | OR | At least one condition must be true |
| `!` | NOT | Reverses truthiness |

### Logical AND (`&&`)

Returns a truthy value only when all conditions are truthy.

```javascript
let age = 25;

console.log(age >= 18 && age <= 60); // true
```

### Logical OR (`||`)

Returns a truthy value when at least one condition is truthy.

```javascript
let age = 16;

console.log(age < 18 || age > 60); // true
```

### Logical NOT (`!`)

Reverses the truthiness of a value.

```javascript
let isLoggedIn = false;

console.log(!isLoggedIn); // true
```

**Important:** JavaScript's `&&` and `||` operators can return an operand's actual value, not necessarily `true` or `false`.

## 7. String Concatenation Using `+`

The `+` operator can join strings.

```javascript
let firstName = "Kishan";
let lastName = "Bairisal";

let fullName = firstName + " " + lastName;

console.log(fullName); // Kishan Bairisal
```

When a string is involved, `+` may perform string concatenation instead of numeric addition.

```javascript
console.log("10" + 5); // "105"
console.log(10 + 5);   // 15
```

## 8. Swapping Two Variables

Swapping means exchanging the values of two variables.

### Using a Temporary Variable

```javascript
let a = 10;
let b = 20;

let temp = a;

a = b;
b = temp;

console.log(a); // 20
console.log(b); // 10
```

### Using Array Destructuring

```javascript
let a = 10;
let b = 20;

[a, b] = [b, a];

console.log(a); // 20
console.log(b); // 10
```

## 9. Important Operator Concepts

- **Operand:** The value on which an operator performs an operation.
- **Expression:** A combination of values, variables, and operators that produces a value.
- **Type coercion:** Automatic conversion of a value from one data type to another.
- **Operator precedence:** Determines which operation is performed first.

Use parentheses when you want to make the order of operations clear.

```javascript
let result = (10 + 5) * 2;

console.log(result); // 30
```

## Quick Revision

| Concept | Remember |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**` |
| Increment | `++` increases by 1 |
| Decrement | `--` decreases by 1 |
| Assignment | `=`, `+=`, `-=`, `*=` |
| Comparison | Returns `true` or `false` |
| Strict equality | `===` checks value and type |
| Logical AND | `&&` |
| Logical OR | `||` |
| Logical NOT | `!` |
| Concatenation | Joins strings using `+` |

## Practice Questions

1. What is the difference between `==` and `===`?
2. What is the difference between `num++` and `++num`?
3. What is the output of `10 % 3`?
4. What is the difference between `&&` and `||`?
5. Write a program to swap two variables.
6. Write a program to calculate the area of a rectangle using arithmetic operators.
7. Predict the output:

```javascript
let a = 5;
let result = a++ + ++a;

console.log(result);
console.log(a);
```
