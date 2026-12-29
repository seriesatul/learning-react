# ⚡ JavaScript Basics

JavaScript was initially created to **"make web pages alive."**

* 📜 Programs written in JavaScript are called **scripts**.
* 🏷️ It was originally named **LiveScript** before being renamed to JavaScript.
* 🌐 Scripts can be written directly inside HTML and execute automatically as the page loads.

---

## ⚙️ How JavaScript Runs (JS Engines)

JavaScript runs inside an environment that has a **JavaScript Virtual Machine** (commonly called a **JavaScript Engine**). Different browsers use different engines with their own codenames:

| Engine Codename | Used In |
| :--- | :--- |
| **V8** | Chrome, Opera, Edge |
| **SpiderMonkey** | Firefox |
| **JavaScriptCore** *(also Nitro / SquirrelFish)* | Safari |
| **Chakra** | Internet Explorer *(Legacy)* |

> [!NOTE]
> JavaScript's capabilities depend heavily on **where** it runs. While it started in browsers, environments like **Node.js** allow JavaScript to run on servers—giving it the power to read/write files, handle arbitrary network requests, and more.

---

## 🌐 What Can In-Browser JavaScript Do?

Modern JavaScript is designed as a **"safe"** programming language. Because it was built for web browsers, it does not give low-level access to your computer's memory or CPU.

Instead, **in-browser JavaScript** focuses on webpage manipulation, user interaction, and talking to web servers:

* ✅ **Modify Page Content:** Add new HTML, change existing text, and update CSS styles dynamically.
* ✅ **React to Users:** Run code when a user clicks a mouse, moves the pointer, or presses keys.
* ✅ **Network Requests:** Send requests to remote servers, and download or upload files in the background (using technologies like **AJAX** and **COMET**).
* ✅ **Interact & Notify:** Show messages, ask questions to visitors, and get/set **cookies**.
* ✅ **Store Data Locally:** Remember user data on the client side using **Local Storage**.

---

## 🚫 What *Can't* In-Browser JavaScript Do?

To protect your privacy and security, browsers put strict limits on what JavaScript is allowed to touch:

* ❌ **No Direct File or OS Access:** JavaScript cannot arbitrarily read, write, or delete files on your hard drive, nor can it directly access Operating System (OS) functions.
* ❌ **No Sneaky Hardware Access:** Accessing devices like your **camera or microphone** requires your explicit permission first. A webpage cannot secretly turn on your webcam and spy on you.
* ❌ **No Cross-Tab Spying (Same-Origin Policy):** JavaScript running on one page cannot read data from another tab or window if they come from different sites (different **domain, protocol, or port**).
  * *Workaround:* Both pages must explicitly agree to share data and include special JavaScript code to handle the exchange.
* ❌ **Restricted Cross-Site Network Requests:** While JS can easily talk to the server the current page came from, receiving data from *other* websites is heavily restricted.
  * *Workaround:* The remote server must explicitly allow it using special **HTTP headers** (known as CORS).

> [!IMPORTANT]
> The rule preventing one website from reading data from another website is called the **Same-Origin Policy**. It is one of the most important security features in web browsers.

---

## 🌟 Why is JavaScript Unique?

At least three great things make JavaScript stand out from other languages:

1. **Full Integration:** Seamless integration with **HTML** and **CSS**.
2. **Simplicity:** Simple things are done simply.
3. **Universal Support:** Supported by all major browsers and **enabled by default**.

---

## 🔄 Languages "Over" JavaScript (Transpilation)

JavaScript's syntax doesn't fit every developer's preferences or project requirements. Because of this, many new languages have been created that **transpile (convert)** into JavaScript before running in the browser.

```mermaid
flowchart LR
    A["Other Languages\n(TypeScript, Kotlin, Dart, etc.)"] -->|Transpiler| B["Plain JavaScript"]
    B -->|Runs in| C["Browser / Node.js"]
```

Modern build tools make this conversion fast and automatic "under the hood."

### Popular Transpiled Languages

| Language | Main Purpose / Feature | Created By / Best For |
| :--- | :--- | :--- |
| **TypeScript** | Adds **strict data typing** to simplify building and maintaining large, complex systems. | Microsoft |
| **Flow** | Also adds data typing, using a different approach than TypeScript. | Facebook (Meta) |
| **CoffeeScript** | Provides "syntactic sugar" (shorter, cleaner syntax) over JS. | Popular with Ruby developers |
| **Dart** | A standalone language with its own engine (used for mobile apps like Flutter) that can also transpile to JS. | Google |
| **Brython** | Allows developers to write browser apps in pure **Python** instead of JS. | Python developers |
| **Kotlin** | A modern, concise, and safe language that can target both the browser and Node.js. | JetBrains |

> [!TIP]
> Even if you choose to write code in one of these transpiled languages, **you should still learn JavaScript** so you truly understand how your code works when it runs!
