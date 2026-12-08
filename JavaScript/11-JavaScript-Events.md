# **Part 11: Events in JavaScript**

## **1. What are Events in JavaScript?**

An **event** is an action that happens in the browser or is performed by the user.

JavaScript can detect these events and execute code in response.

**Examples:**

- Clicking a button.
- Moving the mouse.
- Pressing a keyboard key.
- Changing an input value.
- Loading a webpage.

Example:

```
<button onclick="alert('Hello Kishan!')">
  Click Me
</button>
```

## **2. Four Ways to Handle Events**

### **1. Inline Event**

Writing JavaScript directly inside an HTML event attribute.

```
<button onclick="alert('Hello Kishan!')">
  Click Me
</button>
```

### **2. Calling a Function**

Calling a JavaScript function when an event occurs.

```
<button onclick="sayHello()">
  Click Me
</button>

<script>
  function sayHello() {
    alert("Hello Kishan!");
  }
</script>
```

### **3. Using the onclick Property**

Assigning a function to an element's `onclick` property.

```
<button id="myButton">Click Me</button>

<script>
  const button = document.getElementById("myButton");

  button.onclick = function () {
    alert("Hello Kishan!");
  };
</script>
```

**Note:** Assigning another function to `onclick` replaces the previous handler.

### **4. Using addEventListener()**

The `addEventListener()` method attaches an event handler to an element.

```
<button id="myButton">Click Me</button>

<script>
  const button = document.getElementById("myButton");

  button.addEventListener("click", function () {
    alert("Hello Kishan!");
  });
</script>
```

**Important:** `addEventListener()` is generally preferred because multiple listeners can be attached to the same event.

## **3. What is an Event Object?**

An event object contains information about an event that has occurred.

JavaScript automatically provides this object to the event handler.

Example:

```
document.addEventListener("click", function (event) {
  console.log(event);
});
```

Here:

- `event` contains information about the click.
- `event.type` returns the event name.
- `event.target` identifies the element where the event originated.

Example:

```
document.addEventListener("click", function (event) {
  console.log(event.type);
  console.log(event.target);
});
```

## **4. Mouse Events in JavaScript**

Mouse events occur when a user interacts with an element using a mouse.

Common mouse events:

| Event       | Description                       |
| ----------- | --------------------------------- |
| `click`     | When an element is clicked        |
| `dblclick`  | When an element is double-clicked |
| `mousedown` | When a mouse button is pressed    |
| `mouseup`   | When a mouse button is released   |
| `mousemove` | When the mouse moves              |
| `mouseover` | When the mouse enters an element  |
| `mouseout`  | When the mouse leaves an element  |

Example:

```
<button id="myButton">Click Me</button>

<script>
  const button = document.getElementById("myButton");

  button.addEventListener("click", function () {
    console.log("Kishan clicked the button!");
  });

  button.addEventListener("dblclick", function () {
    console.log("Double clicked!");
  });
</script>
```

## **5. Keyboard Events in JavaScript**

Keyboard events occur when a user interacts with the keyboard.

Common keyboard events:

| Event      | Description                  |
| ---------- | ---------------------------- |
| `keydown`  | When a key is pressed        |
| `keyup`    | When a key is released       |
| `keypress` | Legacy event; avoid using it |

Example:

```
document.addEventListener("keydown", function (event) {
  console.log("Key:", event.key);
});
```

**Useful Event Object Properties:**

```
document.addEventListener("keydown", function (event) {
  console.log(event.key);
  console.log(event.code);
  console.log(event.shiftKey);
  console.log(event.ctrlKey);
});
```

- `event.key`: Returns the key value.
- `event.code`: Returns the physical key identifier.
- `event.shiftKey`: Checks whether Shift is pressed.
- `event.ctrlKey`: Checks whether Ctrl is pressed.

## **6. Input Events in JavaScript**

Input events occur when users enter or change data in input fields.

Common input-related events:

| Event    | Description                            |
| -------- | -------------------------------------- |
| `input`  | Fires whenever the input value changes |
| `change` | Fires when a value is committed        |
| `focus`  | When an element receives focus         |
| `blur`   | When an element loses focus            |

Example using `input`:

```
<input type="text" id="username" placeholder="Enter your name">

<script>
  const username = document.getElementById("username");

  username.addEventListener("input", function (event) {
    console.log(event.target.value);
  });
</script>
```

Example using `change`:

```
<select id="city">
  <option value="Delhi">Delhi</option>
  <option value="Mumbai">Mumbai</option>
  <option value="Bengaluru">Bengaluru</option>
</select>

<script>
  const city = document.getElementById("city");

  city.addEventListener("change", function (event) {
    console.log(event.target.value);
  });
</script>
```

## **7. Practice Challenges**

**Challenge 1:** Create a button that displays `Hello Kishan!` when clicked.

**Challenge 2:** Display a message when the mouse enters a button.

**Challenge 3:** Print the pressed keyboard key in the console.

**Challenge 4:** Create an input field and display its value whenever Kishan types something.

**Challenge 5:** Create a dropdown and display the selected value.

## **8. Interview Questions**

1. What is an event in JavaScript?
2. What are the four ways to handle events?
3. What is the difference between `onclick` and `addEventListener()`?
4. What is an event object?
5. What is the difference between `event.target` and `event.currentTarget`?
6. What is the difference between `keydown` and `keyup`?
7. What is the difference between `input` and `change`?
8. What are mouse events?
9. Can we attach multiple event listeners to one element?
10. What is the purpose of `event.preventDefault()`?

## **9. Quick Revision**

- An event is an action performed by the user or browser.
- `onclick` handles click events.
- `addEventListener()` attaches event handlers.
- Event objects contain information about events.
- `event.target` identifies the event's originating element.
- Mouse events handle mouse interactions.
- Keyboard events handle keyboard interactions.
- Input events handle changes in form elements.
- `input` fires as the value changes.
- `change` fires when a value is committed.

## **10. Cheat Sheet**

| Method / Event           | Purpose                           |
| ------------------------ | --------------------------------- |
| `onclick`                | Handles click events              |
| `addEventListener()`     | Adds an event listener            |
| `click`                  | Mouse click                       |
| `dblclick`               | Double click                      |
| `mouseover`              | Mouse enters an element           |
| `mouseout`               | Mouse leaves an element           |
| `keydown`                | Keyboard key pressed              |
| `keyup`                  | Keyboard key released             |
| `input`                  | Input value changes               |
| `change`                 | Value is committed                |
| `focus`                  | Element gets focus                |
| `blur`                   | Element loses focus               |
| `event.target`           | Original event target             |
| `event.type`             | Event name                        |
| `event.key`              | Pressed key                       |
| `event.preventDefault()` | Prevents default browser behavior |


