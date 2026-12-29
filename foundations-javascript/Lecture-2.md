# 🚀 Lecture 2: Hello World, Code Structure & Strict Mode

Now that we know what JavaScript is and where it runs, let's write and execute our first code, understand how JS code is structured, and learn how to turn on modern JavaScript features.

---

## 🛠️ Where to Practice & Run JavaScript

Before writing files, the fastest way to test JavaScript is right inside your browser's **Developer Console**.

### 1. The Developer Console
Every modern browser has built-in Developer Tools where you can type JS commands, test logic, and see error messages.

| Browser / OS | Shortcut to Open Console |
| :--- | :--- |
| **Chrome / Edge / Brave** *(Windows/Linux)* | `F12` or `Ctrl + Shift + J` |
| **Chrome / Edge / Brave** *(Mac)* | `Cmd + Option + J` |
| **Firefox** *(Windows/Linux)* | `Ctrl + Shift + K` |
| **Firefox** *(Mac)* | `Cmd + Option + K` |
| **Safari** *(Mac)* | Enable Developer menu in Settings → `Cmd + Option + C` |

> [!TIP]
> Inside the console, press `Enter` to run your code. If you want to write multiple lines without running them immediately, press `Shift + Enter` to add a new line!

---

## 👋 "Hello, World!" — Adding JS to HTML

You can add JavaScript to a webpage using the `<script>` tag in two ways:

### Method 1: Internal Script (Inside HTML)
JavaScript code can be written directly inside `<script>` tags anywhere in an HTML document:

```html
<!DOCTYPE html>
<html>
<body>
  <p>Before the script...</p>

  <script>
    alert("Hello, world!");
  </script>

  <p>...After the script.</p>
</body>
</html>
```

### Method 2: External Script (Separate `.js` File)
For real projects, keeping JavaScript in separate `.js` files makes your code cleaner, reusable, and cached by the browser (which makes pages load faster).

```html
<!-- Link to a file in the same folder -->
<script src="app.js"></script>

<!-- Or link to an external URL -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.21/lodash.min.js"></script>
```

```mermaid
flowchart LR
    A["index.html"] -->|"&lt;script src='app.js'&gt;"| B["Browser fetches app.js"]
    B --> C["JS Engine executes code"]
```

> [!WARNING]
> **One Tag, One Job!**
> If a `<script>` tag has a `src` attribute, anything written *inside* that tag is completely ignored.
>
> ```html
> <!-- ❌ This alert will NOT run -->
> <script src="app.js">
>   alert("Ignored!");
> </script>
> ```
> To run both, split them into two separate `<script>` tags.

> [!NOTE]
> In older HTML tutorials, you might see `<script type="text/javascript">`. In modern HTML5, the `type` attribute is **no longer required**—JavaScript is the default!

---

## 🧱 Code Structure

Understanding how JavaScript reads your code prevents frustrating bugs early on.

### 1. Statements
**Statements** are syntax constructs and commands that perform actions (like `alert('Hello');`). You can write multiple statements in your code:

```javascript
alert("Hello");
alert("World");
```

### 2. Semicolons (`;`) & Automatic Semicolon Insertion (ASI)
In most cases, a line break is treated as a semicolon by JavaScript. This feature is called **Automatic Semicolon Insertion (ASI)**.

```javascript
// Works fine without semicolons
alert("Hello")
alert("World")
```

However, **JavaScript does not always guess correctly!** When a line starts with `[` or `(`, JavaScript may merge it with the previous line and cause an error:

```javascript
// ❌ ERROR: JS reads this as: alert("Hello")[1, 2].forEach(alert)
alert("Hello")
[1, 2].forEach(alert);
```

> [!TIP]
> **Best Practice:** Always put semicolons at the end of your statements—even when they are on separate lines. It avoids unexpected bugs and is standard in most style guides.

### 3. Comments
Comments explain *why* code is written a certain way. The JavaScript engine completely ignores them when running your program.

* **Single-line comments** start with `//`:
  ```javascript
  // This is a single-line comment
  alert("Hello"); // Inline comment after code
  ```
* **Multi-line comments** start with `/*` and end with `*/`:
  ```javascript
  /* This is a multi-line comment.
     It can span across multiple lines! */
  alert("World");
  ```

> [!CAUTION]
> **Nested comments are NOT allowed!** Putting `/* ... */` inside another `/* ... */` will cause a syntax error:
> ```javascript
> /*
>   /* Nested comment -> Syntax Error! */
> */
> ```

---

## 🛡️ The Modern Mode: `"use strict"`

For a long time, JavaScript evolved without breaking older websites—new features were added, but old quirks stayed.

In **2009**, **ECMAScript 5 (ES5)** updated the language and fixed several design flaws. To keep older code from breaking, these strict improvements are **off by default**. You turn them on using the `"use strict"` directive.

```javascript
"use strict";

// Everything below runs in the modern, strict way!
alert("Running in strict mode!");
```

### Key Rules for `"use strict"`
1. **Must be at the very top:** For it to apply to the entire file, `"use strict";` must be the first line (only comments can appear above it).
2. **Function-level:** You can also put it at the top of a specific function to apply strict mode only to that function.
3. **No going back:** Once strict mode is enabled, there is no `"no use strict"` command to turn it off.

> [!IMPORTANT]
> **Do you always need to write `"use strict"` today?**
> Modern JavaScript supports **Classes** and **Modules** (`import` / `export`), which enable strict mode **automatically**. So if you use modern modules or frameworks (React, Vue, Node ES Modules), you don't need to type it manually—but you will still see it in many scripts and interviews!

---

## 📚 Official Manuals & Specifications

When you want to verify how a JavaScript feature works, avoid random blogs and check the standard references:

| Resource | What It Is | Best For |
| :--- | :--- | :--- |
| **[ECMA-262 Specification](https://tc39.es/ecma262/)** | The official rulebook of JavaScript (**ECMAScript**). | Deep, technical definitions of how JS works under the hood. |
| **[MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)** | Mozilla Developer Network's documentation. | Day-to-day learning, clear examples, and browser compatibility tables. |
| **[Can I Use](https://caniuse.com/)** | Browser support checker. | Checking if a specific JS/CSS feature works in Safari, Chrome, Firefox, etc. |
