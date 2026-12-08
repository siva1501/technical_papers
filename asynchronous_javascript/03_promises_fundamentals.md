# Promises Fundamentals

## 1. What is a Promise?

* **A Placeholder for a Future Value:** A Promise is a built-in JavaScript object representing the eventual completion (or failure) of an asynchronous operation.

* **Why It Exists:** Instead of passing a callback function *into* an async task (which gives away control), the async function immediately returns a **Promise object** to you, letting you attach handlers to react when the data arrives.

> **Human Analogy:** Ordering food at a fast-food counter and receiving a **buzzer**. The buzzer is not the food yet—it is a guarantee that you will either get your meal (fulfilled) or be told they ran out of ingredients (rejected).

## 2. How Do You Create a New Promise?

* **Using the `new Promise()` Constructor:** You create a Promise by passing an **executor function** into `new Promise()`.

* **Two Callback Parameters:** The executor function automatically receives two built-in functions from JavaScript:

  * `resolve(value)`: Call this when the asynchronous task succeeds and passes the final result.

  * `reject(error)`: Call this when the asynchronous task fails and passes the error reason.

### Code Example:

```
const fetchOrder = new Promise((resolve, reject) => {
    const isKitchenOpen = true;

    setTimeout(() => {
        if (isKitchenOpen) {
            resolve("Order #101 is ready!");
        } else {
            reject("Sorry, the kitchen is closed.");
        }
    }, 1500);
});

```

## 3. What Are the Different States of a Promise?

Every Promise exists in exactly one of **three mutually exclusive states**:

* **1. Pending:**

  * The initial state when the Promise is first created.

  * The asynchronous operation is still running in the background; neither `resolve` nor `reject` has been called yet.

* **2. Fulfilled (Resolved):**

  * The operation completed successfully, and `resolve(value)` was called.

  * The Promise now holds a resulting value.

* **3. Rejected:**

  * The operation failed, and `reject(error)` was called.

  * The Promise now holds a failure reason (usually an `Error` object).

* **Immutability Rule (Settled):** Once a Promise transitions from **Pending** to either **Fulfilled** or **Rejected**, it is considered **settled**. Its state and result are locked forever and can never change again.

## 4. How Do You Consume an Existing Promise?

Once you receive a Promise (for example, from `fetch()` or your own `new Promise()`), you consume its result using attachment methods:

* **`.then(onFulfilled)`:** Runs automatically when the Promise becomes **Fulfilled**, receiving the resolved data as its argument. Returning a value inside `.then()` wraps it in a new Promise, enabling flat chaining.

* **`.catch(onRejected)`:** Runs automatically if the Promise becomes **Rejected** (or if any error is thrown earlier in the chain).

* **`.finally(onFinally)`:** Runs once the Promise is **settled** (whether fulfilled or rejected)—ideal for cleanup tasks like hiding a loading spinner.

### Code Example:

```
fetchOrder
    .then((orderMessage) => {
        console.log("Success:", orderMessage);
        return "Enjoy your meal!";
    })
    .then((nextStep) => {
        console.log(nextStep);
    })
    .catch((errorMessage) => {
        console.error("Failed:", errorMessage);
    })
    .finally(() => {
        console.log("Order process complete.");
    });

```

## 5. What Are the Advantages of Using Promises Over Callbacks?

* **Eliminates Callback Hell (Flat Chaining):** Instead of nesting functions deeper and deeper to the right (Pyramid of Doom), Promises let you chain sequential steps vertically using `.then()`.

* **Restores Inversion of Control:** You no longer hand your callback over to third-party code hoping it calls it properly. You retain full control over when and how `.then()` runs.

* **Guaranteed Single Execution:** A Promise can only resolve or reject **once**. Even if broken external code accidentally calls `resolve()` twice, JavaScript ignores every call after the first.

* **Centralized Error Handling:** With callbacks, you must check for errors manually at every single nested level. With Promises, a single `.catch()` at the bottom catches any failure occurring anywhere above it in the chain.

* **Built-in Microtask Priority:** Promise callbacks run in the high-priority **Microtask Queue**, ensuring predictable, fast execution ahead of standard timer callbacks.

## Summary

* A **Promise** is a placeholder object for a future asynchronous result, created via `new Promise((resolve, reject) => ...)`.

* It starts **Pending** and permanently settles as either **Fulfilled** or **Rejected**.

* You consume it cleanly with `.then()`, `.catch()`, and `.finally()`—avoiding nested callback pyramids, restoring control over execution, and centralizing error handling.

## References

1. [MDN Web Docs: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

2. [MDN Web Docs: Using Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)

3. [JavaScript.info: Promise Basics](https://javascript.info/promise-basics)

4. [ECMA International: Promise Objects Specification](https://tc39.es/ecma262/#sec-promise-objects)