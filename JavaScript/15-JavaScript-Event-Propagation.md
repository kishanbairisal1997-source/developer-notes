# **Part 15: Event Propagation in JavaScript**

## **1. What is Event Propagation?**

Event propagation describes how an event travels through the DOM when an event occurs on an element.

For example, when Kishan clicks a button inside a `div`, the click event can travel through both elements.

There are two main phases:

1. Event Capturing
2. Event Bubbling

## **2. Event Bubbling**

In event bubbling, the event starts from the target element and moves upward to its parent elements.

**Direction:** Child → Parent → Grandparent

```
<div id="parent">
  <button id="child">Click Me</button>
</div>

<script>
  document.getElementById("parent").addEventListener("click", () => {
    console.log("Parent clicked");
  });

  document.getElementById("child").addEventListener("click", () => {
    console.log("Child clicked");
  });
</script>
```

**Output when button is clicked:**

```
Child clicked
Parent clicked
```

## **3. Event Capturing**

In event capturing, the event starts from the outermost element and moves downward toward the target element.

**Direction:** Grandparent → Parent → Child

To enable capturing, pass `true` as the third argument of `addEventListener()`.

```
document.getElementById("parent").addEventListener(
  "click",
  () => {
    console.log("Parent clicked");
  },
  true
);

document.getElementById("child").addEventListener(
  "click",
  () => {
    console.log("Child clicked");
  },
  true
);
```

**Output when button is clicked:**

```
Parent clicked
Child clicked
```

## **4. Event Bubbling vs Capturing**

| Event Bubbling            | Event Capturing          |
| ------------------------- | ------------------------ |
| Child to parent           | Parent to child          |
| Default behavior          | Must be enabled          |
| Third argument is `false` | Third argument is `true` |

## **5. stopPropagation()**

`stopPropagation()` stops an event from moving further through the DOM.

```
document.getElementById("parent").addEventListener("click", () => {
  console.log("Parent clicked");
});

document.getElementById("child").addEventListener("click", (event) => {
  console.log("Child clicked");

  event.stopPropagation();
});
```

**Output:**

```
Child clicked
```

The parent event handler will not execute because propagation was stopped.

## **6. Practice Challenge**

Create the following structure:

- One parent `div`.
- One child `div`.
- One button inside the child.
- Add click events to all three elements.
- Test bubbling and capturing.
- Use `stopPropagation()` and observe the output.

## **7. Interview Questions**

**Q1. What is event propagation?**

Event propagation is the process through which an event travels through DOM elements.

**Q2. What are the two phases of event propagation?**

- Capturing
- Bubbling

**Q3. What is event bubbling?**

An event moves from the target element toward its parent elements.

**Q4. What is event capturing?**

An event moves from the outer parent elements toward the target element.

**Q5. How can we stop event propagation?**

Using `event.stopPropagation()`.

## **8. Quick Revision**

- Event propagation describes how events travel through the DOM.
- Bubbling: Child → Parent.
- Capturing: Parent → Child.
- `addEventListener()` uses bubbling by default.
- Pass `true` to enable capturing.
- `stopPropagation()` stops further propagation.

## **9. Cheat Sheet**

| Concept                 | Syntax                                      |
| ----------------------- | ------------------------------------------- |
| Event Bubbling          | `addEventListener("click", callback)`       |
| Event Capturing         | `addEventListener("click", callback, true)` |
| Stop Propagation        | `event.stopPropagation()`                   |
| Event Target            | `event.target`                              |
| Current Handler Element | `event.currentTarget`                       |

**Remember:** Bubbling goes upward, while capturing goes downward.

