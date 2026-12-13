
# Part 15: Quick Sort

## 1. What is Quick Sort?

Quick Sort is an efficient comparison-based sorting algorithm that uses the Divide and Conquer approach.

It selects an element called a Pivot and rearranges the array so that:

1. Elements smaller than the pivot are placed on the left.
2. Elements greater than the pivot are placed on the right.
3. The pivot is placed in its correct sorted position.

The same process is then repeated recursively for the left and right portions.

### Example

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];

// Sorted Array
[1, 2, 3, 4, 5, 6, 7, 8]
```

## 2. What is a Pivot?

A Pivot is an element selected from the array that helps divide the array into smaller sections.

The pivot is used to rearrange elements around it.

### Example

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];

let pivot = 2;
```

After partitioning:

```text
[1] [2] [8, 3, 5, 4, 7, 6]
     |
   Pivot
```

The pivot `2` is now in its correct sorted position.

**Important:** The pivot selection strategy can affect Quick Sort's performance.

## 3. Different Pivot Selection Strategies

There are several ways to select a pivot.

### 1. First Element as Pivot

```javascript
let pivot = arr[0];
```

The first element is selected as the pivot.

### 2. Last Element as Pivot

```javascript
let pivot = arr[arr.length - 1];
```

The last element is selected as the pivot.

### 3. Middle Element as Pivot

```javascript
let pivot = arr[Math.floor(arr.length / 2)];
```

The middle element is selected as the pivot.

### 4. Random Element as Pivot

A random element is selected as the pivot.

Random pivot selection can reduce the likelihood of repeatedly encountering unfavorable partitions on certain input patterns.

## 4. How Does Quick Sort Work?

Consider the following array:

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];
```

For this example, we will select the last element as the pivot.

### Initial Array

```text
[8, 3, 5, 4, 7, 6, 1, 2]
```

Pivot:

```text
Pivot = 2
```

### Pass 1: Partition Around Pivot 2

Elements smaller than `2` are moved to the left.

Elements greater than `2` are moved to the right.

```text
[1] [2] [8, 3, 5, 4, 7, 6]
     |
   Pivot
```

Now `2` is in its correct position.

### Pass 2: Sort the Left Portion

```text
[1]
```

Only one element exists, so it is already sorted.

### Pass 3: Sort the Right Portion

Consider:

```text
[8, 3, 5, 4, 7, 6]
```

Select the last element as the pivot.

```text
Pivot = 6
```

After partitioning:

```text
[3, 5, 4] [6] [8, 7]
            |
          Pivot
```

### Pass 4: Sort the Left Portion

Consider:

```text
[3, 5, 4]
```

Select `4` as the pivot.

After partitioning:

```text
[3] [4] [5]
     |
   Pivot
```

### Pass 5: Sort the Right Portion

Consider:

```text
[8, 7]
```

Select `7` as the pivot.

After partitioning:

```text
[7] [8]
     |
   Pivot
```

### Final Sorted Array

```javascript
[1, 2, 3, 4, 5, 6, 7, 8]
```

## 5. Understanding Partitioning

Partitioning is the most important operation in Quick Sort.

It rearranges the elements around the selected pivot.

For this implementation, we will use the last element as the pivot.

### Example

```javascript
let arr = [8, 3, 5, 4, 7, 6, 1, 2];
```

Pivot:

```javascript
let pivot = 2;
```

The partition function:

1. Selects the pivot.
2. Checks every element before the pivot.
3. Moves elements smaller than or equal to the pivot to the left.
4. Places the pivot in its correct position.
5. Returns the pivot's final index.

## 6. Quick Sort Implementation in JavaScript

We will implement Quick Sort using two functions:

1. quickSort(): Recursively sorts the array.
2. partition(): Rearranges elements around the pivot.

### Step 1: Implement partition()

```javascript
function partition(arr, low, high) {

    // Select last element as pivot
    let pivot = arr[high];

    let i = low - 1;

    for (let j = low; j < high; j++) {

        if (arr[j] <= pivot) {

            i++;

            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }

    // Place pivot in its correct position
    [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];

    return i + 1;
}
```

### Explanation

- `pivot = arr[high]`: Selects the last element as the pivot.
- `i = low - 1`: Tracks the boundary of elements smaller than or equal to the pivot.
- `j`: Iterates through the array.
- `arr[j] <= pivot`: Checks whether the current element belongs to the left partition.
- `i++`: Updates the smaller-element boundary.
- Swap: Moves the smaller element to the left.
- Final swap: Places the pivot in its correct position.
- `return i + 1`: Returns the final pivot index.

### Step 2: Implement quickSort()

```javascript
function quickSort(arr, low, high) {

    if (low < high) {

        let pivotIndex = partition(arr, low, high);

        // Sort left portion
        quickSort(arr, low, pivotIndex - 1);

        // Sort right portion
        quickSort(arr, pivotIndex + 1, high);
    }

    return arr;
}
```

### Explanation

- `low < high`: Base condition that checks whether more than one element needs sorting.
- `partition()`: Places the pivot in its correct position.
- `quickSort(arr, low, pivotIndex - 1)`: Sorts the left portion.
- `quickSort(arr, pivotIndex + 1, high)`: Sorts the right portion.

### Step 3: Complete Quick Sort Program

```javascript
function partition(arr, low, high) {

    let pivot = arr[high];

    let i = low - 1;

    for (let j = low; j < high; j++) {

        if (arr[j] <= pivot) {

            i++;

            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }

    [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];

    return i + 1;
}

function quickSort(arr, low, high) {

    if (low < high) {

        let pivotIndex = partition(arr, low, high);

        quickSort(arr, low, pivotIndex - 1);

        quickSort(arr, pivotIndex + 1, high);
    }

    return arr;
}

let numbers = [8, 3, 5, 4, 7, 6, 1, 2];

console.log(quickSort(numbers, 0, numbers.length - 1));

// Output: [1, 2, 3, 4, 5, 6, 7, 8]
```

## 7. Understanding Recursion in Quick Sort

Quick Sort uses recursion to sort the left and right partitions.

Consider:

```javascript
let arr = [4, 2, 6, 1, 5];
```

Suppose the last element is selected as the pivot.

The recursive process looks like this:

```text
quickSort([4, 2, 6, 1, 5])

              Pivot = 5

        [4, 2, 1] [5] [6]

       Left        Right

       [4, 2, 1]    [6]

          Pivot = 1

          [1] [2, 4]

                 Pivot = 4

                 [2] [4]

Final:

[1, 2, 4, 5, 6]
```

Each recursive call sorts a smaller partition until the base condition is reached.

## 8. Quick Sort Using a Simple JavaScript Approach

Another way to understand Quick Sort is by creating separate left and right arrays.

This approach is easier for beginners because it makes the partitioning process more visible.

However, it uses additional memory and is not the standard in-place implementation.

### Implementation

```javascript
function quickSort(arr) {

    if (arr.length <= 1) {
        return arr;
    }

    let pivot = arr[arr.length - 1];

    let left = [];
    let right = [];

    for (let i = 0; i < arr.length - 1; i++) {

        if (arr[i] < pivot) {
            left.push(arr[i]);
        } else {
            right.push(arr[i]);
        }
    }

    return [
        ...quickSort(left),
        pivot,
        ...quickSort(right)
    ];
}

console.log(quickSort([8, 3, 5, 4, 7, 6, 1, 2]));

// Output: [1, 2, 3, 4, 5, 6, 7, 8]
```

### Important Difference

| Approach | Characteristics |
|---|---|
| In-place Quick Sort | Uses partitioning and swaps within the original array |
| Simple Quick Sort | Creates separate left and right arrays |

The in-place implementation is generally more memory-efficient.

## 9. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n²) |

### Space Complexity

For the in-place partition implementation:

- Average recursion stack: O(log n)
- Worst-case recursion stack: O(n)

### Explanation

**Best Case: O(n log n)**

The pivot divides the array into approximately equal partitions.

**Average Case: O(n log n)**

Partitions are reasonably balanced on average.

**Worst Case: O(n²)**

The pivot repeatedly creates highly unbalanced partitions, such as one empty partition and another containing all remaining elements.

This can happen when the array is already sorted and the first or last element is repeatedly selected as the pivot.

**Space Complexity**

The standard in-place implementation uses recursion stack memory.

- Average: O(log n)
- Worst: O(n)

The simple implementation using separate arrays requires additional memory for partition arrays.

## 10. Important Characteristics of Quick Sort

| Property | Quick Sort |
|---|---|
| Algorithm Type | Comparison-Based |
| Technique | Divide and Conquer |
| In-place | Yes (Standard Implementation) |
| Stable | No (Standard Implementation) |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n²) |
| Average Auxiliary Space | O(log n) |
| Worst Auxiliary Space | O(n) |

## 11. Merge Sort vs Quick Sort

Both algorithms use the Divide and Conquer technique, but their working mechanisms are different.

| Feature | Merge Sort | Quick Sort |
|---|---|---|
| Technique | Divide and Merge | Partition and Sort |
| Best Time | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n log n) | O(n²) |
| Auxiliary Space | O(n) | O(log n) Average |
| Stable | Yes | No |
| In-place | No (Standard Array Version) | Yes (Standard Version) |

### Key Difference

**Merge Sort:**

Divides the array into halves first and then merges the sorted portions.

**Quick Sort:**

Partitions the array around a pivot and recursively sorts the resulting partitions.

### Which One Is Better?

- Merge Sort provides predictable O(n log n) time complexity.
- Quick Sort often performs very well on arrays in practice.
- Merge Sort requires additional memory for standard array merging.
- Quick Sort can sort in place using partitioning, although recursion still requires stack memory.

The better choice depends on the dataset, memory requirements, and implementation.

## 12. Advantages of Quick Sort

1. Efficient average-case performance.
2. Uses the Divide and Conquer approach.
3. Standard implementation sorts in place.
4. Often performs well with arrays.
5. Does not require a separate merged output array.
6. Useful for understanding partitioning and recursion.

## 13. Disadvantages of Quick Sort

1. Worst-case time complexity is O(n²).
2. Performance depends on pivot selection.
3. Standard Quick Sort is not stable.
4. Highly unbalanced partitions can increase recursion depth.
5. Poor pivot selection can reduce performance.

## 14. Quick Sort Interview Questions

### Q1. What is Quick Sort?

Quick Sort is a comparison-based sorting algorithm that uses Divide and Conquer by selecting a pivot and partitioning elements around it.

### Q2. What is a Pivot?

A pivot is an element selected to divide an array into smaller partitions.

### Q3. What is the best-case time complexity?

O(n log n), when partitions are reasonably balanced.

### Q4. What is the worst-case time complexity?

O(n²), when partitions are highly unbalanced.

### Q5. What is the average-case time complexity?

O(n log n).

### Q6. Is Quick Sort stable?

No. The standard in-place implementation is not stable.

### Q7. Is Quick Sort an in-place algorithm?

Yes. The standard partition-based implementation rearranges elements within the original array.

However, it still uses recursion stack memory.

### Q8. Why is pivot selection important?

Because the pivot determines how the array is divided. Balanced partitions generally provide better performance.

### Q9. What is the purpose of the partition function?

It rearranges elements around the pivot and returns the pivot's final position.

### Q10. Can Quick Sort handle duplicate elements?

Yes. It can sort duplicate elements, although partitioning behavior depends on the implementation.

### Q11. What happens if the pivot is always the smallest element?

The partitions become highly unbalanced, potentially resulting in O(n²) time complexity.

### Q12. What is the difference between Quick Sort and Merge Sort?

Quick Sort partitions the array around a pivot, whereas Merge Sort divides the array into halves and merges the sorted halves.

### Q13. What is the base condition in Quick Sort?

```javascript
if (low < high)
```

It ensures that recursion continues only when a partition contains at least two elements.

### Q14. Which pivot selection strategies can improve Quick Sort?

Random pivot selection and median-of-three selection can help reduce the likelihood of highly unbalanced partitions.

## 15. Practice Problems

Try solving these problems without looking at the implementation.

1. Implement Quick Sort using the last element as the pivot.
2. Implement Quick Sort using the first element as the pivot.
3. Implement Quick Sort using a random pivot.
4. Implement the partition function separately.
5. Sort an array in ascending order.
6. Sort an array in descending order.
7. Sort an array containing duplicate elements.
8. Sort an array containing negative and positive numbers.
9. Count the number of swaps during partitioning.
10. Find the final position of the pivot.
11. Compare Quick Sort and Merge Sort.
12. Explain the worst-case scenario of Quick Sort.

## 16. Key Takeaways

- Quick Sort is a comparison-based sorting algorithm.
- It uses the Divide and Conquer technique.
- It selects an element called a Pivot.
- Partitioning places the pivot in its correct position.
- Smaller elements are moved to the left of the pivot.
- Larger elements are moved to the right of the pivot.
- It recursively sorts the left and right partitions.
- Its average-case time complexity is O(n log n).
- Its worst-case time complexity is O(n²).
- The standard implementation is in-place but not stable.
- Pivot selection plays an important role in performance.

## 17. Quick Revision

| Concept | Answer |
|---|---|
| Algorithm | Quick Sort |
| Technique | Divide and Conquer |
| Main Concept | Pivot and Partition |
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n²) |
| Average Space | O(log n) |
| Worst Space | O(n) |
| Stable | No (Standard Version) |
| In-place | Yes (Standard Version) |
| Main Functions | quickSort() and partition() |

---
