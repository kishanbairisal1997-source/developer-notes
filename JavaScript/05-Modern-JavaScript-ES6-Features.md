# **Part 05: Modern JavaScript (ES6+)**

Modern JavaScript includes features that make code shorter, cleaner, and easier to maintain. ES6 (ECMAScript 2015) introduced many important features that developers use regularly.

## **1.&#x20;**`var`**&#x20;vs&#x20;**`let`**&#x20;vs&#x20;**`const`

JavaScript provides three keywords to declare variables.

| Feature                     | `var`           | `let`                           | `const`           |
| --------------------------- | --------------- | ------------------------------- | ----------------- |
| Scope                       | Function        | Block                           | Block             |
| Reassignment                | Yes             | Yes                             | No                |
| Redeclaration in same scope | Yes             | No                              | No                |
| Modern usage                | Avoid generally | Use when reassignment is needed | Prefer by default |

**Example:**

```
var name = "Kishan";
name = "Kishan Bairisal"; // Allowed

let age = 29;
age = 30; // Allowed

const country = "India";
// country = "USA"; // Error
```

**Block scope example:**

```
function showDetails() {
  if (true) {
    let firstName = "Kishan";
    const age = 29;
    var city = "Bengaluru";
  }

  // console.log(firstName); // Error
  // console.log(age);       // Error

  console.log(city); // Bengaluru
}

showDetails();
```

**Remember:**

- `var` is function-scoped.
- `let` and `const` are block-scoped.
- Prefer `const` unless you need to reassign a variable.

## **2. Template Literals**

Template literals make it easier to create strings using backticks (`` ` ``).

Use `${}` to insert variables or expressions inside a string.

**Old approach:**

```
let name = "Kishan";
let age = 29;

console.log("My name is " + name + " and my age is " + age);
```

**Modern approach:**

```
let name = "Kishan";
let age = 29;

console.log(`My name is ${name} and my age is ${age}`);
```

**Example: Multiplication table**

```
let tableOf = 12;

for (let num = 1; num <= 10; num++) {
  console.log(`${tableOf} * ${num} = ${tableOf * num}`);
}
```

**Benefits:**

- Cleaner string formatting.
- Easy variable interpolation.
- Supports multiline strings.

## **3. Default Parameters**

Default parameters provide a default value when an argument is missing or `undefined`.

```
function multiply(a, b = 5) {
  return a * b;
}

console.log(multiply(3));    // 15
console.log(multiply(3, 4)); // 12
```

Here, `b` gets the default value `5` when no second argument is provided.

**Important:** Passing `null` does not activate the default value.

```
console.log(multiply(3, null)); // 0
```

## **4. Destructuring**

Destructuring allows us to extract values from arrays and objects and store them in variables.

### **A. Array Destructuring**

**Without destructuring:**

```
const myBioData = ["Kishan", "Bairisal", 29];

const firstName = myBioData[0];
const lastName = myBioData[1];
const age = myBioData[2];
```

**With destructuring:**

```
const myBioData = ["Kishan", "Bairisal", 29];

const [firstName, lastName, age] = myBioData;

console.log(firstName); // Kishan
console.log(age);       // 29
```

You can also provide default values:

```
const myBioData = ["Kishan", "Bairisal", 29];

const [firstName, lastName, age, degree = "MCS"] = myBioData;

console.log(degree); // MCS
```

### **B. Object Destructuring**

Object destructuring extracts values using property names.

```
const myBioData = {
  firstName: "Kishan",
  lastName: "Bairisal",
  age: 29
};

const { firstName, lastName, age } = myBioData;

console.log(firstName); // Kishan
console.log(age);       // 29
```

**Using a different variable name:**

```
const { firstName: name } = myBioData;

console.log(name); // Kishan
```

**Default value:**

```
const { degree = "MCS" } = myBioData;

console.log(degree); // MCS
```

## **5. Object Properties**

ES6 introduced useful shorthand and dynamic property features.

### **A. Property Shorthand**

When the variable name and object property name are the same, you can write the property only once.

**Old approach:**

```
const myName = "Kishan";
const myAge = 29;

const myBio = {
  myName: myName,
  myAge: myAge
};
```

**Modern approach:**

```
const myName = "Kishan";
const myAge = 29;

const myBio = {
  myName,
  myAge
};

console.log(myBio);
```

### **B. Dynamic Property Names**

You can use expressions as object property names by wrapping them in square brackets.

```
const myName = "Kishan";

const myBio = {
  [myName]: "Hello, how are you?",
  [20 + 9]: "My age"
};

console.log(myBio);
```

Output:

```
{
  Kishan: "Hello, how are you?",
  29: "My age"
}
```

## **6. Arrow Functions**

Arrow functions provide a shorter way to write functions. They were introduced in ES6.

**Normal function:**

```
function sum(a, b) {
  return a + b;
}

console.log(sum(5, 10));
```

**Arrow function:**

```
const sum = (a, b) => {
  return a + b;
};

console.log(sum(5, 10));
```

**Implicit return:**

When the function contains only one expression, you can remove the curly braces and `return`.

```
const sum = (a, b) => a + b;

console.log(sum(5, 10)); // 15
```

**Single parameter:**

```
const square = num => num * num;

console.log(square(5)); // 25
```

**No parameters:**

```
const greet = () => "Hello Kishan";

console.log(greet());
```

**Important:** Arrow functions do not have their own `this`. They inherit `this` from their surrounding scope. This makes them behave differently from regular functions, especially in object methods and callbacks.

## **7. Spread Operator (**`...`**)**

The spread operator expands elements of an array or properties of an object.

### **A. Array Spread**

```
const colors = ["red", "green", "blue"];

const myColors = [...colors, "yellow", "black"];

console.log(myColors);
```

Output:

```
["red", "green", "blue", "yellow", "black"]
```

### **B. Copying an Array**

```
const originalColors = ["red", "green", "blue"];

const copiedColors = [...originalColors];

console.log(copiedColors);
```

### **C. Object Spread**

```
const person = {
  name: "Kishan",
  age: 29
};

const updatedPerson = {
  ...person,
  city: "Bengaluru"
};

console.log(updatedPerson);
```

**Important:** Spread creates a shallow copy. Nested objects and arrays are still shared references unless copied separately.

## **8. Other Modern JavaScript Features**

Modern JavaScript has introduced useful features across different ECMAScript versions.

### **A.&#x20;**`Array.includes()`**&#x20;— ES2016**

Checks whether an array contains a particular value.

```
const colors = ["red", "green", "blue"];

console.log(colors.includes("green")); // true
console.log(colors.includes("black")); // false
```

### **B. Exponentiation Operator (**`**`**) — ES2016**

Calculates the power of a number.

```
console.log(2 ** 3); // 8
console.log(5 ** 2); // 25
```

### **C. String Padding — ES2017**

`padStart()` and `padEnd()` add characters to a string until it reaches the specified length.

```
const number = "5";

console.log(number.padStart(3, "0")); // "005"
console.log(number.padEnd(3, "0"));   // "500"
```

### **D.&#x20;**`Object.values()`**&#x20;— ES2017**

Returns an array containing an object's values.

```
const person = {
  name: "Kishan",
  age: 29
};

console.log(Object.values(person));
// ["Kishan", 29]
```

### **E.&#x20;**`Object.entries()`**&#x20;— ES2017**

Returns an array of key-value pairs.

```
const person = {
  name: "Kishan",
  age: 29
};

console.log(Object.entries(person));
// [["name", "Kishan"], ["age", 29]]
```

### **F.&#x20;**`Object.fromEntries()`**&#x20;— ES2019**

Converts key-value pairs back into an object.

```
const entries = [
  ["name", "Kishan"],
  ["age", 29]
];

const person = Object.fromEntries(entries);

console.log(person);
```

### **G.&#x20;**`Array.flat()`**&#x20;and&#x20;**`Array.flatMap()`**&#x20;— ES2019**

`flat()` creates a new array by flattening nested arrays.

```
const numbers = [1, 2, [3, 4], [5, 6]];

console.log(numbers.flat());
// [1, 2, 3, 4, 5, 6]
```

`flatMap()` maps each element and flattens the result by one level.

```
const numbers = [1, 2, 3];

const result = numbers.flatMap(num => [num, num * 2]);

console.log(result);
// [1, 2, 2, 4, 3, 6]
```

### **H. BigInt — ES2020**

BigInt allows JavaScript to represent integers larger than the safe integer limit of the `Number` type.

```
const bigNumber = 9007199254740991n + 12n;

console.log(bigNumber);
console.log(typeof bigNumber); // bigint
```

**Important:** BigInt and Number cannot be directly mixed in arithmetic operations.

### **I. Nullish Coalescing (**`??`**) — ES2020**

Returns the right-hand value only when the left-hand value is `null` or `undefined`.

```
const username = null;

const result = username ?? "Guest";

console.log(result); // Guest
```

**Difference between&#x20;**`||`**&#x20;and&#x20;**`??`**:**

```
console.log(0 || 100);  // 100
console.log(0 ?? 100);  // 0
```

- `||` checks whether the value is falsy.
- `??` checks only for `null` or `undefined`.

### **J. Strict Mode**

Strict mode helps catch certain JavaScript mistakes and prevents some unsafe behaviours.

```
"use strict";

x = 10; // ReferenceError: x is not defined
```

Declare variables properly:

```
"use strict";

let x = 10;

console.log(x);
```

Strict mode is enabled with the `"use strict"` directive. It is not an ES2014 feature.

## **Quick Revision**

| Feature                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| `let`                  | Block-scoped variable that can be reassigned    |
| `const`                | Block-scoped variable that cannot be reassigned |
| Template literals      | Insert variables into strings                   |
| Default parameters     | Provide default argument values                 |
| Destructuring          | Extract array/object values                     |
| Property shorthand     | Shorter object syntax                           |
| Arrow functions        | Shorter function syntax                         |
| Spread operator        | Expand arrays and objects                       |
| `includes()`           | Check whether an array contains a value         |
| `**`                   | Calculate powers                                |
| `padStart()`           | Add characters at the beginning                 |
| `Object.values()`      | Get object values                               |
| `Object.entries()`     | Get object key-value pairs                      |
| `Object.fromEntries()` | Convert entries into an object                  |
| `flat()`               | Flatten nested arrays                           |
| `BigInt`               | Handle large integers                           |
| `??`                   | Provide a fallback for null/undefined           |

## **Practice Questions**

1. What is the difference between `var`, `let`, and `const`?
2. What are template literals?
3. What are default parameters?
4. What is array destructuring?
5. What is object destructuring?
6. What is the difference between normal and arrow functions?
7. What is the spread operator?
8. What is the difference between `||` and `??`?
9. What is the purpose of `Object.entries()`?
10. What is the difference between `flat()` and `flatMap()`?

## **Interview Points**

- ES6 is also known as ECMAScript 2015.
- `let` and `const` support block scope.
- Arrow functions do not have their own `this`.
- Destructuring extracts values from arrays and objects.
- Spread syntax expands iterable values or object properties.
- `BigInt` supports integers beyond the safe integer range of Number.
- Nullish coalescing checks only `null` and `undefined`.

