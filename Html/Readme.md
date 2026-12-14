# HTML Notes – From Basics to SEO

## Chapter 01 – Introduction to HTML, CSS, and JavaScript

### 1. HTML (HyperText Markup Language)
**Definition** : HTML is the standard markup language used for creating web pages.

**Purpose** : It describes the structure of a web page by defining elements such as-
   * Headings 
   * Paragraphs 
   * Links
   * Images

### 2. CSS (Cascading Style Sheets)
**Definition**: CSS is a stylesheet language that describes how HTML elements are displayed on screens, paper, or other media.

**Purpose**: CSS allows you to control the visual presentation of web pages, including-
   * Colors
   * Fonts
   * Text sizes
   * Layout and spacing

### 3. JavaScript
**Definition**: JavaScript is a programming language that adds interactivity and behavior to web pages.

**Purpose**: It enhances user experience by transforming static pages into interactive ones, enabling features such as-
    * Dynamic content updates
    * User interaction responses
    * Real-time changes without refreshing the page

### 4. Simple Analogy

| Technology | Human Body |
|---|---|
| HTML | Skeleton |
| CSS | Face, hair, and muscles |
| JavaScript | Brain and nervous system |

**Remember:**
- HTML = Structure
- CSS = Styling
- JavaScript = Functionality

### 5. Installing VS Code
VS Code is a free code editor developed by Microsoft.

**Benefits:**
- Lightweight
- Free and open source
- Supports multiple languages
- Provides extensions and syntax highlighting

---

## Chapter 02 – Creating Our First HTML Page

### 1. index.html
- `index.html` is commonly used as the default homepage of a website.
- HTML files can use `.html` or `.htm` extensions.

### 2. Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>My first paragraph.</p>
</body>
</html>
```

### 3. Important HTML Tags

| Tag | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares HTML5 document |
| `<html>` | Root element |
| `<head>` | Contains metadata |
| `<title>` | Defines browser tab title |
| `<body>` | Contains visible content |
| `<h1>` | Main heading |
| `<p>` | Paragraph |

### 4. HTML Elements
An HTML element generally consists of an opening tag, content, and closing tag.

```html
<p>Hello Kishan</p>
```

- `<p>` = Opening tag
- `Hello Kishan` = Content
- `</p>` = Closing tag

### 5. Parent and Child Elements
- `<html>` is the parent of `<head>` and `<body>`.
- `<head>` and `<body>` are children of `<html>`.

### 6. HTML Comments

Comments are not displayed on the webpage.

```html
<!-- This is an HTML comment -->
```

### 7. Important Notes
- HTML is case-insensitive for tag names.
- Use lowercase tags as a best practice.
- Empty elements do not require closing tags.
- Examples: `<br>`, `<hr>`, and `<img>`.
- Use browser Inspect or View Page Source to check HTML code.

**Rendering Process:**

`HTML Document → Browser → Rendered Webpage`

---

## Chapter 03 – Basic HTML Tags and Attributes

### 1. HTML Attributes
Attributes provide additional information about HTML elements.

```html
<a href="https://google.com">Google</a>
```

- `href` is an attribute.
- Attributes are written inside opening tags.
- Use single or double quotes for attribute values.

### 2. Heading Tags

HTML provides six heading levels.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

**Note:** Use headings to organize content, not just to make text bold or large.

### 3. Paragraph Tag

Used to create paragraphs.

```html
<p>This is a paragraph.</p>
```

### 4. Anchor Tag

Used to create hyperlinks.

```html
<a href="https://google.com">Visit Google</a>
```

### 5. Image Tag

Used to display images.

```html
<img src="image.jpg" alt="Sample Image">
```

- `src` = Image path
- `alt` = Alternative text
- `width` = Image width
- `height` = Image height

### 6. Bold, Italic, and Underline

```html
<b>Bold Text</b>
<i>Italic Text</i>
<u>Underlined Text</u>
```

### 7. Line Break Tag

`<br>` is used to move content to the next line.

```html
Hello<br>Kishan
```

### 8. Small Tag

Used to display smaller text.

```html
<small>Small Text</small>
```

**Note:** `<big>` is obsolete in HTML5. Use CSS for text sizing.

### 9. Horizontal Rule

`<hr>` creates a thematic break between content.

```html
<p>HTML Introduction</p>
<hr>
<p>CSS Introduction</p>
```

### 10. Subscript and Superscript

```html
H<sub>2</sub>O
```
Output: H₂O

```html
2<sup>3</sup>
```
Output: 2³

### 11. Pre Tag

`<pre>` displays text while preserving spaces and line breaks.

```html
<pre>
Hello
    Welcome to
        HTML
</pre>
```

---

## Chapter 04 – Creating a Page Layout

### 1. Semantic HTML

Semantic HTML means using tags according to their purpose.

**Benefits:**
- Better code structure
- Better accessibility
- Easier maintenance
- Helps search engines understand content

### 2. Important Semantic Tags

| Tag | Purpose |
|---|---|
| `<header>` | Header section |
| `<nav>` | Navigation links |
| `<main>` | Main content |
| `<section>` | Content section |
| `<article>` | Independent content |
| `<aside>` | Related side content |
| `<footer>` | Footer section |

### 3. Basic Website Layout

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <section>
        <h2>About Us</h2>
    </section>

    <article>
        <p>Website content.</p>
    </article>

    <aside>
        Related content
    </aside>
</main>

<footer>
    Copyright 2026
</footer>
```

### 4. Anchor Tag Target Attribute

Open a link in the same tab:

```html
<a href="/contact">Contact</a>
```

Open a link in a new tab:

```html
<a href="/contact" target="_blank" rel="noopener">Contact</a>
```

### 5. Relative and Absolute Paths

**Absolute URL:**

```html
<a href="https://google.com">Google</a>
```

**Relative Path:**

```html
<a href="about.html">About</a>
```

**Image Path:**

```html
<img src="images/logo.png" alt="Logo">
```

### 6. Div Tag

- `<div>` is a block-level container.
- Used to group multiple HTML elements.
- Occupies available parent width by default.

```html
<div>
    <h2>About Me</h2>
    <p>My name is Kishan.</p>
</div>
```

### 7. Span Tag

- `<span>` is an inline container.
- Used to style specific text.
- Takes only the required content width by default.

```html
<p>Hello <span style="color: blue;">Kishan</span></p>
```

### 8. Difference Between Div and Span

| Div | Span |
|---|---|
| Block-level element | Inline element |
| Starts on a new line | Does not normally start on a new line |
| Takes available width | Takes required width |
| Groups larger content | Groups inline content |

---

## Chapter 05 – Lists, Tables, and Forms

### 1. HTML Lists

Lists are used to display related items.

There are three types:

1. Unordered List
2. Ordered List
3. Description List

### 2. Unordered List

`<ul>` displays items with bullets.

```html
<ul>
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
</ul>
```

### 3. Ordered List

`<ol>` displays items in an ordered sequence.

```html
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

### 4. Description List

- `<dl>` = Description list
- `<dt>` = Description term
- `<dd>` = Description

```html
<dl>
    <dt>HTML</dt>
    <dd>Used to structure webpages.</dd>
</dl>
```

### 5. HTML Tables

Tables are used to display data in rows and columns.

**Important Tags:**

| Tag | Purpose |
|---|---|
| `<table>` | Creates a table |
| `<tr>` | Creates a row |
| `<th>` | Creates a header cell |
| `<td>` | Creates a data cell |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups body rows |
| `<tfoot>` | Groups footer rows |

**Example:**

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>Kishan</td>
        <td>29</td>
    </tr>
</table>
```

### 6. Colspan and Rowspan

- `colspan` = Merges columns horizontally.
- `rowspan` = Merges rows vertically.

```html
<td colspan="2">Merged Columns</td>
```

```html
<td rowspan="2">Merged Rows</td>
```

### 7. HTML Forms

Forms are used to collect user information.

Examples:
- Login form
- Registration form
- Contact form
- Feedback form

**Example:**

```html
<form action="/submit" method="POST">

    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

    <button type="submit">Submit</button>

</form>
```

### 8. Common Input Types

| Input Type | Purpose |
|---|---|
| `text` | Text input |
| `password` | Password input |
| `email` | Email input |
| `number` | Number input |
| `radio` | Single selection |
| `checkbox` | Multiple selection |
| `date` | Date selection |
| `file` | File upload |
| `submit` | Submit button |
| `tel` | Phone number |
| `url` | URL input |

### 9. Important Form Attributes

| Attribute | Purpose |
|---|---|
| `action` | Form submission URL |
| `method` | GET or POST |
| `name` | Identifies submitted data |
| `required` | Makes field mandatory |
| `placeholder` | Displays hint text |
| `value` | Sets input value |
| `disabled` | Disables input |
| `readonly` | Prevents user editing |

### 10. Radio Buttons

Used to select one option from a group.

```html
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
```

### 11. Checkboxes

Used to select multiple options.

```html
<input type="checkbox" name="skill" value="HTML"> HTML
<input type="checkbox" name="skill" value="CSS"> CSS
```

### 12. Dropdown

`<select>` creates a dropdown, and `<option>` defines its choices.

```html
<select name="city">
    <option value="bangalore">Bangalore</option>
    <option value="delhi">Delhi</option>
</select>
```

### 13. Textarea

Used to accept multi-line text.

```html
<textarea rows="5" cols="30"></textarea>
```

---

## Chapter 06 – SEO (Search Engine Optimization)

### 1. What is SEO?

SEO stands for Search Engine Optimization.

It helps improve website visibility in search engine results.

**Benefits:**
- Improves website visibility.
- Increases organic traffic.
- Helps search engines understand content.
- Improves user experience.

### 2. Types of SEO

**On-Page SEO:**
- Optimizing webpage content and HTML structure.
- Title, meta description, headings, images, and links.

**Off-Page SEO:**
- Activities outside the website.
- Backlinks, brand mentions, and social sharing.

### 3. Important HTML SEO Techniques

**1. Title Tag**

Defines the webpage title.

```html
<title>Learn HTML Basics</title>
```

**2. Meta Description**

Provides a short webpage description.

```html
<meta name="description" content="Learn HTML and web development basics.">
```

**3. Clean URL**

Use readable and meaningful URLs.

```text
https://example.com/html-basics
```

**4. Meta Keywords**

Historically used to define webpage keywords.

```html
<meta name="keywords" content="HTML, CSS, JavaScript">
```

Note: Google does not use this tag for ranking.

**5. Meta Author**

Defines the webpage author.

```html
<meta name="author" content="Kishan">
```

**6. Favicon**

Adds a small website icon.

```html
<link rel="icon" href="favicon.ico">
```

**7. Image Alt Attribute**

Helps screen readers and search engines understand images.

```html
<img src="logo.png" alt="Company Logo">
```

**8. Image Optimization**

- Compress images.
- Use WebP or AVIF formats where appropriate.
- Avoid unnecessarily large images.
- Use lazy loading for suitable images.

**9. Remove Unused Resources**

- Remove unused CSS and JavaScript.
- Minify HTML, CSS, and JavaScript.
- Compress resources.
- Improve page loading speed.

**10. Use Semantic HTML**

Use meaningful tags such as:

```html
<header>
<nav>
<main>
<section>
<article>
<footer>
```

---

## Quick Revision

| Concept | Meaning |
|---|---|
| HTML | Structure |
| CSS | Styling |
| JavaScript | Functionality |
| `<a>` | Link |
| `<img>` | Image |
| `<div>` | Block container |
| `<span>` | Inline container |
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |
| `<table>` | Table |
| `<form>` | Form |
| `<input>` | Input field |
| `<header>` | Header |
| `<footer>` | Footer |
| SEO | Search Engine Optimization |

---

