# **Part 09: Date and Time in JavaScript**

## **1. What is the Date Object?**

JavaScript provides the `Date` object to work with dates and time.

It can be used to:

- Get the current date and time.
- Create a specific date.
- Get individual date and time values.
- Update date and time values.

JavaScript internally stores dates as milliseconds since **January 1, 1970 (UTC)**. This starting point is called the Unix epoch.

## **2. Creating Date Objects**

There are four common ways to create a Date object.

### **1. Current Date and Time**

```
const currentDate = new Date();

console.log(currentDate);
console.log(currentDate.toLocaleString());
console.log(currentDate.toString());
```

### **2. Using Year, Month and Day**

```
const date = new Date(2026, 11, 8);

console.log(date);
```

**Important:** JavaScript months start from `0`.

| Month    | Value |
| -------- | ----- |
| January  | 0     |
| February | 1     |
| March    | 2     |
| ...      | ...   |
| December | 11    |

You can provide up to seven values:

```
new Date(year, month, day, hours, minutes, seconds, milliseconds);
```

### **3. Using a Date String**

```
const date = new Date("October 13, 2026 11:13:00");

console.log(date);
```

For predictable date parsing, prefer ISO date strings:

```
const date = new Date("2026-12-08T10:30:00Z");
```

### **4. Using Milliseconds**

```
const date = new Date(0);

console.log(date);
```

`new Date(0)` represents the Unix epoch.

```
const date = new Date(86400000);

console.log(date);
```

There are 86,400,000 milliseconds in one day.

## **3.&#x20;**`Date.now()`

Returns the current timestamp in milliseconds since January 1, 1970 UTC.

```
const timestamp = Date.now();

console.log(timestamp);
```

Useful for measuring elapsed time:

```
const startTime = Date.now();

// Perform some task

const endTime = Date.now();

console.log(`Time taken: ${endTime - startTime} ms`);
```

## **4. Date Methods**

Create a Date object:

```
const currentDate = new Date();
```

### **Get Date Values**

| Method          | Purpose                         |
| --------------- | ------------------------------- |
| `getFullYear()` | Returns the year                |
| `getMonth()`    | Returns month (0–11)            |
| `getDate()`     | Returns day of the month (1–31) |
| `getDay()`      | Returns weekday (0–6)           |

Example:

```
console.log(currentDate.getFullYear());
console.log(currentDate.getMonth());
console.log(currentDate.getDate());
console.log(currentDate.getDay());
```

**Important:** `getDay()` returns the weekday, not the day of the month.

- Sunday = `0`
- Monday = `1`
- Saturday = `6`

### **Set Date Values**

| Method          | Purpose                   |
| --------------- | ------------------------- |
| `setFullYear()` | Sets the year             |
| `setMonth()`    | Sets the month            |
| `setDate()`     | Sets the day of the month |

Example:

```
const date = new Date();

date.setFullYear(2026);
date.setMonth(10); // November
date.setDate(5);

console.log(date);
```

You can also set the year, month and day together:

```
date.setFullYear(2026, 10, 5);
```

## **5. Time Methods**

### **Get Time Values**

| Method              | Purpose                           |
| ------------------- | --------------------------------- |
| `getTime()`         | Returns timestamp in milliseconds |
| `getHours()`        | Returns hours (0–23)              |
| `getMinutes()`      | Returns minutes (0–59)            |
| `getSeconds()`      | Returns seconds (0–59)            |
| `getMilliseconds()` | Returns milliseconds (0–999)      |

Example:

```
const currentTime = new Date();

console.log(currentTime.getTime());
console.log(currentTime.getHours());
console.log(currentTime.getMinutes());
console.log(currentTime.getSeconds());
console.log(currentTime.getMilliseconds());
```

### **Set Time Values**

| Method              | Purpose                        |
| ------------------- | ------------------------------ |
| `setTime()`         | Sets timestamp in milliseconds |
| `setHours()`        | Sets hours                     |
| `setMinutes()`      | Sets minutes                   |
| `setSeconds()`      | Sets seconds                   |
| `setMilliseconds()` | Sets milliseconds              |

Example:

```
const time = new Date();

time.setHours(5);
time.setMinutes(30);
time.setSeconds(0);

console.log(time);
```

## **6. Formatting Date and Time**

JavaScript provides useful methods for displaying dates.

### `toLocaleDateString()`

Returns a date in a locale-specific format.

```
const date = new Date();

console.log(date.toLocaleDateString());
```

### `toLocaleTimeString()`

Returns a time in a locale-specific format.

```
console.log(date.toLocaleTimeString());
```

### `toLocaleString()`

Returns both date and time.

```
console.log(date.toLocaleString());
```

## **7. Important Differences**

| Method       | Returns                    |
| ------------ | -------------------------- |
| `new Date()` | Date object                |
| `Date.now()` | Current timestamp          |
| `getTime()`  | Timestamp of a Date object |
| `getMonth()` | Month from 0 to 11         |
| `getDate()`  | Day of the month           |
| `getDay()`   | Day of the week            |

## **8. Practice Challenges**

**Challenge 1:** Print the current date and time.

**Challenge 2:** Print the current year, month and day.

**Challenge 3:** Create a Date object for your birthday.

**Challenge 4:** Print the current time in hours, minutes and seconds.

**Challenge 5:** Calculate how many milliseconds a task takes using `Date.now()`.

## **9. Interview Questions**

1. What is the JavaScript Date object?
2. What is the Unix epoch?
3. Why does JavaScript month indexing start from `0`?
4. What is the difference between `getDate()` and `getDay()`?
5. What is the difference between `Date.now()` and `getTime()`?
6. What does `new Date(0)` return?
7. What is the difference between `toLocaleDateString()` and `toLocaleTimeString()`?

## **10. Quick Revision**

- `new Date()` creates a Date object.
- `Date.now()` returns the current timestamp.
- JavaScript stores date values in milliseconds.
- January = `0`, December = `11`.
- `getDate()` returns the day of the month.
- `getDay()` returns the weekday.
- `setFullYear()`, `setMonth()` and `setDate()` update date values.
- `toLocaleString()` formats date and time for the user's locale.

