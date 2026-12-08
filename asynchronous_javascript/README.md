# Asynchronous JavaScript: Technical Documentation Series

A complete, easy-to-understand guide to how JavaScript handles single-threaded execution, asynchronous programming, callbacks, and Promises—written with clear bullet points, human analogies, and practical code examples.

## Repository Structure

```text
asynchronous_javascript/
├── README.md
├── 01_javascript_execution_fundamentals.md
├── 02_category_2_callback_functions.md
├── 03_promises_fundamentals.md
├── 04_promise_chaining_and_error_handling.md
├── 05_promisification.md
└── 06_promise_static_methods.md
```

## Table of Contents

### 1. [JavaScript Execution Fundamentals](./01_javascript_execution_fundamentals.md)
* How JavaScript executes code (Call Stack, Memory Heap, Single-Threaded model)
* Synchronous vs. Asynchronous execution
* Ways to make code asynchronous
* Web Browser APIs
* The Event Loop (Microtask Queue vs. Callback Queue)

### 2. [Callback Functions](./02_category_2_callback_functions.md)
* What a callback function is (Synchronous vs. Asynchronous)
* Callback Hell (Pyramid of Doom)
* Inversion of Control (IoC)
* Core problems and limitations of relying on callbacks

### 3. [Promises Fundamentals](./03_promises_fundamentals.md)
* What a Promise is and how it works
* Creating a new Promise using `new Promise((resolve, reject) => ...)`
* The three states of a Promise (`Pending`, `Fulfilled`, `Rejected`)
* Consuming Promises with `.then()`, `.catch()`, and `.finally()`
* Advantages of Promises over callbacks

### 4. [Promise Chaining and Error Handling](./04_promise_chaining_and_error_handling.md)
* Chaining dependent Promises sequentially using `.then()`
* Handling errors cleanly using `.catch()` and `.finally()`
* Behavior when errors are thrown inside `.then()` (with and without `.catch()`)
* Why `.catch()` belongs at the end of a Promise chain
* Sequential chaining vs. parallel execution with `Promise.all()`

### 5. [Promisification](./05_promisification.md)
* What Promisification is and why it is used
* Converting legacy callback-based functions into Promise-based functions
* Promisifying `setTimeout()` into a reusable `delay()` helper
* Promisifying Node.js `fs.readFile()` (manual wrapper, `util.promisify`, and `fs/promises`)

### 6. [Promise Static Methods](./06_promise_static_methods.md)
* `Promise.resolve()` and `Promise.reject()`
* `Promise.all()` (All-or-nothing parallel execution)
* `Promise.allSettled()` (Wait for all outcomes without short-circuiting)
* `Promise.any()` (First fulfilled Promise wins)
* `Promise.race()` (First settled Promise wins or loses)

## How to Use This Guide

1. **Start from `01` and read sequentially through `06`**—each paper builds directly on the concepts introduced in the previous section.
2. **Focus on the Human Analogies** in each section to build a strong mental model before diving into code syntax.
3. **Run the code snippets** in your browser console or Node.js environment to observe execution order and error behavior firsthand.