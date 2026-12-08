## 1. How Does JavaScript Execute Code?

At its core, JavaScript is **single-threaded** and **interpreted** (specifically, Just-In-Time compiled by modern engines like Google's V8). "Single-threaded" means it has only one main lane of execution—it can only do one thing at a exact moment in time.

To execute code, the JavaScript engine relies on two primary components:

1. **The Memory Heap:** An unstructured region of memory where objects, variables, and functions are allocated and stored. Think of this as a giant warehouse where data is kept until it is no longer needed (at which point a "Garbage Collector" cleans it up).
2. **The Call Stack:** A data structure that operates on a **LIFO (Last-In, First-Out)** principle. It keeps track of where the program is in its execution.

### The Execution Lifecycle
When a script runs, the engine creates a **Global Execution Context** and pushes it onto the bottom of the Call Stack. 
* Every time a function is invoked, a new **Function Execution Context** is created and pushed onto the top of the stack.
* The engine executes whatever is at the very top of the stack.
* Once a function finishes returning a value, it is popped off the stack, and control returns to the function below it.

> **Human Analogy:** Imagine a single chef in a kitchen (the single thread) working through a stack of order tickets (the Call Stack). If a new urgent sub-task arrives, the chef places the new ticket on top of the current one, finishes it, throws it away, and resumes the previous ticket.

---

## 2. What is the Difference Between Synchronous and Asynchronous JavaScript?

Understanding the difference between synchronous and asynchronous execution comes down to how tasks block—or do not block—the Call Stack.

### Synchronous JavaScript (Blocking)
In synchronous execution, code is read and executed sequentially, line by line. Each operation must completely finish before the next line of code can begin. 

* **The Problem:** If a synchronous operation takes a long time (e.g., downloading a large file or querying a database), the Call Stack is completely occupied. Because the browser uses the same main thread to render UI updates and handle user clicks, the entire webpage freezes until the task finishes.

### Asynchronous JavaScript (Non-Blocking)
In asynchronous execution, long-running tasks are initiated and then offloaded away from the main Call Stack. JavaScript immediately moves on to execute the next lines of code without waiting for the heavy task to finish. Once the background task completes, its result is brought back to the Call Stack to be processed.

| Feature | Synchronous Execution | Asynchronous Execution |
| :--- | :--- | :--- |
| **Execution Flow** | Sequential (one after another) | Concurrent / Non-blocking |
| **Call Stack Behavior** | Blocks the stack until finished | Offloads heavy work; keeps stack free |
| **User Experience** | Can cause UI freezes ("Page Unresponsive") | Smooth, responsive UI during background tasks |
| **Typical Use Cases** | Basic math, variable assignments, DOM manipulation | Network requests (`fetch`), timers, file reading |

> **Human Analogy:** **Synchronous** is calling a restaurant, placing an order, and staying on hold on the phone until the food is cooked and delivered. **Asynchronous** is placing the order, hanging up to watch a movie, and answering the door only when the delivery driver rings the doorbell.

---

## 3. What Are the Different Ways to Make Code Asynchronous?

JavaScript itself does not natively contain asynchronous hardware capabilities; rather, it provides syntactic patterns that allow developers to coordinate asynchronous tasks handled by the host environment (like a browser or Node.js). Historically, this has evolved through three major paradigms:

### 3.1. Callbacks (The Traditional Approach)
A callback is simply a function passed as an argument into another function, intended to be executed *after* an asynchronous operation completes.
```javascript
console.log("1. Start");

setTimeout(() => {
    console.log("2. Inside timer callback");
}, 2000);

console.log("3. End");
// Output: 1. Start -> 3. End -> (2 seconds later) -> 2. Inside timer callback
```
*Limitation:* Nesting multiple dependent callbacks leads to deeply indented, hard-to-read code known as **"Callback Hell."**

### 3.2. Promises (ES6 / ES2015)
A `Promise` is an object representing the eventual completion (or failure) of an asynchronous operation. It acts as a placeholder for a future value and exists in one of three states: **Pending**, **Fulfilled**, or **Rejected**. Promises allow developers to chain operations cleanly using `.then()` and `.catch()`.
```javascript
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log("Data received:", data))
    .catch(error => console.error("Error occurred:", error));
```

### 3.3. Async / Await (ES8 / ES2017)
Built directly on top of Promises, `async` and `await` provide "syntactic sugar" that allows developers to write asynchronous code that looks and reads like clean, synchronous code, without actually blocking the Call Stack.
```javascript
async function fetchUserData() {
    try {
        const response = await fetch('https://api.example.com/user');
        const user = await response.json();
        console.log("User loaded:", user);
    } catch (error) {
        console.error("Failed to load user:", error);
    }
}
```

---

## 4. What Are Web Browser APIs?

If JavaScript is strictly single-threaded, how can it wait for a 5-second timer or download an image in the background while simultaneously letting a user scroll down a webpage? 

The answer is **Web Browser APIs** (Web APIs).

Web APIs are **not** part of the core JavaScript language specification (ECMAScript). Instead, they are features built directly into the web browser (usually written in lower-level, multi-threaded languages like C++). The browser exposes these capabilities to JavaScript via global objects like `window`.

### Common Web APIs Include:
* **DOM API:** Allows JavaScript to manipulate HTML and CSS (`document.getElementById`, `addEventListener`).
* **Timers:** `setTimeout()` and `setInterval()`.
* **Network Requests:** `fetch()` and `XMLHttpRequest`.
* **Storage & Hardware:** `localStorage`, Geolocation API, Canvas API, and Web Audio API.

When JavaScript encounters a Web API call on the Call Stack, it hands the task over to the browser. The browser spins up a separate C++ thread in the background to handle the timer or network request, immediately freeing up the JavaScript Call Stack to continue running code.

---

## 5. What is the Event Loop?

The **Event Loop** is the traffic controller that bridges the gap between the single-threaded Call Stack and the multi-threaded Web Browser APIs. Its sole job is to continuously monitor the Call Stack and the Task Queues, deciding when asynchronous callbacks are ready to be executed.

To understand the Event Loop, we must look at the queues where completed Web API tasks wait before re-entering the Call Stack:

1. **The Microtask Queue (VIP Lane):** Holds high-priority asynchronous callbacks, primarily **Promises** (`.then`, `.catch`, `.finally`) and `queueMicrotask()`.
2. **The Callback / Macrotask Queue (Standard Lane):** Holds standard asynchronous callbacks, such as `setTimeout()`, `setInterval()`, and DOM event listeners (e.g., `click`).

### How the Event Loop Works (Step-by-Step)
The Event Loop runs an infinite cycle following one strict golden rule: **It will never push a queued task onto the Call Stack until the Call Stack is completely empty.**

1. Synchronous code runs on the **Call Stack** until it is empty.
2. Asynchronous tasks are sent to **Web APIs**. Once finished, their callbacks are placed into either the **Microtask Queue** or the **Callback Queue**.
3. The Event Loop checks: *"Is the Call Stack empty?"*
4. If **Yes**, the Event Loop first checks the **Microtask Queue**. It will execute **every single task** in the Microtask Queue until it is completely drained.
5. Once the Microtask Queue is empty, the Event Loop takes **one** task from the **Callback (Macrotask) Queue** and pushes it onto the Call Stack.
6. The cycle repeats indefinitely.

> **Human Analogy:** Imagine a busy bank teller (the Call Stack). Regular customers stand in a standard line (the Callback Queue), while VIP clients stand in an express line (the Microtask Queue). The Event Loop is the security guard who only lets the next person approach the teller once the teller is completely free—and always lets every VIP client go before letting a single person from the standard line step forward.

---
## References
1. [MDN Web Docs: The Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
2. [MDN Web Docs: Introduction to Web APIs](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction)
3. [ECMA International: ECMAScript Language Specification](https://tc39.es/ecma262/)
4. [JSConf EU: What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
5. [V8 JavaScript Engine Documentation](https://v8.dev/docs)