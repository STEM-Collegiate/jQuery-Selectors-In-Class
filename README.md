## The Roles of HTML, CSS, and JavaScript
**HTML** provides the *structure* and *content* of a webpage.
**CSS** defines the *presentation*, including layout, colors, and typography.
**JavaScript** controls the *behavior* and *interactivity* of web pages.
Together, these technologies form the *core foundation* of front-end web development.
HTML creates the elements, CSS styles them, and JavaScript manipulates them dynamically.

---

## The DOM (Document Object Model)
The **DOM** stands for **Document Object Model**.
It is a *programming interface* that represents the structure of an HTML document as a *tree of objects*.
Each element, attribute, and piece of text becomes a *node* within this tree.
The **browser** automatically constructs the DOM when loading a web page.
JavaScript can then *access, traverse, and modify* these nodes to dynamically update the page.
Changes to the DOM are immediately reflected visually in the browser window.

---

## Selecting DOM Elements in JavaScript
DOM elements can be accessed using **vanilla JavaScript selectors**.
The most common methods are **`getElementById()`**, **`getElementsByClassName()`**, and **`querySelector()`**.
These methods return one or more references to HTML elements, allowing direct manipulation.

```html
<p id="demo">Hello World</p>
<p class="example">Sample Text</p>
```

```javascript
const byId = document.getElementById("demo");
const byClass = document.getElementsByClassName("example")[0];
const byQuery = document.querySelector("#demo");
```

---

## Adding Styles to Elements with JavaScript
Styles can be dynamically applied to elements using JavaScript’s **style property**.
This property allows direct modification of individual CSS rules on selected elements.
You can use **camelCase syntax** for CSS properties.

```html
<p id="styled">This text will be styled</p>
```

```javascript
const text = document.getElementById("styled");
text.style.color = "blue";
text.style.fontSize = "20px";
text.style.backgroundColor = "yellow";
```

---

## Organizing Scripts
Scripts can be organized as **internal** or **external**.
*Internal scripts* are written directly inside the **`<script>`** tag within the HTML document.
*External scripts* are stored in separate `.js` files and linked using the **`src`** attribute.
External scripts promote *reusability* and *maintainability* across multiple web pages.

```html
<!-- Internal script -->
<script>
  console.log("This is an internal script");
</script>

<!-- External script -->
<script src="script.js"></script>
```

---

## Using Libraries Through a CDN
A **CDN (Content Delivery Network)** hosts popular libraries for public use.
Developers can include scripts directly from the internet without downloading them.
CDNs improve performance by using distributed servers closer to users.

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
```

---

## Introduction to jQuery
**jQuery** is a JavaScript library that simplifies DOM manipulation and event handling.
It uses **concise syntax** to make code shorter and easier to write.
All jQuery scripts should be wrapped in **`$(document).ready()`** to ensure the page has fully loaded.
The jQuery library must be included **before** any other scripts that depend on it.

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script>
  $(document).ready(function() {
    console.log("Document is ready!");
  });
</script>
```

---

## jQuery Selectors
jQuery selectors work similarly to **CSS selectors**.
They can target elements by **tag**, **class**, or **id**.

```html
<p id="title">Heading</p>
<p class="note">Paragraph 1</p>
<p>Paragraph 2</p>
```

```javascript
$("p")             // Selects all paragraph elements
$(".note")         // Selects elements with class 'note'
$("#title")        // Selects the element with id 'title'
```

---

## Using Variables for Selectors
Repeatedly accessing the same element is inefficient.
Storing jQuery selections in **variables** improves readability and performance.

```html
<div id="menu">Menu Content</div>
```

```javascript
const $menu = $("#menu");
$menu.css("background-color", "lightgray");
$menu.show();
```

---

## jQuery `.html()` Method
The **`.html()`** method retrieves or sets the HTML content of an element.

```html
<div id="content"><p>Old Content</p></div>
```

```javascript
$("#content").html("<h2>New Content Added</h2>");
```

```html
<div id="content"><h2>New Content Added</h2></div>
```

---

## jQuery `.text()` Method
The **`.text()`** method retrieves or sets the textual content of an element.

```html
<p id="note">Original Text</p>
```

```javascript
$("#note").text("Updated Text");
```

```html
<p id="note">Updated Text</p>
```

---

## `.append()` and `.prepend()`
**`.append()`** adds content *inside* an element *after* existing content.
**`.prepend()`** adds content *inside* an element *before* existing content.

```html
<ul id="list"><li>Item 1</li></ul>
```

```javascript
$("#list").append("<li>Item 2</li>");
$("#list").prepend("<li>Item 0</li>");
```

```html
<ul id="list">
  <li>Item 0</li>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

---

## `.after()` and `.before()`
**`.after()`** inserts content *after* an element.
**`.before()`** inserts content *before* an element.

```html
<p id="text">Middle</p>
```

```javascript
$("#text").before("<p>Before</p>");
$("#text").after("<p>After</p>");
```

```html
<p>Before</p>
<p id="text">Middle</p>
<p>After</p>
```

---

## `.remove()`
The **`.remove()`** method completely deletes an element and its children.

```html
<div id="box"><p>Content to remove</p></div>
```

```javascript
$("#box").remove();
```

```html
<!-- Element is removed from the DOM -->
```

---

## `.empty()`
The **`.empty()`** method removes *all child elements* within a selected element.

```html
<div id="container"><p>Remove me</p></div>
```

```javascript
$("#container").empty();
```

```html
<div id="container"></div>
```

---

## `.show()` and `.hide()`
The **`.show()`** and **`.hide()`** methods toggle the visibility of elements.

```html
<p id="msg">Visible Text</p>
```

```javascript
$("#msg").hide();
$("#msg").show();
```

```html
<!-- Text is hidden, then shown again -->
```

---

## `.addClass()` and `.removeClass()`
These methods manage CSS class names dynamically.
**`.addClass()`** adds a class, while **`.removeClass()`** removes it.

```html
<p id="para">Styled text</p>
```

```javascript
$("#para").addClass("highlight");
$("#para").removeClass("highlight");
```

```html
<p id="para" class="">Styled text</p>
```

---

## `.toggleClass()`
The **`.toggleClass()`** method adds a class if it is missing, or removes it if present.

```html
<p id="toggle">Click to Toggle</p>
```

```javascript
$("#toggle").toggleClass("active");
```

```html
<p id="toggle" class="active">Click to Toggle</p>
```

---

## `.css()` — Single Property Syntax
The **`.css()`** method changes individual style properties.

```html
<p id="styledText">Style me</p>
```

```javascript
$("#styledText").css("color", "red");
```

```html
<p id="styledText" style="color: red;">Style me</p>
```

---

## `.css()` — Multiple Property Syntax
Multiple CSS properties can be set using an *object syntax*.

```html
<p id="multiStyle">Multiple Styles</p>
```

```javascript
$("#multiStyle").css({
  "color": "blue",
  "font-size": "20px",
  "background-color": "lightyellow"
});
```

```html
<p id="multiStyle" style="color: blue; font-size: 20px; background-color: lightyellow;">Multiple Styles</p>
```

---

## Re-Cap: Common jQuery Methods
**`.html()`** – Set or get HTML content.
**`.text()`** – Set or get text content.
**`.append()`** – Add inside end.
**`.prepend()`** – Add inside start.
**`.after()`** – Insert after element.
**`.before()`** – Insert before element.
**`.remove()`** – Delete element.
**`.empty()`** – Clear inner content.
**`.show()`** – Display element.
**`.hide()`** – Hide element.
**`.addClass()`** – Add CSS class.
**`.removeClass()`** – Remove CSS class.
**`.toggleClass()`** – Toggle CSS class.
**`.css()`** – Modify CSS styles.
