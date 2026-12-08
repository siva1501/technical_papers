# Promise Chaining and Error Handling

## 1. How Do You Chain Promises Using `.then()`?

* **Every `.then()` Returns a New Promise:** When you attach `.then()` to a Promise, it does not just run code—it automatically returns a **brand-new Promise**. This allows you to attach another `.then()` right after it, creating a clean, vertical chain instead of nested callbacks.
* **Passing Data Down the Chain:** Whatever value you `return` inside one `.then()` block automatically becomes the resolved input value for the next `.then()` block in the chain.
* **Returning Asynchronous Promises:** If you return another Promise (like a second `fetch()` call) inside `.then()`, the chain automatically **waits** for that inner Promise to settle before moving to the next `.then()`.

### Code Example:

```javascript
fetchUser(101)
    .then((user) => {
        console.log("Step 1 - User:", user.name);
        return getOrders(user.id); // Returns a new Promise
    })
    .then((orders) => {
        console.log("Step 2 - Orders count:", orders.length);
        return orders[0]; // Returns a regular value (wrapped in a Promise)
    })
    .then((firstOrder) => {
        console.log("Step 3 - First order:", firstOrder.item);
    });
```

> **Human Analogy:** Think of an **assembly line** in a factory. Worker 1 builds the car frame and passes it down the belt to Worker 2, who installs the engine and passes it to Worker 3 to paint it. Each worker waits for the previous step to finish before starting theirs.

## 2. How Do You Handle Errors in a Promise Chain Using `.catch()`?

* **Centralized Error Safety Net:** The `.catch(error => ...)` method attaches an error handler to the Promise chain. If **any** Promise above it rejects—or if any synchronous error occurs inside any preceding `.then()`—JavaScript immediately **skips** all remaining `.then()` blocks and jumps straight to the nearest `.catch()`.
* **Recovery After `.catch()`:** Because `.catch()` also returns a new Promise, you can even attach more `.then()` blocks *after* a `.catch()` if you want the chain to recover and keep running with a fallback value.

### Code Example:

```javascript
fetchUser(101)
    .then((user) => getOrders(user.id)) // Suppose this rejects with "Database offline"
    .then((orders) => processOrders(orders)) // SKIPPED!
    .catch((error) => {
        console.error("Caught an error:", error);
        return []; // Fallback empty array so the chain can continue safely
    })
    .then((safeOrders) => {
        console.log("Rendering UI with orders:", safeOrders);
    });
```

## 3. What is the Purpose of `.finally()` in a Promise Chain?

* **Guaranteed Cleanup:** `.finally(() => ...)` runs regardless of whether the Promise chain **fulfilled** or **rejected**.
* **No Arguments:** It receives no parameters because it does not care whether the operation succeeded or failed—its only job is cleanup.
* **Pass-Through Behavior:** `.finally()` passes the resolved value (or error) straight through to whatever comes after it without altering the outcome.
* **Common Use Cases:** Hiding loading spinners, closing database connections, re-enabling disabled submit buttons, or stopping timers.

### Code Example:

```javascript
showLoadingSpinner();

fetchUserData()
    .then((data) => renderProfile(data))
    .catch((err) => showErrorMessage(err))
    .finally(() => {
        hideLoadingSpinner(); // Always runs, success or failure!
    });
```

## 4. What Happens When an Error is Thrown Inside `.then()` When There IS a `.catch()`?

* **Automatic Rejection:** Inside a `.then()` block, throwing an error manually (`throw new Error("Invalid data")`) or causing a runtime bug (like accessing a property on `undefined`) automatically converts that `.then()`'s returned Promise into a **Rejected Promise**.
* **Immediate Jump to `.catch()`:** JavaScript immediately halts normal execution, skips any remaining `.then()` blocks between the error and the `.catch()`, and passes that thrown error directly into the `.catch(error)` handler.

### Code Example:

```javascript
Promise.resolve({ name: "Alice" })
    .then((user) => {
        throw new Error("Something went wrong in Step 1!");
    })
    .then(() => {
        console.log("This will never run.");
    })
    .catch((err) => {
        console.error("Safely caught:", err.message); // Outputs: Safely caught: Something went wrong in Step 1!
    });
```

## 5. What Happens When an Error is Thrown Inside `.then()` When There is NO `.catch()`?

* **Unhandled Promise Rejection:** If an error is thrown inside `.then()` (or a Promise rejects) and there is no `.catch()` anywhere down the chain, JavaScript triggers an **`UnhandledPromiseRejection`**.
* **Consequences in Browsers vs. Node.js:**
  * **In Web Browsers:** The console logs a red `Uncaught (in promise) Error` warning, and the global `unhandledrejection` event fires. While the rest of the page might keep running, your UI may stay stuck in a broken state (like a forever-spinning loader).
  * **In Modern Node.js (v15+):** An unhandled Promise rejection **crashes the entire Node.js server process** by default to prevent corrupted application states.

## 6. Why Should `.catch()` Be Placed Towards the End of a Promise Chain?

* **Covers Every Step Above It:** A `.catch()` only catches errors that happen **above** it in the chain. Placing `.catch()` at the very end acts like a single safety net beneath the entire ladder—catching failures from Step 1, Step 2, or Step 3 in one clean place.
* **Avoids Premature Recovery:** If you place `.catch()` in the middle of a chain without re-throwing the error, the chain assumes the error was fixed and continues executing subsequent `.then()` blocks—potentially running code with `undefined` data and causing cascading bugs.

## 7. How Do You Consume Multiple Promises by Chaining?

* **Sequential Execution (One After Another):** You use Promise chaining when Promise B **depends** on the result of Promise A, and Promise C **depends** on the result of Promise B.
* **How It Works:** Inside each `.then()`, you return the next asynchronous function call so the chain waits for each step in strict order.

### Code Example:

```javascript
loginUser("alice@example.com", "secret123")
    .then((authToken) => fetchUserProfile(authToken))      // Waits for login
    .then((profile) => fetchFriendList(profile.userId))    // Waits for profile
    .then((friends) => console.log("Friends loaded:", friends))
    .catch((error) => console.error("Sequence failed:", error));
```

## 8. How Do You Consume Multiple Promises Using `Promise.all()`?

* **Parallel Execution (All at the Same Time):** When multiple Promises do **not** depend on each other, running them one by one wastes time. `Promise.all([p1, p2, p3])` launches all Promises simultaneously and returns a single master Promise.
* **Result Order Preserved:** When **all** input Promises fulfill, `Promise.all()` resolves with an **array of results** in the exact same order as the input array—even if the second Promise finished faster than the first.
* **"Fail-Fast" Behavior:** If **even one** Promise in the array rejects, `Promise.all()` immediately rejects with that error, ignoring the results of the other Promises.

### Code Example:

```javascript
const fetchProfile = fetch("/api/profile").then((res) => res.json());
const fetchNotifications = fetch("/api/notifications").then((res) => res.json());
const fetchSettings = fetch("/api/settings").then((res) => res.json());

Promise.all([fetchProfile, fetchNotifications, fetchSettings])
    .then(([profile, notifications, settings]) => {
        console.log("All dashboard data loaded together!", { profile, notifications, settings });
    })
    .catch((error) => {
        console.error("At least one request failed:", error);
    });
```

> **Human Analogy:** **Chaining** is cooking pasta first, waiting until it finishes, then chopping vegetables, waiting, and then making sauce. **`Promise.all()`** is putting pasta on the stove, vegetables in the oven, and sauce in a pan **all at the same time**, and sitting down to eat once all three are ready.

## 9. How Do You Perform Error Handling When Using Promises?

Developers combine several patterns depending on how resilient the application needs to be:

* **1. Chain-End `.catch()`:** Attach `.catch()` at the end of a `.then()` chain to handle any failure across sequential steps.
* **2. Mid-Chain Recovery `.catch()`:** Place `.catch()` right after a specific non-critical step (like loading a user's avatar) and return a default fallback value so the rest of the page still loads.
* **3. `Promise.allSettled()` for Independent Parallel Tasks:** Instead of `Promise.all()` (which fails completely if one request breaks), use `Promise.allSettled()` when you want every Promise to finish and inspect which ones succeeded (`status: "fulfilled"`) and which ones failed (`status: "rejected"`).
* **4. Global Safety Net:** Listen to `window.addEventListener("unhandledrejection", ...)` in browsers (or `process.on("unhandledRejection", ...)` in Node.js) to log unexpected errors to monitoring tools.

## 10. Why is Error Handling Important When Working with Promises?

* **Prevents Application Crashes:** In Node.js backends, unhandled Promise rejections immediately terminate the server process, causing downtime for all users.
* **Protects User Experience (UX):** Without proper `.catch()` and `.finally()` blocks, failed network requests leave users staring at frozen screens, endless loading spinners, or blank white pages with zero explanation.
* **Avoids Silent Failures:** Asynchronous errors do not always pause execution visibly like synchronous syntax errors. Without error handling, bugs fail silently in the background, corrupting application state or showing broken data.
* **Simplifies Debugging:** Catching and logging descriptive errors at the right boundary makes it drastically faster to identify whether a bug came from a network timeout, invalid JSON, or bad business logic.

## Summary

* **Promise Chaining (`.then()`):** Runs dependent asynchronous tasks sequentially by returning values or new Promises from each `.then()` block.
* **Error Handling (`.catch()`):** Catches any rejection or thrown error from any step above it; placing `.catch()` at the end protects the entire chain, while omitting it triggers an unhandled rejection.
* **Cleanup (`.finally()`):** Executes every time a chain settles, regardless of success or failure.
* **Parallel Execution (`Promise.all()`):** Runs independent Promises concurrently and resolves with an array of all results, failing fast if any single Promise rejects.

## References

1. [MDN Web Docs: Using Promises (Chaining & Error Handling)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
2. [MDN Web Docs: Promise.prototype.then()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)
3. [MDN Web Docs: Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
4. [JavaScript.info: Promises Chaining](https://javascript.info/promise-chaining)
5. [JavaScript.info: Error Handling with Promises](https://javascript.info/promise-error-handling)