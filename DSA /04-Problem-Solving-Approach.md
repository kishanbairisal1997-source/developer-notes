# Chapter 04: Problem Solving Approach

## 1. Introduction to Problem Solving

Problem-solving is one of the most important skills for a software developer.

Learning JavaScript syntax and writing code are important, but solving unfamiliar problems requires a different skill: understanding the problem and developing a logical approach.

In coding interviews, you may face problems that you have never solved before. Instead of immediately writing code, follow a structured approach to understand and solve them.

### Key Objectives

- Understand what an algorithm is.
- Learn how to plan a solution.
- Break complex problems into smaller steps.
- Explore examples and edge cases.
- Improve solutions through refactoring.
- Prepare for coding interviews.

---

## 2. What Is an Algorithm?

An algorithm is a step-by-step set of instructions designed to perform a specific task or solve a problem.

It is a logical sequence of operations that transforms input into the desired output.

### Example: Adding Two Numbers

**Problem:** Write a function that takes two numbers and returns their sum.

```javascript
function add(num1, num2) {
  return num1 + num2;
}

console.log(add(10, 20));

// Output: 30
```

### Understanding the Algorithm

1. Accept two numbers as input.
2. Add the two numbers.
3. Return the result.

**Input:** `10, 20`

**Output:** `30`

An algorithm does not have to be complicated. Even a simple calculation follows a sequence of logical steps.

### Why Are Algorithms Important?

Algorithms are involved in almost every area of programming.

Examples include:

- Searching for information.
- Sorting data.
- Finding duplicate values.
- Counting character occurrences.
- Filtering application data.
- Building recommendation systems.

Understanding algorithms helps developers write structured and efficient solutions.

---

## 3. How to Improve Problem-Solving Skills

Problem-solving is not an ability that only naturally talented developers have. It improves through regular practice and the use of effective strategies.

### Important Ways to Improve

**1. Devise a Plan**

Understand the problem and decide how you will approach it before writing code.

**2. Master Problem-Solving Patterns**

Many coding problems follow similar patterns. Recognizing these patterns helps you select an appropriate approach.

Examples:

- Frequency Counter
- Two Pointers
- Sliding Window
- Divide and Conquer

These patterns will be covered in the next chapter.

---

# Part 1: The Five-Step Problem-Solving Approach

## 4. Overview of the Five Steps

Use this structured approach when solving a coding problem.

| Step | Name | Purpose |
|---|---|---|
| 1 | Understand the Problem | Identify requirements, inputs, and outputs |
| 2 | Explore Concrete Examples | Test simple, complex, and edge cases |
| 3 | Break It Down | Write the solution steps before coding |
| 4 | Solve or Simplify | Implement the solution or start with a simpler version |
| 5 | Look Back and Refactor | Review and improve the solution |

Let's understand each step in detail.

---

## 5. Step 1: Understand the Problem

This is the first and one of the most important steps.

Before writing code, make sure you completely understand what the problem is asking.

Rushing into coding without understanding the requirements can lead to incorrect solutions and wasted time.

### Questions to Ask Yourself

**1. Can you restate the problem in your own words?**

Explain the problem in simple language instead of repeating the question.

**2. What are the inputs?**

Identify the information provided to the function.

Examples:

- Numbers
- Strings
- Arrays
- Objects

Also consider constraints such as missing values or very large inputs.

**3. What are the expected outputs?**

Understand what the function should return.

Examples:

- Number
- String
- Boolean
- Array
- Object

**4. Can the output be determined from the input?**

Check whether the provided information is sufficient to solve the problem.

**5. How should you label important pieces of data?**

Choose meaningful variable and function names.

### Example: Add Two Numbers

**Problem:** Write a function that takes two numbers and returns their sum.

Let's understand the problem using the five questions.

| Question | Answer |
|---|---|
| What does the problem ask? | Add two numbers |
| What are the inputs? | Two numbers |
| What is the output? | Sum of the numbers |
| Is the input sufficient? | Yes, when both numbers are provided |
| What names should we use? | `num1`, `num2`, `sum` |

### Additional Questions to Consider

- Are the inputs always integers?
- Can they be floating-point numbers?
- What happens if one number is missing?
- What happens if the numbers are extremely large?
- How should invalid inputs be handled?

### Example Implementation

```javascript
function add(num1, num2) {
  const sum = num1 + num2;
  return sum;
}

console.log(add(10, 20));

// Output: 30
```

**Key Takeaway:** Never start coding until you understand the problem, inputs, expected outputs, and possible constraints.

---

## 6. Step 2: Explore Concrete Examples

After understanding the problem, explore different examples.

Examples help you understand expected behavior, identify hidden requirements, and discover edge cases.

### Why Are Concrete Examples Important?

**1. Clarify the Problem**

Examples help identify requirements that may not be obvious in the original question.

**2. Provide Sanity Checks**

You can use examples to verify whether your solution produces the expected output.

**3. Improve Communication**

During interviews, explaining examples helps the interviewer understand your thought process.

### Three Types of Examples

1. Simple examples
2. More complex examples
3. Edge cases

### Example Problem: Character Count Function

**Problem:** Write a function that takes a string and returns an object containing the count of each character.

#### 6.1 Simple Examples

Start with basic inputs.

**Example 1**

```text
Input: "aaaa"

Output:
{
  a: 4
}
```

**Example 2**

```text
Input: "hello"

Output:
{
  h: 1,
  e: 1,
  l: 2,
  o: 1
}
```

Questions to consider:

- Should the output include only characters present in the input?
- Should characters with zero occurrences be included?
- Should the result be an object or an array?

#### 6.2 More Complex Examples

Now consider inputs with numbers, spaces, and special characters.

**Example 1**

```text
Input: "my phone number is 123!"
```

Questions:

- Should spaces be counted?
- Should special characters such as `!` be counted?
- Should numbers such as `1`, `2`, and `3` be included?

**Example 2**

```text
Input: "Hello Hi"
```

Should uppercase and lowercase characters be treated separately?

**Option 1: Case-sensitive**

```javascript
{
  H: 2,
  e: 1,
  l: 2,
  o: 1,
  h: 1,
  i: 1
}
```

**Option 2: Case-insensitive**

```javascript
{
  h: 2,
  e: 1,
  l: 2,
  o: 1,
  i: 1
}
```

Both behaviors are possible. The correct choice depends on the problem requirements.

#### 6.3 Edge Cases

Edge cases are unusual or boundary inputs that can affect the correctness of a solution.

For the character count problem, consider:

| Input | What to Consider |
|---|---|
| `""` | Empty string |
| `"a"` | Single character |
| `"aaaa"` | Repeated characters |
| `"Hello"` | Uppercase and lowercase |
| `"123!"` | Numbers and special characters |
| `"hello world"` | Spaces |

**Key Takeaway:** Do not test only the normal input. Explore different inputs before implementing your solution.

---

## 7. Step 3: Break It Down

Once you understand the problem and explore examples, break the solution into smaller steps.

Do not immediately jump into writing the complete code.

First, create a plan or write pseudocode.

### Why Is Breaking Down Important?

- Makes complex problems easier to understand.
- Helps avoid confusion while coding.
- Gives you a clear implementation plan.
- Helps explain your approach during interviews.
- Allows you to make progress even if you cannot solve the entire problem immediately.

### Example: Character Count Function

**Problem:** Write a function that counts the occurrences of each character in a string.

#### Step 1: Understand the Expected Output

Input:

```javascript
"hello"
```

Expected output:

```javascript
{
  h: 1,
  e: 1,
  l: 2,
  o: 1
}
```

#### Step 2: Write the Pseudocode

```text
1. Create an empty object.
2. Loop through every character in the string.
3. Check whether the character already exists in the object.
4. If it exists, increase its count by 1.
5. Otherwise, initialize its count to 1.
6. Return the object.
```

#### Step 3: Convert the Plan into Code

```javascript
function charCount(str) {
  const result = {};

  for (const char of str) {
    result[char] = (result[char] || 0) + 1;
  }

  return result;
}

console.log(charCount("hello"));
```

**Output:**

```javascript
{
  h: 1,
  e: 1,
  l: 2,
  o: 1
}
```

**Time Complexity:** O(n), where n is the length of the string, assuming average constant-time object property operations.

**Key Takeaway:** Writing pseudocode before implementation helps convert a large problem into smaller, manageable tasks.

---

## 8. Step 4: Solve or Simplify

After creating a plan, start implementing your solution.

Sometimes you may not know how to solve the entire problem immediately. In that situation, simplify the problem first.

### What Does Simplifying Mean?

Instead of trying to solve every requirement at once:

1. Identify the difficult part.
2. Temporarily remove or simplify that part.
3. Solve the simpler version.
4. Gradually add the remaining requirements.
5. Test the complete solution.

### Example: Character Count Function

Suppose the problem requires:

- Counting characters.
- Ignoring spaces.
- Ignoring special characters.
- Treating uppercase and lowercase characters equally.

If you are unsure how to handle special characters, start with a simpler version that counts every character.

#### Basic Solution

```javascript
function charCount(str) {
  const result = {};

  for (const char of str) {
    result[char] = (result[char] || 0) + 1;
  }

  return result;
}

console.log(charCount("hello"));
```

#### Gradually Improve the Solution

Once the basic solution works, add the additional requirements one at a time.

For example:

```javascript
function charCount(str) {
  const result = {};

  for (let char of str) {
    char = char.toLowerCase();

    result[char] = (result[char] || 0) + 1;
  }

  return result;
}

console.log(charCount("Hello"));
```

**Output:**

```javascript
{
  h: 1,
  e: 1,
  l: 2,
  o: 1
}
```

This version handles uppercase and lowercase characters as the same character. It does not yet remove spaces or special characters.

**Key Takeaway:** If you cannot solve the entire problem, solve a simpler version first and gradually add complexity.

---

## 9. Step 5: Look Back and Refactor

After solving the problem, review your code.

A solution that works is not necessarily the best possible solution.

Ask yourself:

- Can the code be cleaner?
- Can the time complexity be improved?
- Can the space complexity be reduced?
- Are there any edge cases that I missed?
- Are the variable and function names meaningful?
- Can repeated logic be moved into helper functions?

### What Is Refactoring?

Refactoring means improving the internal structure of existing code without changing its expected behavior.

### Example: Basic Character Count

```javascript
function charCount(str) {
  const result = {};

  for (let char of str) {
    char = char.toLowerCase();

    result[char] = (result[char] || 0) + 1;
  }

  return result;
}
```

We can improve readability by moving the character validation logic into a helper function.

### Refactored Solution

```javascript
function charCount(str) {
  const result = {};

  for (let char of str) {
    if (isAlphanumeric(char)) {
      char = char.toLowerCase();
      result[char] = (result[char] || 0) + 1;
    }
  }

  return result;
}

function isAlphanumeric(char) {
  const code = char.charCodeAt(0);

  return (
    (code >= 48 && code <= 57) ||  // Numbers: 0-9
    (code >= 65 && code <= 90) ||  // Uppercase: A-Z
    (code >= 97 && code <= 122)    // Lowercase: a-z
  );
}

console.log(charCount("Hello 123!"));
```

**Output:**

```javascript
{
  h: 1,
  e: 1,
  l: 2,
  o: 1,
  1: 1,
  2: 1,
  3: 1
}
```

### What Improved?

- Created a reusable helper function.
- Improved readability.
- Ignored spaces and special characters.
- Converted uppercase characters to lowercase.
- Kept the main function focused on counting.

### Important Lessons

**Performance Gains:** Consider whether a different approach can improve efficiency.

**Clean and Modular Code:** Helper functions make code easier to read and maintain.

**Refactor Gradually:** First make the solution work, then improve its structure and performance.

**Always Reflect:** Ask yourself whether the solution is correct, clean, and efficient.

---

# Part 2: Applying the Five-Step Protocol in Interviews

## 10. The Complete Five-Step Protocol

Use this checklist whenever you receive a coding question.

### Step 1: Understand the Problem

- Restate the problem in your own words.
- Identify inputs and outputs.
- Clarify constraints.
- Consider edge cases.
- Ask questions if something is unclear.

### Step 2: Explore Concrete Examples

- Start with simple examples.
- Test more complex inputs.
- Identify edge cases.
- Write expected outputs.

### Step 3: Break It Down

- Create a logical plan.
- Write pseudocode.
- Divide the problem into smaller steps.
- Explain your approach before coding.

### Step 4: Solve or Simplify

- Implement the solution.
- Start with a simpler version if necessary.
- Gradually add missing requirements.
- Test your implementation.

### Step 5: Look Back and Refactor

- Review the code.
- Check edge cases.
- Analyze time complexity.
- Analyze space complexity.
- Improve readability and performance.

---

## 11. Important Coding Interview Tips

When solving problems in an interview:

1. Do not immediately start coding.
2. Explain your understanding of the problem.
3. Ask questions about unclear requirements.
4. Discuss simple and edge-case examples.
5. Explain your plan before implementation.
6. Write readable and meaningful code.
7. Test your solution with different inputs.
8. Analyze time and space complexity.
9. Refactor if time permits.

**Remember:** Interviewers are interested not only in your final code but also in how you approach and solve problems.

---

# Part 3: Practice

## 12. Practice Questions

Try using the five-step approach for each problem.

### Question 1: Add Two Numbers

Write a function that accepts two numbers and returns their sum.

```javascript
// Input
add(10, 20);

// Expected Output
30
```

### Question 2: Find the Largest Number

Write a function that accepts an array of numbers and returns the largest number.

```javascript
// Input
[10, 25, 5, 40, 15]

// Expected Output
40
```

### Question 3: Count Characters

Write a function that counts the occurrences of each character in a string.

```javascript
// Input
"hello"

// Expected Output
{
  h: 1,
  e: 1,
  l: 2,
  o: 1
}
```

### Question 4: Reverse a String

Write a function that reverses a given string.

```javascript
// Input
"kishan"

// Expected Output
"nahsik"
```

### Question 5: Check Even or Odd

Write a function that checks whether a number is even or odd.

```javascript
// Input
checkEvenOdd(10);

// Expected Output
"Even"
```

---

## 13. Chapter Summary

Problem-solving is a skill that improves through practice and a structured approach.

The five steps are:

| Step | What to Remember |
|---|---|
| Understand the Problem | Know exactly what you need to solve |
| Explore Concrete Examples | Test different inputs and edge cases |
| Break It Down | Create a plan and pseudocode |
| Solve or Simplify | Implement the solution gradually |
| Look Back and Refactor | Improve correctness, readability, and performance |

### Final Learning Checklist

- [ ] Understand what an algorithm is.
- [ ] Understand why problem-solving is important.
- [ ] Learn how to identify inputs and outputs.
- [ ] Practice exploring concrete examples.
- [ ] Identify edge cases.
- [ ] Write pseudocode before coding.
- [ ] Learn to simplify complex problems.
- [ ] Understand refactoring.
- [ ] Practice all five coding questions.
- [ ] Apply the five-step approach to interview questions.

---


These patterns help identify efficient approaches to coding challenges instead of solving every problem from scratch.
