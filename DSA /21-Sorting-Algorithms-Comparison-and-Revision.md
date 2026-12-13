# Part 21: Sorting Algorithms – Complete Comparison and Revision

## 1. Introduction to Sorting Algorithms

Sorting is the process of arranging elements in a particular order.

Most commonly, we sort elements in:

1. Ascending Order
2. Descending Order

### Example

```javascript
let arr = [5, 2, 8, 1, 9, 3];

// Ascending Order
[1, 2, 3, 5, 8, 9]

// Descending Order
[9, 8, 5, 3, 2, 1]
```

Sorting is one of the most important topics in Data Structures and Algorithms (DSA).

It is used in:

- Searching algorithms.
- Database operations.
- Ranking systems.
- E-commerce product listings.
- Data analysis.
- Scheduling systems.
- Competitive programming.

## 2. Types of Sorting Algorithms

Sorting algorithms can be broadly classified into two categories.

### A. Comparison-Based Sorting

These algorithms compare elements to determine their correct order.

Examples:

1. Bubble Sort
2. Selection Sort
3. Insertion Sort
4. Merge Sort
5. Quick Sort
6. Heap Sort
7. Shell Sort

### B. Non-Comparison-Based Sorting

These algorithms use techniques other than directly comparing complete elements.

Examples:

1. Counting Sort
2. Radix Sort
3. Bucket Sort

### Comparison

| Comparison-Based | Non-Comparison-Based |
|---|---|
| Uses comparisons between elements | Uses counting, digit processing, or distribution |
| Examples: Quick Sort, Merge Sort | Examples: Counting Sort, Radix Sort |
| General-purpose sorting is possible | Usually requires specific input assumptions |
| Comparison sorting has an Ω(n log n) worst-case lower bound | Can achieve better than O(n log n) under suitable assumptions |

## 3. Complete Sorting Algorithms List

| No. | Algorithm | Technique |
|---|---|---|
| 1 | Bubble Sort | Repeated Adjacent Swapping |
| 2 | Selection Sort | Minimum Element Selection |
| 3 | Insertion Sort | Element Insertion |
| 4 | Merge Sort | Divide and Conquer |
| 5 | Quick Sort | Partitioning |
| 6 | Counting Sort | Frequency Counting |
| 7 | Radix Sort | Digit-by-Digit Sorting |
| 8 | Bucket Sort | Bucket Distribution |
| 9 | Heap Sort | Binary Heap |
| 10 | Shell Sort | Gapped Insertion |

## 4. Complete Time Complexity Comparison

This is one of the most important tables for DSA interviews.

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Bubble Sort (Optimized) | O(n) | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) |
| Radix Sort | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) |
| Bucket Sort | O(n + k) | O(n + k)* | O(n²)* |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) |
| Shell Sort | Gap-dependent | Gap-dependent | Gap-dependent |

*Bucket Sort's average and worst-case complexities depend on the distribution and the sorting algorithm used inside each bucket. The common O(n²) worst case assumes a quadratic-time bucket sorter.*

**Important Variables:**

- `n` = Number of elements.
- `k` = Range of possible values or number of buckets, depending on the algorithm.
- `d` = Number of digit positions.
- `b` = Number of possible digit values (Radix Sort base).

## 5. Space Complexity Comparison

| Algorithm | Auxiliary Space |
|---|---|
| Bubble Sort | O(1) |
| Selection Sort | O(1) |
| Insertion Sort | O(1) |
| Merge Sort | O(n) |
| Quick Sort | O(log n) Average Recursion Stack |
| Counting Sort | O(k) Basic |
| Radix Sort | O(n + b) |
| Bucket Sort | O(n + k) |
| Heap Sort | O(1) Iterative |
| Shell Sort | O(1) |

Note: Recursive Quick Sort can use O(n) stack space in the worst case. Recursive Heapify also uses O(log n) stack space in the worst case.

## 6. Stable vs Unstable Sorting

Stability means that elements with equal sorting keys maintain their original relative order.

### Example

Consider an array of objects:

```javascript
let students = [
    { name: "Amit", marks: 80 },
    { name: "Rahul", marks: 90 },
    { name: "Kishan", marks: 80 }
];
```

Sort students by marks in ascending order.

A stable sorting algorithm preserves the original order of students who have equal marks.

Therefore:

```javascript
[
    { name: "Amit", marks: 80 },
    { name: "Kishan", marks: 80 },
    { name: "Rahul", marks: 90 }
]
```

Amit appears before Kishan because both have 80 marks and Amit appeared first originally.

### Stable Sorting Algorithms

| Algorithm | Stable? |
|---|---|
| Bubble Sort | Yes |
| Selection Sort | No (Standard) |
| Insertion Sort | Yes |
| Merge Sort | Yes (Standard Implementation) |
| Quick Sort | No (Standard Implementation) |
| Counting Sort | Yes (Cumulative-Count Version) |
| Radix Sort | Yes (With Stable Digit Sorting) |
| Bucket Sort | Depends on Internal Sorting |
| Heap Sort | No |
| Shell Sort | No |

### Why Is Stability Important?

Stability is useful when:

- Sorting records using multiple fields.
- Preserving an earlier sorting order.
- Sorting student records by marks and then name.
- Sorting employee records by department and salary.

## 7. In-place vs Out-of-place Sorting

### In-place Sorting

An in-place sorting algorithm rearranges elements inside the original array using a small amount of auxiliary memory.

Examples:

- Bubble Sort
- Selection Sort
- Insertion Sort
- Heap Sort
- Shell Sort

### Out-of-place Sorting

An out-of-place sorting algorithm uses additional storage proportional to the input or another relevant data structure.

Examples:

- Merge Sort
- Counting Sort (Stable Version)
- Radix Sort
- Bucket Sort

### Comparison

| Algorithm | In-place? |
|---|---|
| Bubble Sort | Yes |
| Selection Sort | Yes |
| Insertion Sort | Yes |
| Merge Sort | No (Standard Implementation) |
| Quick Sort | Usually Yes (Array Partitioning) |
| Counting Sort | No (Standard Stable Version) |
| Radix Sort | No (Standard Implementation) |
| Bucket Sort | No |
| Heap Sort | Yes |
| Shell Sort | Yes |

## 8. Understanding the Big O Ranking

For large inputs, we generally prefer algorithms with lower growth rates.

A simplified order from better to worse growth is:

```text
O(1)
O(log n)
O(n)
O(n log n)
O(n²)
O(n³)
O(2ⁿ)
O(n!)
```

For sorting:

- O(n) can be achieved by special-purpose algorithms under suitable assumptions.
- O(n log n) is the typical target for general comparison-based sorting.
- O(n²) algorithms can still be useful for small or nearly sorted arrays.

### Example

Suppose:

```text
n = 1000
```

Approximate operation growth:

| Complexity | Growth |
|---|---:|
| O(n) | 1,000 |
| O(n log₂ n) | 9,966 |
| O(n²) | 1,000,000 |

This illustrates why quadratic algorithms become expensive as input size grows.

## 9. Which Sorting Algorithm Should We Use?

There is no single best sorting algorithm for every situation.

The correct choice depends on:

- Input size.
- Data distribution.
- Stability requirements.
- Available memory.
- Required worst-case performance.
- Whether data is already nearly sorted.

### Common Scenarios

| Situation | Suitable Algorithm |
|---|---|
| Very small arrays | Insertion Sort |
| Nearly sorted arrays | Insertion Sort |
| General-purpose efficient sorting | Quick Sort or a hybrid algorithm |
| Guaranteed O(n log n) worst case | Heap Sort or Merge Sort |
| Stable sorting required | Merge Sort |
| Small integer range | Counting Sort |
| Multi-digit integer keys | Radix Sort |
| Uniformly distributed values | Bucket Sort |
| Low additional memory | Heap Sort or Shell Sort |

These are general guidelines, not universal rules.

## 10. JavaScript Built-in Sort()

JavaScript provides a built-in sorting method called `sort()`.

### Basic Example

```javascript
let arr = [5, 2, 8, 1, 9];

arr.sort();

console.log(arr);

// Output:
// [1, 2, 5, 8, 9]
```

However, JavaScript's default `sort()` converts elements to strings and compares their string representations.

### Important Example

```javascript
let numbers = [10, 5, 100, 25];

numbers.sort();

console.log(numbers);

// Output:
// [10, 100, 25, 5]
```

Why?

Because default sorting compares string representations.

### Correct Way to Sort Numbers in Ascending Order

```javascript
let numbers = [10, 5, 100, 25];

numbers.sort((a, b) => a - b);

console.log(numbers);

// Output:
// [5, 10, 25, 100]
```

### Descending Order

```javascript
let numbers = [10, 5, 100, 25];

numbers.sort((a, b) => b - a);

console.log(numbers);

// Output:
// [100, 25, 10, 5]
```

### Sorting Strings

```javascript
let names = ["Rahul", "Amit", "Kishan", "Vishal"];

names.sort();

console.log(names);

// Output:
// ["Amit", "Kishan", "Rahul", "Vishal"]
```

For locale-aware string ordering:

```javascript
let names = ["Rahul", "Amit", "Kishan", "Vishal"];

names.sort((a, b) => a.localeCompare(b));

console.log(names);
```

### Sorting Objects by a Property

```javascript
let students = [
    { name: "Kishan", marks: 85 },
    { name: "Amit", marks: 95 },
    { name: "Rahul", marks: 75 }
];

students.sort((a, b) => a.marks - b.marks);

console.log(students);
```

Output:

```javascript
[
    { name: "Rahul", marks: 75 },
    { name: "Kishan", marks: 85 },
    { name: "Amit", marks: 95 }
]
```

### Sorting Objects by Multiple Properties

First sort by marks, then by name when marks are equal.

```javascript
let students = [
    { name: "Kishan", marks: 85 },
    { name: "Amit", marks: 95 },
    { name: "Rahul", marks: 85 }
];

students.sort((a, b) => {

    if (a.marks !== b.marks) {
        return a.marks - b.marks;
    }

    return a.name.localeCompare(b.name);
});

console.log(students);
```

### Important Points About JavaScript sort()

1. `sort()` modifies the original array.
2. Default sorting compares string representations.
3. Use a comparator for numeric sorting.
4. Modern ECMAScript specifies stable Array sorting.
5. The exact time and space complexity of `sort()` is not guaranteed by the JavaScript specification.
6. Use `toSorted()` when you want a sorted copy without modifying the original array.

### Using toSorted()

```javascript
let numbers = [10, 5, 100, 25];

let sortedNumbers = numbers.toSorted((a, b) => a - b);

console.log(sortedNumbers);

// [5, 10, 25, 100]

console.log(numbers);

// [10, 5, 100, 25]
```

## 11. Common Sorting Mistakes

### Mistake 1: Forgetting the Numeric Comparator

Incorrect:

```javascript
[10, 5, 100].sort();
```

Correct:

```javascript
[10, 5, 100].sort((a, b) => a - b);
```

### Mistake 2: Confusing Stable and In-place

Stability and in-place behavior are different properties.

An algorithm can be stable but not in-place, or in-place but not stable.

### Mistake 3: Assuming Every Sorting Algorithm Takes O(n log n)

Bubble Sort, Selection Sort, and Insertion Sort have O(n²) worst-case time complexity.

### Mistake 4: Forgetting Quick Sort's Worst Case

Quick Sort can take O(n²) time with poor pivot choices.

### Mistake 5: Assuming Counting Sort Is Always Fast

Counting Sort can consume too much memory if the range of possible values is very large.

### Mistake 6: Ignoring the Input Distribution

Bucket Sort performs well when elements are distributed suitably across buckets.

## 12. Sorting Interview Questions

### Q1. What is sorting?

Sorting is the process of arranging elements in a particular order, such as ascending or descending order.

### Q2. What is the difference between comparison-based and non-comparison-based sorting?

Comparison-based sorting uses comparisons between elements. Non-comparison-based sorting uses techniques such as frequency counting, digit processing, or distribution.

### Q3. What is a stable sorting algorithm?

A stable sorting algorithm preserves the original relative order of elements with equal sorting keys.

### Q4. What is an in-place sorting algorithm?

An in-place sorting algorithm rearranges elements within the original collection using a small amount of auxiliary memory.

### Q5. Which sorting algorithms have O(n²) worst-case time complexity?

Common examples:

- Bubble Sort
- Selection Sort
- Insertion Sort
- Quick Sort
- Shell Sort (with common gap sequences)

### Q6. Which sorting algorithms guarantee O(n log n) worst-case time?

- Merge Sort
- Heap Sort

### Q7. Which sorting algorithm is best for nearly sorted arrays?

Insertion Sort is often a good choice for small or nearly sorted arrays.

### Q8. Why is Merge Sort stable?

In a standard implementation, equal elements from the left half are selected before equal elements from the right half.

### Q9. Why is Quick Sort often fast in practice?

It has good average-case performance, relatively low overhead, and good cache behavior in common implementations.

### Q10. Why does Heap Sort use a Max Heap for ascending order?

The largest element is at the root and can be moved to the last unsorted position repeatedly.

### Q11. What is the lower bound for comparison-based sorting?

The worst-case lower bound is Ω(n log n) comparisons for general comparison-based sorting.

### Q12. Can we sort in O(n) time?

Yes, under suitable assumptions using algorithms such as Counting Sort, Radix Sort, or Bucket Sort.

### Q13. Is JavaScript sort() stable?

Yes. Modern ECMAScript specifies stable sorting for Array.prototype.sort().

### Q14. Does JavaScript sort() modify the original array?

Yes. `sort()` sorts the original array in place.

### Q15. What is the difference between sort() and toSorted()?

- `sort()` modifies the original array.
- `toSorted()` returns a sorted copy without modifying the original array.

## 13. Practical Sorting Problems

Try solving these problems using JavaScript.

### Problem 1: Sort an Array in Ascending Order

```javascript
let arr = [5, 2, 8, 1, 9];

// Expected Output:
// [1, 2, 5, 8, 9]
```

### Problem 2: Sort an Array in Descending Order

```javascript
let arr = [10, 4, 8, 2, 6];

// Expected Output:
// [10, 8, 6, 4, 2]
```

### Problem 3: Find the Second Largest Element

```javascript
let arr = [10, 5, 20, 8, 15];

// Expected Output:
// 15
```

Try solving without sorting the entire array.

### Problem 4: Sort an Array of Objects by Age

```javascript
let users = [
    { name: "Kishan", age: 29 },
    { name: "Amit", age: 25 },
    { name: "Rahul", age: 32 }
];

// Expected order:
// Amit, Kishan, Rahul
```

### Problem 5: Sort Zeros and Ones

```javascript
let arr = [1, 0, 1, 0, 1, 0];

// Expected Output:
// [0, 0, 0, 1, 1, 1]
```

### Problem 6: Move All Zeros to the End

```javascript
let arr = [0, 1, 0, 3, 12];

// Expected Output:
// [1, 3, 12, 0, 0]
```

### Problem 7: Sort an Array Without Using sort()

```javascript
let arr = [8, 4, 2, 9, 1];

// Expected Output:
// [1, 2, 4, 8, 9]
```

Try implementing Merge Sort or Quick Sort.

### Problem 8: Find the Kth Largest Element

```javascript
let arr = [3, 2, 1, 5, 6, 4];

let k = 2;

// Expected Output:
// 5
```

### Problem 9: Merge Two Sorted Arrays

```javascript
let arr1 = [1, 3, 5];
let arr2 = [2, 4, 6];

// Expected Output:
// [1, 2, 3, 4, 5, 6]
```

### Problem 10: Sort an Array Containing Negative Numbers

```javascript
let arr = [-5, 3, -1, 8, 0, -2];

// Expected Output:
// [-5, -2, -1, 0, 3, 8]
```

## 14. Sorting Revision Checklist

Use this checklist to track your understanding.

- [ ] Bubble Sort
- [ ] Selection Sort
- [ ] Insertion Sort
- [ ] Merge Sort
- [ ] Quick Sort
- [ ] Counting Sort
- [ ] Radix Sort
- [ ] Bucket Sort
- [ ] Heap Sort
- [ ] Shell Sort
- [ ] Time Complexity Comparison
- [ ] Space Complexity Comparison
- [ ] Stable vs Unstable Sorting
- [ ] In-place vs Out-of-place Sorting
- [ ] JavaScript sort()
- [ ] Sorting Interview Questions
- [ ] Practical Sorting Problems

## 15. Key Takeaways

1. Sorting is a fundamental DSA concept.
2. Comparison-based sorting has an Ω(n log n) worst-case lower bound.
3. Non-comparison-based algorithms can be faster under suitable assumptions.
4. Stability preserves the relative order of equal elements.
5. In-place sorting minimizes additional memory usage.
6. Merge Sort and Heap Sort guarantee O(n log n) worst-case time.
7. Quick Sort has O(n log n) average time but O(n²) worst-case time.
8. Insertion Sort works well for small or nearly sorted arrays.
9. Counting Sort, Radix Sort, and Bucket Sort have specific input requirements.
10. JavaScript numeric sorting requires a comparator.

## 16. Final Sorting Algorithms Revision Table

| Algorithm | Best | Average | Worst | Stable |
|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | No |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | Stable Version |
| Radix Sort | O(d(n+b)) | O(d(n+b)) | O(d(n+b)) | With Stable Passes |
| Bucket Sort | O(n+k) | O(n+k)* | O(n²)* | Depends |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | No |
| Shell Sort | Gap-dependent | Gap-dependent | O(n²) for simple sequence | No |

*Bucket Sort complexities depend on distribution and the internal bucket-sorting algorithm.*

---
