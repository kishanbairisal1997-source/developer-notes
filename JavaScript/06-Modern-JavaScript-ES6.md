# 05. Modern JavaScript (ES6+)

## 1. Introduction to ES6

ES6 stands for **ECMAScript 2015**. It is a major update to JavaScript that introduced modern features to make code cleaner, shorter, reusable, and easier to maintain.

ES6 introduced several important features that are widely used in modern JavaScript development, especially in React and React Native.

### Why ES6?

- Cleaner and shorter code.
- Better code readability.
- Easier object and array manipulation.
- Improved function handling.
- Better support for asynchronous programming.
- Helps developers write modern React Native applications.

---

## 2. let and const

ES6 introduced `let` and `const` as improved ways to declare variables.

### let

- Used when the variable value needs to change.
- Block-scoped.
- Cannot be redeclared in the same scope.

```javascript
let myName = "Kishan";

myName = "Kishan Bairisal";

console.log(myName);
```

Output:

```text
Kishan Bairisal
```

### const

- Used when the variable should not be reassigned.
- Block-scoped.
- Must be initialized during declaration.
- Cannot be reassigned.

```javascript
const myAge = 29;

console.log(myAge);
```

Output:

```text
29
```

### Difference Between var, let, and const

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclaration | Yes | No | No |
| Reassignment | Yes | Yes | No |
| Hoisting | Yes | Yes | Yes |
| Initialization required | No | No | Yes |

**Important:** `let` and `const` are hoisted but remain in the Temporal Dead Zone until their declaration is evaluated.

---

## 3. Arrow Functions

Arrow functions provide a shorter syntax for writing functions.

### Traditional Function

```javascript
function greet() {
    return "Hello Kishan";
}

console.log(greet());
```

### Arrow Function

```javascript
const greet = () => {
    return "Hello Kishan";
};

console.log(greet());
```

### Short Arrow Function

When the function contains only one return expression, you can remove the curly braces and `return`.

```javascript
const greet = () => "Hello Kishan";

console.log(greet());
```

### Arrow Function with Parameters

```javascript
const addNumbers = (a, b) => a + b;

console.log(addNumbers(10, 20));
```

Output:

```text
30
```

### Important Points

- Arrow functions provide shorter syntax.
- They do not have their own `this`.
- They cannot be used as constructors with `new`.
- Commonly used in React and React Native.

---

## 4. Template Literals

Template literals allow us to insert variables and expressions directly inside strings.

They use backticks (`` ` ``) instead of single or double quotes.

### Traditional Method

```javascript
const myName = "Kishan";
const myAge = 29;

console.log("My name is " + myName + " and my age is " + myAge);
```

### ES6 Template Literal

```javascript
const myName = "Kishan";
const myAge = 29;

console.log(`My name is ${myName} and my age is ${myAge}`);
```

Output:

```text
My name is Kishan and my age is 29
```

### Expression Inside Template Literals

```javascript
const num1 = 10;
const num2 = 20;

console.log(`Total: ${num1 + num2}`);
```

Output:

```text
Total: 30
```

### Multiline Strings

```javascript
const myDetails = `
Name: Kishan Bairisal
Age: 29
Profession: React Native Developer
Experience: 4.5+ Years
`;

console.log(myDetails);
```

---

## 5. Destructuring

Destructuring allows us to extract values from arrays and objects and store them in separate variables.

### A. Array Destructuring

Traditional Method:

```javascript
const mySkills = ["JavaScript", "React", "React Native"];

const skill1 = mySkills[0];
const skill2 = mySkills[1];
const skill3 = mySkills[2];

console.log(skill1);
console.log(skill2);
console.log(skill3);
```

ES6 Method:

```javascript
const mySkills = ["JavaScript", "React", "React Native"];

const [skill1, skill2, skill3] = mySkills;

console.log(skill1);
console.log(skill2);
console.log(skill3);
```

Output:

```text
JavaScript
React
React Native
```

### Skipping Array Elements

```javascript
const numbers = [10, 20, 30, 40];

const [first, , third] = numbers;

console.log(first);
console.log(third);
```

Output:

```text
10
30
```

### B. Object Destructuring

Traditional Method:

```javascript
const developer = {
    name: "Kishan",
    age: 29,
    profession: "React Native Developer"
};

const myName = developer.name;
const myAge = developer.age;

console.log(myName);
console.log(myAge);
```

ES6 Method:

```javascript
const developer = {
    name: "Kishan",
    age: 29,
    profession: "React Native Developer"
};

const { name, age, profession } = developer;

console.log(name);
console.log(age);
console.log(profession);
```

### Renaming Variables

```javascript
const developer = {
    name: "Kishan",
    experience: "4.5+ Years"
};

const { name: myName, experience: myExperience } = developer;

console.log(myName);
console.log(myExperience);
```

### Default Values

```javascript
const developer = {
    name: "Kishan"
};

const { name, city = "Bangalore" } = developer;

console.log(name);
console.log(city);
```

---

## 6. Spread Operator (...)

The spread operator expands elements of an array or properties of an object.

### A. Spread with Arrays

```javascript
const frontendSkills = ["HTML", "CSS", "JavaScript"];

const mobileSkills = ["React", "React Native"];

const allSkills = [...frontendSkills, ...mobileSkills];

console.log(allSkills);
```

Output:

```text
["HTML", "CSS", "JavaScript", "React", "React Native"]
```

### Copying an Array

```javascript
const mySkills = ["JavaScript", "React Native"];

const copiedSkills = [...mySkills];

console.log(copiedSkills);
```

### B. Spread with Objects

```javascript
const developer = {
    name: "Kishan",
    experience: "4.5+ Years"
};

const updatedDeveloper = {
    ...developer,
    profession: "React Native Developer"
};

console.log(updatedDeveloper);
```

### Updating Object Properties

```javascript
const developer = {
    name: "Kishan",
    age: 29
};

const updatedDeveloper = {
    ...developer,
    age: 30
};

console.log(updatedDeveloper);
```

**Important:** Spread creates a shallow copy, not a deep copy.

---

## 7. Rest Operator (...)

The rest operator collects multiple values into a single array or object.

### Rest with Functions

```javascript
const calculateTotal = (...numbers) => {
    return numbers.reduce((total, num) => total + num, 0);
};

console.log(calculateTotal(10, 20, 30, 40));
```

Output:

```text
100
```

### Rest with Array Destructuring

```javascript
const mySkills = [
    "JavaScript",
    "React",
    "React Native",
    "TypeScript"
];

const [firstSkill, ...remainingSkills] = mySkills;

console.log(firstSkill);
console.log(remainingSkills);
```

### Spread vs Rest

| Spread Operator | Rest Operator |
|---|---|
| Expands values | Collects values |
| Used to copy arrays | Used to collect function arguments |
| Used to merge objects | Used in destructuring |
| Expands an iterable | Groups remaining values |

---

## 8. Default Parameters

Default parameters allow us to assign default values to function parameters.

```javascript
const greet = (name = "Kishan") => {
    return `Hello ${name}`;
};

console.log(greet());
console.log(greet("Rahul"));
```

Output:

```text
Hello Kishan
Hello Rahul
```

### Multiple Default Parameters

```javascript
const developerDetails = (
    name = "Kishan",
    profession = "React Native Developer"
) => {
    return `${name} is a ${profession}`;
};

console.log(developerDetails());
```

---

## 9. Enhanced Object Literals

ES6 allows us to write object properties and methods more efficiently.

### Traditional Method

```javascript
const name = "Kishan";
const age = 29;

const developer = {
    name: name,
    age: age
};
```

### ES6 Method

```javascript
const name = "Kishan";
const age = 29;

const developer = {
    name,
    age
};

console.log(developer);
```

### Shorthand Method Definition

```javascript
const developer = {
    name: "Kishan",

    introduce() {
        return `My name is ${this.name}`;
    }
};

console.log(developer.introduce());
```

---

## 10. Optional Chaining (?.)

Optional chaining allows us to safely access nested object properties without causing an error when an intermediate value is `null` or `undefined`.

### Traditional Method

```javascript
const developer = {
    name: "Kishan",
    address: {
        city: "Bangalore"
    }
};

const city = developer &&
    developer.address &&
    developer.address.city;

console.log(city);
```

### ES6 Method

```javascript
const developer = {
    name: "Kishan",
    address: {
        city: "Bangalore"
    }
};

console.log(developer.address?.city);
console.log(developer.address?.country);
```

Output:

```text
Bangalore
undefined
```

### Optional Chaining with Arrays

```javascript
const developers = [
    {
        name: "Kishan"
    }
];

console.log(developers[0]?.name);
console.log(developers[1]?.name);
```

### Optional Chaining with Functions

```javascript
const developer = {
    name: "Kishan"
};

developer.greet?.();
```

This safely skips the function call when `greet` does not exist.

---

## 11. Nullish Coalescing Operator (??)

The nullish coalescing operator provides a default value only when the left-hand value is `null` or `undefined`.

```javascript
const developerName = null;

const name = developerName ?? "Kishan";

console.log(name);
```

Output:

```text
Kishan
```

### Difference Between || and ??

```javascript
const age = 0;

console.log(age || 29);
console.log(age ?? 29);
```

Output:

```text
29
0
```

| Operator | Uses Default Value When |
|---|---|
| `||` | Value is falsy |
| `??` | Value is null or undefined |

**Important:** Values such as `0`, `false`, and `""` are preserved by `??`.

---

## 12. Array Methods: includes() and find()

### includes()

Checks whether an array contains a particular value.

```javascript
const mySkills = [
    "JavaScript",
    "React",
    "React Native"
];

console.log(mySkills.includes("React Native"));
console.log(mySkills.includes("Java"));
```

Output:

```text
true
false
```

### find()

Returns the first element that satisfies a condition.

```javascript
const developers = [
    { id: 1, name: "Rahul", experience: 2 },
    { id: 2, name: "Kishan", experience: 4.5 },
    { id: 3, name: "Amit", experience: 3 }
];

const developer = developers.find(
    item => item.name === "Kishan"
);

console.log(developer);
```

Output:

```text
{ id: 2, name: "Kishan", experience: 4.5 }
```

---

## 13. Real-World Use Cases in React Native

### A. Destructuring Props

```javascript
const DeveloperProfile = ({ name, experience }) => {
    return null;
};
```

### B. Spread Operator for State Updates

```javascript
const developer = {
    name: "Kishan",
    age: 29,
    profession: "React Native Developer"
};

const updatedDeveloper = {
    ...developer,
    age: 30
};
```

In React Native, the same pattern is useful when updating object state without directly mutating the existing object.

### C. Optional Chaining for API Responses

```javascript
const response = {
    data: {
        user: {
            name: "Kishan"
        }
    }
};

const userName = response.data?.user?.name;

console.log(userName);
```

### D. Nullish Coalescing for API Data

```javascript
const user = {
    name: null
};

const displayName = user.name ?? "Guest User";

console.log(displayName);
```

### E. Arrow Functions in React Native

```javascript
const handleLogin = () => {
    console.log("Login button clicked");
};
```

---

## 14. Important JavaScript Interview Questions

**Q1. What is ES6?**

ES6 stands for ECMAScript 2015. It introduced modern JavaScript features such as let, const, arrow functions, destructuring, spread, rest, and template literals.

**Q2. What is the difference between let and const?**

`let` allows reassignment, whereas `const` does not allow reassignment.

**Q3. What is an arrow function?**

An arrow function is a shorter way of writing functions using the `=>` syntax.

**Q4. What is destructuring?**

Destructuring extracts values from arrays or properties from objects into variables.

**Q5. What is the spread operator?**

The spread operator expands elements of an iterable or properties of an object.

**Q6. What is the rest operator?**

The rest operator collects multiple values into an array or object.

**Q7. What is optional chaining?**

Optional chaining safely accesses nested properties without throwing an error when an intermediate value is null or undefined.

**Q8. What is nullish coalescing?**

The `??` operator provides a fallback value only when the original value is null or undefined.

**Q9. What is the difference between spread and rest?**

Spread expands values, while rest collects values.

**Q10. Does spread create a deep copy?**

No. Spread creates a shallow copy.

---

## 15. Practice Questions

Try solving these questions without looking at the examples.

1. Create a variable using `const` to store your name.
2. Create an arrow function to calculate two numbers.
3. Use template literals to print your name and experience.
4. Extract values from an array using destructuring.
5. Extract properties from an object using destructuring.
6. Merge two arrays using the spread operator.
7. Copy an object using the spread operator.
8. Create a function using the rest operator to calculate the total of multiple numbers.
9. Use default parameters to create a greeting function.
10. Use optional chaining to access a nested object property.
11. Explain the difference between `||` and `??`.
12. Use `find()` to find a developer by name.
13. Use `includes()` to check whether React Native exists in your skills array.

---

## 16. Key Takeaways

After completing this chapter, you should understand:

- `let` and `const`
- Arrow functions
- Template literals
- Array destructuring
- Object destructuring
- Spread operator
- Rest operator
- Default parameters
- Enhanced object literals
- Optional chaining
- Nullish coalescing
- Array methods: includes() and find()
- Practical ES6 usage in React Native

**Learning Goal:** Become comfortable reading and writing modern JavaScript code because ES6+ features are used extensively in React and React Native development.

---
