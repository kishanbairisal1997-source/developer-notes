# Part 19: Heap Sort

## 1. What is Heap Sort?

Heap Sort is a comparison-based sorting algorithm that uses a Binary Heap data structure to sort elements.

It generally uses a Max Heap to sort an array in ascending order.

A Max Heap is a complete binary tree in which every parent node is greater than or equal to its child nodes.

### Example

```javascript
let arr = [12, 11, 13, 5, 6, 7];

// Sorted Array
[5, 6, 7, 11, 12, 13]
```

### Key Concept

Heap Sort follows these steps:

1. Convert the array into a Max Heap.
2. The maximum element will be at the root.
3. Swap the root with the last element.
4. Reduce the heap size.
5. Restore the Max Heap property using Heapify.
6. Repeat until the array is sorted.

## 2. What is a Binary Heap?

A Binary Heap is a complete binary tree that follows a specific ordering property.

There are two main types:

1. Max Heap
2. Min Heap

### Max Heap

In a Max Heap, the parent node is greater than or equal to its children.

Example:

```text
          50
         /  \
        30   40
       / \   /
      10 20 35
```

The largest element is always at the root.

### Min Heap

In a Min Heap, the parent node is less than or equal to its children.

Example:

```text
          10
         /  \
        20   15
       / \   /
      40 30 35
```

The smallest element is always at the root.

## 3. What is a Complete Binary Tree?

A Complete Binary Tree is a binary tree in which:

1. Every level is completely filled except possibly the last level.
2. The last level is filled from left to right.

Example:

```text
          10
         /  \
        20   30
       / \   /
      40 50 60
```

This structure is important because a Binary Heap can be efficiently represented using an array.

## 4. Array Representation of a Binary Heap

A Binary Heap is commonly stored in an array instead of using separate tree nodes.

Consider:

```javascript
let heap = [50, 30, 40, 10, 20, 35];
```

Tree representation:

```text
          50
         /  \
        30   40
       / \   /
      10 20 35
```

Array representation:

```text
Index:   0   1   2   3   4   5
Value:  50  30  40  10  20  35
```

### Index Formulas

For a node at index `i` in a zero-based array:

| Relationship | Formula |
|---|---|
| Parent | Math.floor((i - 1) / 2) |
| Left Child | 2 * i + 1 |
| Right Child | 2 * i + 2 |

### Example

```javascript
let arr = [50, 30, 40, 10, 20, 35];

let i = 1;

let parent = Math.floor((i - 1) / 2);

let leftChild = 2 * i + 1;

let rightChild = 2 * i + 2;

console.log(parent);     // 0
console.log(leftChild);  // 3
console.log(rightChild); // 4
```

For index 1:

```text
Parent = 50
Left Child = 10
Right Child = 20
```

## 5. What is Heapify?

Heapify is an operation used to restore the Heap property when it is violated.

For a Max Heap, the parent must be greater than or equal to its children.

If a child is larger than its parent, we swap the parent with the largest child and continue checking downward.

### Example

Before Heapify:

```text
          10
         /  \
        30   20
```

The Max Heap property is violated because 30 is greater than 10.

After Heapify:

```text
          30
         /  \
        10   20
```

Now the Max Heap property is restored.

## 6. Understanding Heapify Step-by-Step

Consider:

```javascript
let arr = [10, 30, 20];
```

We want to create a Max Heap.

### Step 1: Find the Parent

```javascript
let i = 0;
```

The root is at index 0.

### Step 2: Find Children

```javascript
let left = 2 * i + 1;
let right = 2 * i + 2;
```

Values:

```text
Parent = 10
Left Child = 30
Right Child = 20
```

### Step 3: Find the Largest Value

```text
Largest = 30
```

### Step 4: Swap Parent and Largest Child

```javascript
[30, 10, 20]
```

Now the array represents a valid Max Heap.

## 7. Heapify Implementation in JavaScript

```javascript
function heapify(arr, n, i) {

    let largest = i;

    let left = 2 * i + 1;

    let right = 2 * i + 2;

    // Check left child
    if (left < n && arr[left] > arr[largest]) {

        largest = left;
    }

    // Check right child
    if (right < n && arr[right] > arr[largest]) {

        largest = right;
    }

    // Swap if parent is not the largest
    if (largest !== i) {

        [arr[i], arr[largest]] = [arr[largest], arr[i]];

        // Heapify the affected subtree
        heapify(arr, n, largest);
    }
}

let numbers = [10, 30, 20];

heapify(numbers, numbers.length, 0);

console.log(numbers);

// Output:
// [30, 10, 20]
```

### Explanation

- `largest = i`: Initially, assume the parent is the largest.
- `left = 2 * i + 1`: Finds the left child.
- `right = 2 * i + 2`: Finds the right child.
- Compare the parent with both children.
- If a child is larger, update `largest`.
- Swap if the parent is not the largest.
- Recursively Heapify the affected subtree.

## 8. What is Build Max Heap?

Build Max Heap converts an unsorted array into a valid Max Heap.

Instead of starting from the root, we begin from the last non-leaf node and move backward toward the root.

### Formula

```javascript
let startIndex = Math.floor(arr.length / 2) - 1;
```

Why?

All nodes after the last non-leaf node are leaf nodes.

Leaf nodes already satisfy the Heap property because they have no children.

### Example

```javascript
let arr = [4, 10, 3, 5, 1];
```

Initial Tree:

```text
          4
         / \
        10  3
       / \
      5   1
```

After Build Max Heap:

```text
          10
         /  \
        5    3
       / \
      4   1
```

Array representation:

```javascript
[10, 5, 3, 4, 1]
```

### Build Max Heap Implementation

```javascript
function buildMaxHeap(arr) {

    let n = arr.length;

    let startIndex = Math.floor(n / 2) - 1;

    for (let i = startIndex; i >= 0; i--) {

        heapify(arr, n, i);
    }

    return arr;
}

function heapify(arr, n, i) {

    let largest = i;

    let left = 2 * i + 1;

    let right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest]) {
        largest = left;
    }

    if (right < n && arr[right] > arr[largest]) {
        largest = right;
    }

    if (largest !== i) {

        [arr[i], arr[largest]] = [arr[largest], arr[i]];

        heapify(arr, n, largest);
    }
}

console.log(buildMaxHeap([4, 10, 3, 5, 1]));

// Output:
// [10, 5, 3, 4, 1]
```

## 9. Heap Sort Step-by-Step Dry Run

Consider:

```javascript
let arr = [4, 10, 3, 5, 1];
```

### Step 1: Build Max Heap

Convert the array into a Max Heap.

```javascript
[10, 5, 3, 4, 1]
```

Tree:

```text
          10
         /  \
        5    3
       / \
      4   1
```

### Step 2: Swap Root with Last Element

Swap the maximum element with the last element.

```javascript
[1, 5, 3, 4, 10]
```

The element `10` is now in its correct sorted position.

Reduce the heap size to 4.

### Step 3: Heapify Remaining Elements

```javascript
[5, 4, 3, 1, 10]
```

The remaining heap is now a Max Heap.

### Step 4: Swap Root with Last Heap Element

```javascript
[1, 4, 3, 5, 10]
```

The element `5` is now in its correct position.

Reduce the heap size to 3.

Heapify:

```javascript
[4, 1, 3, 5, 10]
```

### Step 5: Continue the Process

Swap the root with the last element of the remaining heap:

```javascript
[3, 1, 4, 5, 10]
```

Heapify:

```javascript
[3, 1, 4, 5, 10]
```

### Step 6: Final Swap

```javascript
[1, 3, 4, 5, 10]
```

Final Sorted Array:

```javascript
[1, 3, 4, 5, 10]
```

## 10. Heap Sort Implementation in JavaScript

### Complete Implementation

```javascript
function heapify(arr, n, i) {

    let largest = i;

    let left = 2 * i + 1;

    let right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest]) {

        largest = left;
    }

    if (right < n && arr[right] > arr[largest]) {

        largest = right;
    }

    if (largest !== i) {

        [arr[i], arr[largest]] = [arr[largest], arr[i]];

        heapify(arr, n, largest);
    }
}

function heapSort(arr) {

    let n = arr.length;

    // Step 1: Build Max Heap
    for (let i = Math.floor(n / 2) - 1; i >= 0; i--) {

        heapify(arr, n, i);
    }

    // Step 2: Extract elements one by one
    for (let i = n - 1; i > 0; i--) {

        // Move maximum element to the end
        [arr[0], arr[i]] = [arr[i], arr[0]];

        // Restore Max Heap
        heapify(arr, i, 0);
    }

    return arr;
}

let numbers = [12, 11, 13, 5, 6, 7];

console.log(heapSort(numbers));

// Output:
// [5, 6, 7, 11, 12, 13]
```

### Important Explanation

**Step 1: Build Max Heap**

```javascript
for (let i = Math.floor(n / 2) - 1; i >= 0; i--) {
    heapify(arr, n, i);
}
```

Creates a Max Heap from the unsorted array.

**Step 2: Move Maximum to the End**

```javascript
[arr[0], arr[i]] = [arr[i], arr[0]];
```

The root contains the maximum element.

Swap it with the last element in the current heap.

**Step 3: Reduce Heap Size**

```javascript
heapify(arr, i, 0);
```

The sorted element is excluded by reducing the heap size to `i`.

Heapify restores the Max Heap property in the remaining elements.

Repeat until the array is sorted.

## 11. Min Heap vs Max Heap

| Feature | Min Heap | Max Heap |
|---|---|---|
| Root Element | Smallest | Largest |
| Parent Relationship | Parent <= Children | Parent >= Children |
| Common Use | Minimum Priority Queue | Maximum Priority Queue |
| Heap Sort | Can sort descending | Can sort ascending |

### Important

- Max Heap is commonly used for ascending Heap Sort.
- Min Heap can be used for descending Heap Sort.

## 12. Time and Space Complexity

Let `n` represent the number of elements.

### Time Complexity

| Operation | Complexity |
|---|---|
| Build Max Heap | O(n) |
| Heapify | O(log n) |
| Extract Maximum | O(log n) |
| Heap Sort | O(n log n) |

### Overall Time Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

### Space Complexity

For the recursive Heapify implementation:

```text
O(log n)
```

This is the recursion stack in the worst case.

An iterative Heapify implementation can reduce auxiliary space to O(1).

### Important Point

Heap Sort has O(n log n) time complexity in all three cases and can be implemented in-place with O(1) auxiliary space using iterative Heapify.

## 13. Important Characteristics of Heap Sort

| Property | Heap Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Technique | Binary Heap |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Auxiliary Space | O(1) Iterative |
| Stable | No |
| In-place | Yes |
| Main Data Structure | Binary Heap |

## 14. Advantages of Heap Sort

1. Guaranteed O(n log n) time complexity.
2. Can sort arrays in-place.
3. Does not require an additional output array.
4. Performs consistently across different input arrangements.
5. Useful when predictable worst-case performance is important.
6. Helps understand Binary Heap and Priority Queue concepts.

## 15. Disadvantages of Heap Sort

1. Not a stable sorting algorithm.
2. Often has poorer practical cache performance than Quick Sort.
3. Heap operations can be harder to understand initially.
4. Recursive Heapify requires additional stack space.
5. Usually performs more data movement than some alternative sorting algorithms.

## 16. Heap Sort vs Quick Sort vs Merge Sort

| Feature | Heap Sort | Quick Sort | Merge Sort |
|---|---|---|---|
| Technique | Binary Heap | Partitioning | Divide and Conquer |
| Best Time | O(n log n) | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) | O(n log n) |
| Worst Time | O(n log n) | O(n²) | O(n log n) |
| Auxiliary Space | O(1) Iterative | O(log n) Average | O(n) |
| Stable | No | No | Yes |
| In-place | Yes | Usually | No (Standard) |

## 17. When Should We Use Heap Sort?

Heap Sort is useful when:

1. Guaranteed O(n log n) sorting performance is required.
2. Additional memory usage should be minimized.
3. In-place sorting is preferred.
4. Worst-case performance matters.
5. Understanding or implementing heap-based algorithms is required.

### When Should We Avoid Heap Sort?

Avoid Heap Sort when:

- Stability is required.
- Practical cache performance is especially important.
- A stable sorting algorithm is preferred.
- A different algorithm better matches the input and performance requirements.

## 18. Heap Sort Interview Questions

### Q1. What is Heap Sort?

Heap Sort is a comparison-based sorting algorithm that uses a Binary Heap to sort elements.

### Q2. What is a Binary Heap?

A Binary Heap is a complete binary tree that follows either the Max Heap or Min Heap property.

### Q3. What is the difference between Min Heap and Max Heap?

- Min Heap: Parent is smaller than or equal to its children.
- Max Heap: Parent is greater than or equal to its children.

### Q4. What is Heapify?

Heapify is an operation that restores the Heap property when it is violated.

### Q5. What is the time complexity of Heap Sort?

O(n log n) in the best, average, and worst cases.

### Q6. What is the time complexity of Build Max Heap?

O(n), not O(n log n).

### Q7. Why is Build Heap O(n)?

Most nodes are near the bottom of the tree and require only a small amount of Heapify work.

The total work across all nodes adds up to O(n).

### Q8. Is Heap Sort stable?

No. Standard Heap Sort does not preserve the relative order of equal elements.

### Q9. Is Heap Sort in-place?

Yes. Standard array-based Heap Sort uses O(1) auxiliary space when Heapify is implemented iteratively.

### Q10. Why do we use Max Heap for ascending sorting?

Because the largest element is always at the root. We repeatedly move it to the end of the array.

### Q11. What is the parent index formula?

```javascript
Math.floor((i - 1) / 2);
```

### Q12. What is the left child index formula?

```javascript
2 * i + 1;
```

### Q13. What is the right child index formula?

```javascript
2 * i + 2;
```

### Q14. What is the difference between Heap Sort and Quick Sort?

Heap Sort guarantees O(n log n) worst-case time, while Quick Sort has O(n²) worst-case time with a poor pivot strategy.

### Q15. Where are Heaps used in real applications?

Heaps are commonly used in:

- Priority Queues.
- Task Scheduling.
- CPU Scheduling.
- Dijkstra's Shortest Path Algorithm.
- Finding the Kth Largest or Smallest Element.
- Top K Problems.

## 19. Practice Problems

Try solving these problems without looking at the implementation.

1. Implement Heap Sort in JavaScript.
2. Build a Max Heap from an unsorted array.
3. Build a Min Heap from an unsorted array.
4. Implement Heapify recursively.
5. Implement Heapify iteratively.
6. Find the maximum element using Max Heap.
7. Find the minimum element using Min Heap.
8. Find the Kth largest element in an array.
9. Find the Kth smallest element in an array.
10. Implement Heap Sort in descending order.
11. Explain why Build Max Heap takes O(n).
12. Compare Heap Sort with Quick Sort and Merge Sort.

## 20. Key Takeaways

- Heap Sort is a comparison-based sorting algorithm.
- It uses a Binary Heap data structure.
- A Max Heap is used for ascending sorting.
- A Min Heap can be used for descending sorting.
- Heapify restores the Heap property.
- Build Max Heap takes O(n) time.
- Heap Sort takes O(n log n) time in all cases.
- Standard Heap Sort is not stable.
- Iterative Heap Sort uses O(1) auxiliary space.
- Heaps are important for Priority Queue and Top K problems.

## 21. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Heap Sort |
| Technique | Binary Heap |
| Algorithm Type | Comparison-Based |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Build Heap | O(n) |
| Auxiliary Space | O(1) Iterative |
| Stable | No |
| In-place | Yes |
| Main Data Structure | Binary Heap |

---
