**Filename:** `29-JavaScript-Modules.md`

## **1. What are JavaScript Modules?**

Modules allow us to split JavaScript code into separate files.

Each file can contain functions, variables, classes, or objects that can be shared with other files.

**Why use modules?**

- Keep code organized.
- Reuse code in multiple files.
- Make projects easier to maintain.
- Avoid putting all code in one file.

## **2. Types of Export**

JavaScript supports two main types of exports:

1. Named Export
2. Default Export

## **3. Named Export**

Named exports allow us to export multiple variables, functions, or classes from one file.

**Example:**

`math.js`

```
export const add = (a, b) => {
  return a + b;
};

export const subtract = (a, b) => {
  return a - b;
};
```

`app.js`

```
import { add, subtract } from "./math.js";

console.log(add(10, 5));      // 15
console.log(subtract(10, 5)); // 5
```

**Important:** Named imports must use the same exported names, unless we rename them.

## **4. Default Export**

A default export allows us to export one main value from a file.

`user.js`

```
const user = {
  name: "Kishan",
  age: 29
};

export default user;
```

`app.js`

```
import user from "./user.js";

console.log(user.name); // Kishan
console.log(user.age);  // 29
```

**Important:** We can choose any name when importing a default export.

## **5. Named Export vs Default Export**

| Named Export                            | Default Export                |
| --------------------------------------- | ----------------------------- |
| Multiple exports allowed                | One default export per module |
| Uses `{}` when importing                | No `{}` required              |
| Import name must match (unless aliased) | Import name can be changed    |
| `export const add = ...`                | `export default user`         |

## **6. Renaming Imports**

We can rename named exports using the `as` keyword.

`math.js`

```
export const add = (a, b) => a + b;
```

`app.js`

```
import { add as sum } from "./math.js";

console.log(sum(5, 3)); // 8
```

## **7. Exporting at the End**

We can also declare variables and functions first, then export them.

`math.js`

```
const add = (a, b) => a + b;

const multiply = (a, b) => a * b;

export { add, multiply };
```

Import them:

```
import { add, multiply } from "./math.js";

console.log(add(5, 3));      // 8
console.log(multiply(5, 3)); // 15
```

## **8. Importing Everything**

We can import all named exports using `* as`.

`math.js`

```
export const add = (a, b) => a + b;

export const subtract = (a, b) => a - b;
```

`app.js`

```
import * as math from "./math.js";

console.log(math.add(10, 5));      // 15
console.log(math.subtract(10, 5)); // 5
```

## **9. Modules in React Native**

React Native projects use JavaScript modules to organize components, functions, and services.

Example folder structure:

```
src/
 ├── components/
 │    └── Button.js
 │
 ├── services/
 │    └── api.js
 │
 └── screens/
      └── HomeScreen.js
```

`api.js`

```
export const getUsers = async () => {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
};
```

`HomeScreen.js`

```
import { getUsers } from "../services/api";

const loadUsers = async () => {
  try {
    const users = await getUsers();
    console.log(users);
  } catch (error) {
    console.log(error.message);
  }
};
```

This makes code reusable and easier to maintain.

## **10. Common Mistakes**

1. Forgetting `{}` when importing named exports.
2. Using the wrong export name.
3. Using more than one default export in a module.
4. Writing an incorrect file path.
5. Confusing default exports with named exports.
6. Forgetting to export a function before importing it.

## **11. Practice Questions**

1. What are JavaScript modules?
2. Why do we use modules?
3. What is a named export?
4. What is a default export?
5. What is the difference between named and default exports?
6. What does the `as` keyword do?
7. How can we import all named exports?
8. How do modules help in React Native projects?

## **12. Interview Questions**

**Q1. What are JavaScript modules?**

Modules allow us to split code into separate files and reuse it through import and export.

**Q2. What is the difference between named and default exports?**

- Named exports can export multiple values.
- Default export provides one default value per module.

**Q3. Can we have multiple named exports in one file?**

Yes, we can export multiple functions, variables, and classes.

**Q4. Can we have multiple default exports in one file?**

No, a module can have only one default export.

**Q5. Can we rename an imported function?**

Yes, we can use the `as` keyword with named imports.

## **13. Quick Revision**

- Modules organize JavaScript code into separate files.
- `export` shares code with other files.
- `import` uses exported code.
- Named exports use `{}`.
- Default imports do not use `{}`.
- `as` renames an import.
- `* as` imports all named exports as an object.
- React Native uses modules to organize components and services.

## **14. Cheat Sheet**

| Syntax                                   | Purpose                  |
| ---------------------------------------- | ------------------------ |
| `export const add = () => {}`            | Named export             |
| `export default user`                    | Default export           |
| `import { add } from "./math.js"`        | Named import             |
| `import user from "./user.js"`           | Default import           |
| `import { add as sum } from "./math.js"` | Rename import            |
| `import * as math from "./math.js"`      | Import all named exports |
| `export { add, subtract }`               | Export multiple values   |

**Remember:**

```
// Named Export
export const name = "Kishan";

// Named Import
import { name } from "./file.js";

// Default Export
export default name;

// Default Import
import myName from "./file.js";
```
