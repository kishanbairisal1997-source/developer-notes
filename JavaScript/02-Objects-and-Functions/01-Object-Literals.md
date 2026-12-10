# **Part 01: Object-Oriented JavaScript – Object Literals**

## **1. What is Object-Oriented JavaScript?**

Object-Oriented Programming (OOP) is a programming approach where we organize data and related functions into objects.

An object can contain:

- **Properties:** Store data.
- **Methods:** Perform actions.

**Example:** A student object can store name, age, and a method to display details.

## **2. What is an Object Literal?**

An object literal is a simple way to create an object using curly brackets `{}` with key-value pairs.

**Example:**

```
const student = {
  name: "Kishan",
  age: 29,
  course: "JavaScript"
};

console.log(student);
```

**Output:**

```
{
  name: "Kishan",
  age: 29,
  course: "JavaScript"
}
```

## **3. Object Properties**

Properties store information inside an object.

```
const kishan = {
  name: "Kishan",
  age: 29,
  profession: "React Native Developer"
};

console.log(kishan.name);
console.log(kishan.age);
```

**Output:**

```
Kishan
29
```

We can access properties using two methods:

```
// Dot notation
console.log(kishan.name);

// Bracket notation
console.log(kishan["profession"]);
```

## **4. Object Methods**

A function stored inside an object is called a method.

**Example:**

```
const kishan = {
  name: "Kishan",
  age: 29,

  getData: function() {
    console.log("My name is Kishan");
  }
};

kishan.getData();
```

**Output:**

```
My name is Kishan
```

## **5. ES6 Method Shorthand**

In modern JavaScript, we can write methods without using the `function` keyword.

```
const kishan = {
  name: "Kishan",
  age: 29,

  getData() {
    console.log(`My name is ${this.name}`);
  }
};

kishan.getData();
```

**Output:**

```
My name is Kishan
```

## **6. Nested Objects**

An object can contain another object as its property value.

**Example:**

```
const kishan = {
  name: {
    firstName: "Kishan",
    lastName: "Bairisal"
  },

  age: 29
};

console.log(kishan.name.firstName);
console.log(kishan.name.lastName);
```

**Output:**

```
Kishan
Bairisal
```

## **7. What is the&#x20;**`this`**&#x20;Keyword?**

The `this` keyword refers to the current execution context.

When used inside an object method, `this` usually refers to the object that calls the method.

**Example:**

```
const kishan = {
  name: "Kishan",
  age: 29,

  getData() {
    console.log(this.name);
    console.log(this.age);
  }
};

kishan.getData();
```

**Output:**

```
Kishan
29
```

Here, `this` refers to the `kishan` object.

## **8. Using&#x20;**`this`**&#x20;with Nested Objects**

```
const kishan = {
  name: {
    realName: "Kishan Bairisal",
    profession: "React Native Developer"
  },

  age: 29,

  getData() {
    console.log(
      `My name is ${this.name.realName} and I am ${this.age} years old.`
    );
  }
};

kishan.getData();
```

**Output:**

```
My name is Kishan Bairisal and I am 29 years old.
```

## **9. Important:&#x20;**`this`**&#x20;with Arrow Functions**

Arrow functions do not have their own `this`. They use `this` from the surrounding lexical scope.

Avoid using an arrow function as an object method when you need `this` to refer to that object.

**Example:**

```
const kishan = {
  name: "Kishan",

  getData: () => {
    console.log(this.name);
  }
};

kishan.getData();
```

This does not refer to `kishan.name`. The value depends on the surrounding scope.

**Correct approach:**

```
const kishan = {
  name: "Kishan",

  getData() {
    console.log(this.name);
  }
};

kishan.getData();
```

## **10. Practice Challenges**

1. Create an object named `kishan` with name, age, and profession.
2. Create a method that prints Kishan's details.
3. Create a nested object for address with city and country.
4. Access nested object properties.
5. Use `this` inside an object method to access its properties.

## **11. Interview Questions**

1. What is an object in JavaScript?
2. What is an object literal?
3. What are properties and methods?
4. How can we access object properties?
5. What is a nested object?
6. What is the `this` keyword?
7. What does `this` refer to inside an object method?
8. What is the difference between a regular function and an arrow function regarding `this`?
9. How do you create a method inside an object?
10. What is ES6 method shorthand?

## **12. Quick Revision**

- An object stores data in key-value pairs.
- Properties store values.
- Methods are functions inside objects.
- Object literals use `{}`.
- Nested objects contain other objects.
- `this` refers to the current execution context.
- Arrow functions do not have their own `this`.

## **13. Cheat Sheet**

| Concept                | Example             |
| ---------------------- | ------------------- |
| Object                 | `const user = {}`   |
| Property               | `name: "Kishan"`    |
| Access property        | `user.name`         |
| Bracket notation       | `user["name"]`      |
| Method                 | `getData() {}`      |
| Call method            | `user.getData()`    |
| Nested object          | `user.address.city` |
| Current object context | `this.name`         |

**Remember:**

```
const kishan = {
  name: "Kishan",
  age: 29,

  address: {
    city: "Bengaluru",
    country: "India"
  },

  getData() {
    console.log(
      `${this.name} lives in ${this.address.city}`
    );
  }
};

kishan.getData();
```
