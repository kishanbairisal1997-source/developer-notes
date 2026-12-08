# **Part 08: Strings in JavaScript**

## **1. What is a String?**

A string is a sequence of characters used to store and work with text.

Strings can be written using single quotes, double quotes, or backticks.

```
const firstName = "Kishan";
const lastName = 'Bairisal';
const message = `Hello, Kishan`;

console.log(firstName);
console.log(lastName);
console.log(message);
```

## **2. Find String Length**

The `length` property returns the number of characters in a string.

```
const name = "Kishan";

console.log(name.length);
// 6
```

**Remember:** Spaces are also counted as characters.

## **3. Escape Characters**

Escape characters allow us to use special characters inside strings.

```
const sentence = "We are the so-called \"Vikings\".";

console.log(sentence);
```

Common escape characters:

| Character | Meaning      |
| --------- | ------------ |
| `\'`      | Single quote |
| `\"`      | Double quote |
| `\\`      | Backslash    |
| `\n`      | New line     |
| `\t`      | Tab          |

You can also use different quote types to avoid escaping:

```
const sentence = "We are the 'Vikings'.";
```

## **4. Find a String Inside Another String**

### `indexOf()`

Returns the index of the first occurrence of a specified value. Returns `-1` if not found.

```
const message = "I am learning JavaScript";

console.log(message.indexOf("JavaScript"));
// 13
```

You can provide a starting position:

```
console.log(message.indexOf("a", 5));
```

### `lastIndexOf()`

Returns the index of the last occurrence.

```
const message = "JavaScript is awesome";

console.log(message.lastIndexOf("a"));
```

### `search()`

Searches for a specified value or regular expression and returns its position.

```
const message = "I am learning JavaScript";

console.log(message.search("JavaScript"));
// 13
```

**Difference:** `search()` does not accept a starting-position argument like `indexOf()`.

## **5. Extract String Parts**

JavaScript provides three methods for extracting parts of a string:

- `slice(start, end)`
- `substring(start, end)`
- `substr(start, length)`

### `slice()`

Extracts a part of a string and returns a new string.

The ending index is not included.

```
const fruit = "Apple, Banana, Kiwi";

console.log(fruit.slice(7, 13));
// Banana
```

You can also use negative indexes:

```
console.log(fruit.slice(-4));
// Kiwi
```

**Example: Display only 280 characters**

```
const message = "JavaScript is a programming language...";

const result = message.slice(0, 280);

console.log(result);
console.log(result.length);
```

### `substring()`

Works similarly to `slice()`, but does not support negative indexes. Negative values are treated as `0`.

```
const fruit = "Apple, Banana, Kiwi";

console.log(fruit.substring(7, 13));
// Banana
```

### `substr()`

The second argument represents the number of characters to extract, not the ending index.

```
const fruit = "Apple, Banana, Kiwi";

console.log(fruit.substr(7, 6));
// Banana
```

Note: substr() is deprecated in modern JavaScript. Prefer slice() or substring().

## **6. Replace String Content**

The `replace()` method replaces a matching value with another value.

```
const message = "I am Kishan. I am learning JavaScript.";

const result = message.replace("Kishan", "Kishan Bairisal");

console.log(result);
```

**Important points:**

- It returns a new string.
- It does not modify the original string.
- By default, it replaces only the first matching occurrence.
- It is case-sensitive.

To replace all matching occurrences:

```
const message = "JavaScript is great. JavaScript is useful.";

const result = message.replaceAll("JavaScript", "JS");

console.log(result);
```

## **7. Extract String Characters**

### `charAt()`

Returns the character at a specified index.

```
const name = "KISHAN";

console.log(name.charAt(2));
// S
```

### `charCodeAt()`

Returns the UTF-16 code unit at a specified index.

```
const name = "KISHAN";

console.log(name.charCodeAt(0));
// 75
```

**Challenge: Get the code unit of the last character.**

```
const name = "KISHAN";

const lastIndex = name.length - 1;

console.log(name.charCodeAt(lastIndex));
```

### **Property Access&#x20;**`[ ]`

You can access characters directly using their index.

```
const name = "KISHAN";

console.log(name[1]);
// I
```

## **8. Other Useful String Methods**

### `toUpperCase()`

Converts a string to uppercase.

```
const name = "Kishan";

console.log(name.toUpperCase());
// KISHAN
```

### `toLowerCase()`

Converts a string to lowercase.

```
const name = "KISHAN";

console.log(name.toLowerCase());
// kishan
```

### `concat()`

Joins two or more strings.

```
const firstName = "Kishan";
const lastName = "Bairisal";

console.log(firstName.concat(" ", lastName));
// Kishan Bairisal
```

You can also use template literals:

```
console.log(`${firstName} ${lastName}`);
```

### `trim()`

Removes whitespace from the beginning and end of a string.

```
const message = "   Hello Kishan   ";

console.log(message.trim());
// "Hello Kishan"
```

### `split()`

Converts a string into an array.

```
const fruits = "Apple, Banana, Mango";

console.log(fruits.split(", "));
// ["Apple", "Banana", "Mango"]
```

Other examples:

```
const text = "Hello World";

console.log(text.split(" "));
// ["Hello", "World"]

console.log(text.split(""));
// ["H", "e", "l", "l", "o", " ", "W", "o", "r", "l", "d"]
```

## **9. Important String Methods — Quick Table**

| Method / Property | Purpose                                      |
| ----------------- | -------------------------------------------- |
| `length`          | Returns string length                        |
| `indexOf()`       | Finds first occurrence                       |
| `lastIndexOf()`   | Finds last occurrence                        |
| `search()`        | Searches for a match                         |
| `slice()`         | Extracts part of a string                    |
| `substring()`     | Extracts part without negative indexes       |
| `substr()`        | Extracts using start and length (deprecated) |
| `replace()`       | Replaces first matching value                |
| `replaceAll()`    | Replaces all matching values                 |
| `charAt()`        | Returns character at an index                |
| `charCodeAt()`    | Returns UTF-16 code unit                     |
| `toUpperCase()`   | Converts to uppercase                        |
| `toLowerCase()`   | Converts to lowercase                        |
| `concat()`        | Joins strings                                |
| `trim()`          | Removes outer whitespace                     |
| `split()`         | Converts string into an array                |

## **10. Practice Challenges**

**Challenge 1:** Find the length of your full name.

```
const name = "Kishan Bairisal";
```

**Challenge 2:** Extract `JavaScript` from this string using `slice()`.

```
const message = "I am learning JavaScript";
```

**Challenge 3:** Convert a string to uppercase and lowercase.

**Challenge 4:** Remove extra spaces from both sides.

```
const message = "   Hello Kishan   ";
```

**Challenge 5:** Convert this string into an array.

```
const fruits = "Apple, Banana, Mango";
```

## **11. Interview Questions**

1. What is a string in JavaScript?
2. What is the difference between `slice()` and `substring()`?
3. What is the difference between `indexOf()` and `lastIndexOf()`?
4. Does `replace()` modify the original string?
5. What is the difference between `charAt()` and `charCodeAt()`?
6. What does `split()` return?
7. What is the purpose of `trim()`?
8. Are JavaScript strings mutable or immutable?

## **12. Quick Revision**

- Strings store text.
- String indexing starts from `0`.
- `length` returns the number of characters.
- `slice()` extracts a portion of a string.
- `replace()` replaces matching content.
- `split()` converts a string into an array.
- `trim()` removes whitespace from both ends.
- JavaScript strings are **immutable**: string methods return new strings rather than changing the original.
