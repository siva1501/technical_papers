# JavaScript: Synchronous, Asynchronous Code, and Web Browser APIs

## 1. Difference Between Synchronous and Asynchronous Code

### Synchronous code

Synchronous code executes instructions one by one, in order. JavaScript
waits for the current operation to finish before moving to the next
statement.

**Real-world example:** At a coffee shop, one customer places an order
and waits until it is completed before the next customer is served.

**Example:**

``` javascript
console.log("First");
console.log("Second");
console.log("Third");
```

**Output:**

``` text
First
Second
Third
```

Each statement runs in order.

### Asynchronous code

Asynchronous code allows JavaScript to start an operation that takes
time and continue executing other code without waiting for that
operation to finish. When the operation completes, its result is handled
later.

**Real-world example:** You order coffee, receive an order number, and
sit down. The coffee is prepared while you do something else. You
collect it when it is ready.

**Example:**

``` javascript
console.log("Start");

setTimeout(() => {
    console.log("Coffee is ready");
}, 2000);

console.log("End");
```

**Output:**

``` text
Start
End
Coffee is ready
```

**How it works:**

1.  JavaScript prints `Start`.
2.  It encounters `setTimeout()`. The browser handles the timer.
3.  JavaScript continues and prints `End`.
4.  After the timer delay, the callback is eligible to run.
5.  The callback is queued and runs when the call stack is available.

The delay is a minimum scheduling delay, not a guarantee that the
callback runs at exactly that time.

### Synchronous vs Asynchronous

  -----------------------------------------------------------------------
  Synchronous                         Asynchronous
  ----------------------------------- -----------------------------------
  Executes instructions in order.     Allows other code to continue while
                                      an operation is pending.

  The next statement waits for the    The main JavaScript thread does not
  current operation to finish.        have to wait for supported
                                      asynchronous operations.

  Execution order is usually direct   Completion order may differ from
  and predictable.                    starting order.

  Can block the main thread if an     Helps keep applications responsive
  operation takes a long time.        during supported time-consuming
                                      operations.

  Example: ordinary function calls.   Examples: timers, network requests,
                                      Promise-based operations.
  -----------------------------------------------------------------------

**Important:** JavaScript executes its main code synchronously, but it
supports asynchronous programming using browser APIs, callbacks,
Promises, and `async`/`await`.

------------------------------------------------------------------------

## 2. Different Ways to Handle Asynchronous Code

### 2.1 `setTimeout()`

`setTimeout()` schedules a callback to run once after a specified delay.

**Syntax:**

``` javascript
setTimeout(callback, delay);
```

-   `callback`: The function to run.
-   `delay`: The delay in milliseconds.

**Example:**

``` javascript
console.log("Start");

setTimeout(() => {
    console.log("Hello after 2 seconds");
}, 2000);

console.log("End");
```

**Output:**

``` text
Start
End
Hello after 2 seconds
```

JavaScript does not wait for the timer. It continues executing other
statements.

### 2.2 `setInterval()`

`setInterval()` schedules a callback to run repeatedly, with a specified
delay between scheduled executions.

**Example:**

``` javascript
let count = 1;

const timer = setInterval(() => {
    console.log(count);
    count++;
}, 1000);
```

The callback runs approximately every second.

Use `clearInterval()` to stop the interval:

``` javascript
const timer = setInterval(() => {
    console.log("Hello");
}, 1000);

setTimeout(() => {
    clearInterval(timer);
}, 5000);
```

**Difference:**

-   `setTimeout()`: Schedules a callback once after a delay.
-   `setInterval()`: Repeatedly schedules a callback at an interval.

### 2.3 Callbacks

A callback is a function passed as an argument to another function. The
receiving function decides when to call it.

Callbacks are often used to handle asynchronous operations, but a
callback is not automatically asynchronous. It can also be called
synchronously.

**Example:**

``` javascript
function getData(callback) {
    setTimeout(() => {
        console.log("Data received");
        callback();
    }, 2000);
}

function displayData() {
    console.log("Displaying data");
}

getData(displayData);
```

**Output:**

``` text
Data received
Displaying data
```

**How it works:**

1.  `getData()` is called.
2.  `displayData` is passed as a callback.
3.  `getData()` schedules a timer.
4.  When the timer finishes, the callback is called.

### 2.4 Promises

A Promise is a JavaScript object that represents the eventual success or
failure of an asynchronous operation.

A Promise has three states:

  State       Meaning
  ----------- ---------------------------------------
  Pending     The operation has not settled yet.
  Fulfilled   The operation completed successfully.
  Rejected    The operation failed.

**Example:**

``` javascript
const myPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Data received successfully");
    }, 2000);
});

myPromise.then((result) => {
    console.log(result);
});
```

**Output:**

``` text
Data received successfully
```

Important Promise methods:

  -----------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------
  `then()`                            Handles fulfillment (successful
                                      completion).

  `catch()`                           Handles rejection (failure).

  `finally()`                         Runs after the Promise settles,
                                      whether fulfilled or rejected.

  `Promise.all()`                     Fulfills when all input Promises
                                      fulfill; rejects if an input
                                      Promise rejects.

  `Promise.race()`                    Settles with the first input
                                      Promise that settles.
  -----------------------------------------------------------------------

### 2.5 `async` and `await`

`async` and `await` provide a readable way to work with Promises.

**Example:**

``` javascript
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

**Output:**

``` text
Start
Data received
End
```

**What does `async` do?**

-   The `async` keyword is placed before a function.
-   An async function always returns a Promise.
-   If the function returns a regular value, JavaScript wraps it in a
    fulfilled Promise.

**What does `await` do?**

-   `await` is used inside an async function, or at the top level of a
    JavaScript module.
-   It pauses that async function until the Promise settles.
-   It does not block the entire JavaScript main thread.

### Summary: Asynchronous techniques

  Technique         Purpose
  ----------------- --------------------------------------------------------
  `setTimeout()`    Schedule a callback once after a delay.
  `setInterval()`   Repeatedly schedule a callback.
  Callbacks         Pass a function to be called by another function.
  Promises          Represent and handle asynchronous results or failures.
  `async`/`await`   Write Promise-based code in a readable style.

------------------------------------------------------------------------

## 3. What Are Web Browser APIs?

### What is an API?

API stands for **Application Programming Interface**.

An API is an interface that allows different software components to
communicate and work together.

**Real-world example:** In a restaurant, a customer gives an order to a
waiter. The waiter communicates the order to the kitchen and brings the
food back. The waiter acts as an intermediary.

### What are Web Browser APIs?

Web Browser APIs are interfaces provided by the browser that JavaScript
can use to interact with browser features and the environment.

JavaScript is the programming language. Browser APIs provide additional
capabilities, such as working with the page, timers, network requests,
and browser storage.

### Important Web Browser APIs

#### 3.1 DOM API (Document Object Model)

The DOM API allows JavaScript to access and change HTML elements.

**Example:**

``` javascript
document.getElementById("title").innerText = "Hello Siva";
```

This changes the text inside the HTML element whose ID is `title`.

#### 3.2 Timer APIs

Timer APIs allow JavaScript to schedule functions.

Examples:

``` javascript
setTimeout();
setInterval();
```

#### 3.3 Fetch API

The Fetch API allows JavaScript to make HTTP requests and receive data
from servers.

**Example:**

``` javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then((response) => response.json())
    .then((data) => console.log(data))
    .catch((error) => console.log(error));
```

This example requests user data from a server and handles the response.

#### 3.4 Geolocation API

The Geolocation API allows a website to request the user's geographical
location, subject to browser permission.

**Example:**

``` javascript
navigator.geolocation.getCurrentPosition((position) => {
    console.log(position.coords.latitude);
    console.log(position.coords.longitude);
});
```

#### 3.5 Web Storage API (Local Storage)

The Web Storage API allows websites to store data in the browser. Local
storage data normally remains available after the browser is closed and
reopened.

**Example:**

``` javascript
localStorage.setItem("username", "Siva");

console.log(localStorage.getItem("username"));
```

**Output:**

``` text
Siva
```

#### 3.6 Console API

The Console API provides methods for logging information and debugging
JavaScript.

**Example:**

``` javascript
console.log("Hello");
console.error("Something went wrong");
```

### Summary of Browser APIs

  Browser API       Purpose
  ----------------- ------------------------------------------------
  DOM API           Access and manipulate HTML elements.
  Timer APIs        Schedule callbacks.
  Fetch API         Make network requests.
  Geolocation API   Request geographical location with permission.
  Web Storage API   Store data in the browser.
  Console API       Log information and debug code.

------------------------------------------------------------------------

## 4. How These Concepts Are Connected

Consider this example:

``` javascript
console.log("Start");

setTimeout(() => {
    console.log("Inside callback");
}, 2000);

console.log("End");
```

**Output:**

``` text
Start
End
Inside callback
```

The browser's timer functionality and JavaScript's event loop work
together to schedule and execute the callback.

### Main components

1.  **Call Stack:** Keeps track of the JavaScript functions currently
    being executed.
2.  **Web APIs:** Browser-provided features that handle operations such
    as timers and network requests.
3.  **Task Queue (Macrotask Queue):** Holds callbacks waiting to be
    processed as tasks.
4.  **Microtask Queue:** Holds microtasks, including Promise handlers
    such as `.then()`, `.catch()`, and `.finally()`.
5.  **Event Loop:** Coordinates when queued work can be processed after
    the call stack becomes empty.

### Simplified execution flow for `setTimeout()`

``` text
             JavaScript Code
                    |
                    v
                Call Stack
                    |
                    v
                setTimeout()
                    |
                    v
               Browser Web API
                    |
                    v
               Timer finishes
                    |
                    v
          Callback enters Task Queue
                    |
                    v
                 Event Loop
                    |
                    v
       Call Stack becomes available
                    |
                    v
           Execute the callback
```

**Important:** Promise handlers use the microtask queue, not the regular
task queue. When the current JavaScript execution finishes and the call
stack is empty, the event loop processes microtasks before moving on to
the next task.

------------------------------------------------------------------------

## 5. Important Technical Session Questions and Answers

### Q1. What is synchronous programming?

Synchronous programming means executing code in order. Each operation
must finish before the next statement can proceed.

### Q2. What is asynchronous programming?

Asynchronous programming allows JavaScript to start an operation and
continue executing other code while waiting for that operation to
complete.

### Q3. Is JavaScript synchronous or asynchronous?

JavaScript executes its main code synchronously, but it supports
asynchronous programming using browser APIs, callbacks, Promises, and
`async`/`await`.

### Q4. What is a callback function?

A callback is a function passed as an argument to another function. The
receiving function calls it when appropriate.

### Q5. What is a Promise?

A Promise is an object that represents the eventual completion or
failure of an asynchronous operation.

### Q6. What are the three states of a Promise?

Pending, fulfilled, and rejected.

### Q7. What is `async`/`await`?

`async`/`await` is JavaScript syntax that makes working with Promises
easier to read and write.

### Q8. What are Web Browser APIs?

Web Browser APIs are interfaces provided by the browser that allow
JavaScript to use browser features such as the DOM, timers, network
requests, and storage.

### Q9. Does `setTimeout()` execute code exactly after the specified time?

No. The specified delay is a minimum scheduling delay. The callback runs
when it can be processed, depending on the call stack and event loop.

### Q10. What is the Event Loop?

The Event Loop coordinates the execution of synchronous JavaScript and
queued asynchronous callbacks. It helps schedule queued work when the
call stack is empty.

------------------------------------------------------------------------

## 6. Recommended Learning Order

Study these concepts in the following order:

1.  Synchronous vs Asynchronous code.
2.  Call Stack.
3.  Browser Web APIs.
4.  Callback functions.
5.  Task Queue (Macrotask Queue).
6.  Event Loop.
7.  Promises.
8.  Microtask Queue.
9.  `async`/`await`.

### Key point to remember

Do not confuse Web APIs with JavaScript itself:

-   **JavaScript** is the programming language.
-   **Web APIs** are browser-provided interfaces that JavaScript can
    use.
-   **The Event Loop** coordinates when queued asynchronous callbacks
    can execute.

------------------------------------------------------------------------

## 7. Useful References

-   [MDN -- JavaScript Event
    Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
-   [MDN -- Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
-   [MDN -- Using
    Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)

## Final Practice

Before your technical session, practise explaining this example without
looking at the notes:

``` javascript
console.log("Start");

setTimeout(() => {
    console.log("Inside callback");
}, 2000);

console.log("End");
```

Explain why the output is:

``` text
Start
End
Inside callback
```

If you can explain the role of the timer, Web API, task queue, call
stack, and event loop, you have understood the foundation of
asynchronous JavaScript.
