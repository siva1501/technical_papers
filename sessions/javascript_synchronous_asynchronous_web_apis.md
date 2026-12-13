# JavaScript – Synchronous and  Asynchronous Programming and Browser APIs

## 1. Difference Between Synchronous and Asynchronous Code

### Synchronous Code

Synchronous code executes one line at a time, in order. The next operation waits until the current operation finishes.

**Example:**

```javascript
console.log("First");
console.log("Second");
console.log("Third");
```

**Output:**

```text
First
Second
Third
```

**How it works:**

1. The first line executes.
2. The second line executes after the first.
3. The third line executes after the second.

**Real-life example:**

Imagine standing in a queue at a bank:

- Person 1 completes their work.
- Person 2 gets their turn.
- Person 3 gets their turn.

One person is served at a time. This is similar to synchronous execution.

### Asynchronous Code

Asynchronous code allows JavaScript to continue executing other code while waiting for an asynchronous operation to finish.

**Example:**

```javascript
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");
```

**Output:**

```text
First
Third
Second
```

**How it works:**

1. `"First"` is printed.
2. `setTimeout()` schedules its callback to run after approximately 2 seconds.
3. `"Third"` is printed without waiting for the timer.
4. After approximately 2 seconds, `"Second"` is printed.

**Real-life example:**

Imagine ordering food at a restaurant:

- You place your order.
- The restaurant prepares your food.
- While waiting, you talk with your friends.
- When the food is ready, you eat.

You do not have to sit and do nothing while the food is being prepared. This is similar to asynchronous execution.

### Synchronous vs Asynchronous

| Synchronous | Asynchronous |
|---|---|
| Executes code in order, one operation at a time. | Allows other code to continue while waiting for an asynchronous task. |
| The next operation waits for the current one to finish. | Other operations can run while the asynchronous task is pending. |
| A long-running operation can block execution. | Helps avoid blocking while waiting for tasks such as timers or network requests. |
| Example: normal function calls. | Examples: `setTimeout()`, `fetch()`, and Promises. |

**Remember:**

- Synchronous = The next operation waits.
- Asynchronous = Other code can continue while waiting.

---

## 2. What Are the Different Ways to Make Code Asynchronous?

Three common ways to work with asynchronous operations in JavaScript are:

1. Callbacks
2. Promises
3. Async/Await

### 2.1 Callbacks

A callback is a function passed as an argument to another function. The receiving function can call it later.

**Example:**

```javascript
function greet(callback) {
    console.log("Hello");

    callback();
}

function sayBye() {
    console.log("Goodbye");
}

greet(sayBye);
```

**Output:**

```text
Hello
Goodbye
```

**How it works:**

- `sayBye` is passed as an argument to `greet`.
- Inside `greet`, `callback()` calls the function that was passed.
- Therefore, `sayBye()` executes.

**Asynchronous callback example:**

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Hello after 2 seconds");
}, 2000);

console.log("End");
```

**Output:**

```text
Start
End
Hello after 2 seconds
```

Here, `setTimeout()` schedules a callback to execute later. This is an example of an asynchronous callback.

### 2.2 Promises

A Promise is a JavaScript object that represents the eventual result of an asynchronous operation.

In simple words:

A Promise means that a result will be available in the future. The operation may succeed or fail.

#### Three Promise States

| State | Meaning |
|---|---|
| Pending | The operation is still in progress. |
| Fulfilled | The operation completed successfully. |
| Rejected | The operation failed. |

**Example:**

```javascript
const myPromise = new Promise((resolve, reject) => {
    resolve("Task completed successfully");
});

myPromise.then((result) => {
    console.log(result);
});
```

**Output:**

```text
Task completed successfully
```

**How it works:**

- `new Promise()` creates a Promise.
- `resolve()` indicates that the operation succeeded.
- `reject()` indicates that the operation failed.
- `.then()` handles a fulfilled Promise.

#### Important Promise Methods

| Method | Purpose |
|---|---|
| `then()` | Handles a fulfilled Promise. |
| `catch()` | Handles a rejected Promise. |
| `finally()` | Runs after the Promise settles, whether fulfilled or rejected. |

### 2.3 Async/Await

Async/Await is a way to write Promise-based asynchronous code that is easier to read.

**Example:**

```javascript
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data received");
        }, 2000);
    });
}

async function displayData() {
    console.log("Start");

    const result = await getData();

    console.log(result);
    console.log("End");
}

displayData();
```

## Explanation

### getData() function
- Creates a Promise.
- `setTimeout()` waits approximately 2 seconds.
- `resolve()` indicates success.
- Returns `"Data received"`.

### displayData() function
- `async` makes this an asynchronous function.
- `console.log("Start")` prints Start.
- `await getData()` waits for the Promise to resolve.
- The result is stored in `result`.
- Prints the result and End.

**Output:**

```text
Start
Data received
End
```

**Important keywords:**

- `async`: Declares an async function. An async function always returns a Promise.
- `await`: Pauses the execution of the surrounding async function until the awaited Promise settles. If fulfilled, the expression evaluates to its result; if rejected, the error is thrown.

**Important:** `await` does not pause the entire JavaScript program. Other code can continue running.

### Callbacks vs Promises vs Async/Await

| Callbacks | Promises | Async/Await |
|---|---|---|
| Uses functions passed as arguments. | Uses Promise objects to represent future results. | Uses the `async` and `await` keywords with Promises. |
| Deeply nested callbacks can become difficult to manage. | Supports chaining with `.then()` and error handling with `.catch()`. | Makes Promise-based code easier to read. |
| Example: callback passed to `setTimeout()`. | Example: `.then()` and `.catch()`. | Example: `await fetch(...)`. |

**Remember:**

- Callbacks → Pass a function to another function.
- Promises → Represent a future success or failure.
- Async/Await → Write Promise-based code in a readable way.

---

## 3. What Are Web Browser APIs?

### What Is an API?

API stands for **Application Programming Interface**.

An API allows different software components to communicate with each other.

### What Is a Web Browser API?

Web Browser APIs are features provided by the browser that JavaScript can use to interact with the browser and perform different operations.

In simple words:

JavaScript is a programming language, and Browser APIs provide additional capabilities that JavaScript can use inside a browser.

For example:

- Displaying alerts.
- Accessing and changing HTML elements.
- Setting timers.
- Making network requests.
- Accessing the user's location with permission.
- Storing data in the browser.

### Important Web Browser APIs

| Browser API | Purpose | Example |
|---|---|---|
| DOM API | Accesses and modifies HTML elements. | `document.querySelector()` |
| Timer API | Schedules code to run after a period of time. | `setTimeout()` |
| Fetch API | Makes network requests to get or send data. | `fetch()` |
| Geolocation API | Requests the user's geographical location with permission. | `navigator.geolocation` |
| Web Storage API | Stores data in the browser. | `localStorage` |
| Console API | Displays messages and helps with debugging. | `console.log()` |

### Examples of Browser APIs

#### 1. DOM API

**HTML:**

```html
<h1 id="title">Hello</h1>
```

**JavaScript:**

```javascript
document.querySelector("#title").textContent = "Welcome";
```

The DOM API allows JavaScript to access and change HTML elements.

#### 2. Timer API

```javascript
setTimeout(() => {
    console.log("Hello");
}, 2000);
```

This schedules the callback to run after approximately 2 seconds.

#### 3. Fetch API

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data));
```

The Fetch API is used to make network requests and receive data from a server.

#### 4. Web Storage API

```javascript
localStorage.setItem("username", "Siva");

console.log(localStorage.getItem("username"));
```

**Output:**

```text
Siva
```

The Web Storage API allows data to be stored in the browser.

### JavaScript vs Browser APIs

| JavaScript | Browser APIs |
|---|---|
| JavaScript is a programming language. | Browser APIs are features provided by the browser. |
| Provides variables, functions, loops, objects, and other language features. | Provides features such as DOM, timers, Fetch, and storage. |
| Defines the programming logic. | Gives JavaScript access to browser capabilities. |

**Example:**

```javascript
setTimeout(() => {
    console.log("Hello");
}, 2000);
```

- JavaScript provides the callback function.
- The browser provides the timer functionality.
- The callback is scheduled to execute later.

**Important:** Not every Browser API is asynchronous. For example, DOM operations such as `document.querySelector()` are generally synchronous, while APIs such as Fetch are asynchronous.

---

## 4. Quick Revision Questions

### Q1. What is the difference between synchronous and asynchronous code?

**Answer:**

Synchronous code executes operations in order, and the next operation waits for the current one to finish.

Asynchronous code allows other code to continue executing while waiting for an asynchronous task.

### Q2. What are the different ways to make code asynchronous?

**Answer:**

Three common approaches are:

1. Callbacks
2. Promises
3. Async/Await

### Q3. What are Web Browser APIs?

**Answer:**

Web Browser APIs are features provided by the browser that allow JavaScript to perform operations such as manipulating HTML, setting timers, making network requests, and storing data.

### Q4. What is a callback?

**Answer:**

A callback is a function passed as an argument to another function. The receiving function can execute it.

### Q5. What is a Promise?

**Answer:**

A Promise is a JavaScript object that represents the eventual success or failure of an asynchronous operation.

### Q6. What are the three states of a Promise?

**Answer:**

1. Pending
2. Fulfilled
3. Rejected

### Q7. What is the difference between `async` and `await`?

**Answer:**

- `async` declares an async function, which returns a Promise.
- `await` waits for a Promise to settle inside an async function.

### Q8. Does `await` stop the entire JavaScript program?

**Answer:**

No. It pauses only the execution of the surrounding async function. Other code can continue running.

### Q9. Name some Web Browser APIs.

**Answer:**

- DOM API
- Timer API
- Fetch API
- Geolocation API
- Web Storage API
- Console API

### Q10. Is every Browser API asynchronous?

**Answer:**

No. Some Browser APIs are synchronous, such as common DOM operations. Others, such as Fetch, are asynchronous.

---

## 5. Quick Concept Map

```text
JavaScript
    |
    |---- Synchronous Code
    |
    |---- Asynchronous Code
              |
              |---- Callbacks
              |
              |---- Promises
              |
              |---- Async/Await

Web Browser APIs
    |
    |---- DOM API
    |---- Timer API
    |---- Fetch API
    |---- Geolocation API
    |---- Web Storage API
    |---- Console API
```

## Final Revision

| Topic | Key Point |
|---|---|
| Synchronous | The next operation waits for the current operation. |
| Asynchronous | Other code can continue while an asynchronous task is pending. |
| Callback | A function passed to another function. |
| Promise | Represents the eventual result of an operation. |
| Async | Declares an async function that returns a Promise. |
| Await | Waits for a Promise to settle inside an async function. |
| Browser API | Browser-provided functionality that JavaScript can use. |

**Study Tip:** Do not just memorize the definitions. Run the examples, check their outputs, and practise explaining each topic in your own words.