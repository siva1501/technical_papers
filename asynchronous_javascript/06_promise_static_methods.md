# Promise Static Methods

## 1. What is `Promise.resolve()`?

* **Instant Fulfilled Promise:** `Promise.resolve(value)` is a static helper method that creates and returns a Promise that is **already fulfilled** with the given value.
* **Why It Exists:** Sometimes a function is expected to return a Promise, even when the data is already available locally (for example, from a memory cache) without needing a real network request. `Promise.resolve()` wraps that immediate value into a Promise so callers can consistently use `.then()` or `await`.
* **Pass-Through Behavior:** If you pass an existing Promise into `Promise.resolve(existingPromise)`, it simply returns that exact same Promise untouched.

### Code Example:

```javascript
const cache = { user_1: { id: 1, name: "Alice" } };

function getUser(id) {
    if (cache[`user_${id}`]) {
        // Return an already-resolved Promise immediately from cache
        return Promise.resolve(cache[`user_${id}`]);
    }
    return fetch(`/api/users/${id}`).then((res) => res.json());
}

getUser(1).then((user) => console.log("User:", user));
```

## 2. What is `Promise.reject()`?

* **Instant Rejected Promise:** `Promise.reject(reason)` creates and returns a Promise that is **already rejected** with the specified error reason.
* **Best Practice:** Always pass an `Error` object (e.g., `Promise.reject(new Error("Invalid input"))`) rather than a plain string so you preserve the debugging stack trace.
* **Why It Exists:** Useful for failing early when input validation fails before starting an expensive asynchronous operation, or when writing unit tests for error handling.

### Code Example:

```javascript
function divideAsync(a, b) {
    if (b === 0) {
        return Promise.reject(new Error("Cannot divide by zero!"));
    }
    return Promise.resolve(a / b);
}

divideAsync(10, 0)
    .then((result) => console.log("Result:", result))
    .catch((err) => console.error("Error:", err.message));
```

## 3. What is `Promise.all()`?

* **"All or Nothing" Parallel Execution:** `Promise.all(iterable)` takes an array (or iterable) of Promises and runs them concurrently. It returns a single Promise that fulfills **only when every single input Promise fulfills**.
* **Preserves Array Order:** The resolved value is an array of results matching the exact order of the input array, regardless of which Promise finished first.
* **Short-Circuits on First Failure (Fail-Fast):** If **even one** Promise rejects, `Promise.all()` immediately rejects with that error and ignores the rest.

### Code Example:

```javascript
const p1 = Promise.resolve("User Profile");
const p2 = new Promise((resolve) => setTimeout(() => resolve("Order History"), 1000));
const p3 = Promise.resolve("Account Settings");

Promise.all([p1, p2, p3])
    .then((results) => {
        console.log("All loaded:", results); // ["User Profile", "Order History", "Account Settings"]
    })
    .catch((error) => {
        console.error("One failed, aborting all:", error);
    });
```

> **Human Analogy:** Imagine a **group road trip** where three cars must arrive at the destination before the event starts. If all three arrive, the trip succeeds; if **even one car breaks down**, the entire group cancels the plan immediately.

## 4. What is `Promise.allSettled()`?

* **"Wait for Everything, Never Short-Circuit":** `Promise.allSettled(iterable)` runs multiple Promises in parallel and waits until **every single Promise has settled** (either fulfilled or rejected).
* **Never Rejects:** Unlike `Promise.all()`, `Promise.allSettled()` almost never rejects—it always fulfills with an array of outcome objects describing what happened to each Promise:
  * If fulfilled: `{ status: "fulfilled", value: result }`
  * If rejected: `{ status: "rejected", reason: error }`
* **Why It Exists:** Ideal when running independent batch jobs (like sending 10 emails or loading 5 independent dashboard widgets) where one failure should **not** stop the others from reporting their results.

### Code Example:

```javascript
const tasks = [
    Promise.resolve("Email 1 sent"),
    Promise.reject(new Error("Email 2 bounced")),
    Promise.resolve("Email 3 sent")
];

Promise.allSettled(tasks).then((outcomes) => {
    outcomes.forEach((outcome, index) => {
        if (outcome.status === "fulfilled") {
            console.log(`Task ${index + 1} succeeded:`, outcome.value);
        } else {
            console.log(`Task ${index + 1} failed:`, outcome.reason.message);
        }
    });
});
```

> **Human Analogy:** Imagine grading a **classroom exam**. Even if two students fail, the teacher still waits for every student to finish and hands back a complete report card showing who passed and who failed.

## 5. What is `Promise.any()`?

* **"First Success Wins":** `Promise.any(iterable)` takes an array of Promises and fulfills as soon as **the very first Promise fulfills**, ignoring any earlier rejections.
* **When It Rejects (`AggregateError`):** It only rejects if **every single Promise** in the array rejects, throwing a special `AggregateError` containing an array of all rejection reasons.
* **Why It Exists:** Perfect for requesting the same resource from multiple redundant servers or mirrors—whichever server responds successfully first wins.

### Code Example:

```javascript
const slowServer = new Promise((resolve) => setTimeout(() => resolve("Data from Slow Server"), 2000));
const brokenServer = Promise.reject(new Error("Server 2 is down"));
const fastServer = new Promise((resolve) => setTimeout(() => resolve("Data from Fast Server"), 500));

Promise.any([slowServer, brokenServer, fastServer])
    .then((firstSuccess) => {
        console.log("Winner:", firstSuccess); // Outputs: "Winner: Data from Fast Server"
    })
    .catch((aggError) => {
        console.error("All servers failed:", aggError.errors);
    });
```

> **Human Analogy:** Calling **three different pizza shops** at the same time—one doesn't answer (rejects), one takes 45 minutes, and one answers in 10 seconds and takes your order. You go with the first shop that says "Yes!"

## 6. What is `Promise.race()`?

* **"First to Cross the Finish Line (Win or Lose)":** `Promise.race(iterable)` settles as soon as **the very first Promise settles**—whether that first Promise **fulfills OR rejects**.
* **Key Difference from `Promise.any()`:** `Promise.any()` waits for the first *success*, whereas `Promise.race()` reacts to the first *settlement* of any kind (even if the fastest Promise is a failure).
* **Why It Exists:** Most commonly used to enforce **request timeouts**—racing a network `fetch()` against a timer Promise that rejects after 5 seconds.

### Code Example:

```javascript
const fetchData = new Promise((resolve) => setTimeout(() => resolve("API Data Loaded"), 3000));
const timeout = new Promise((_, reject) => setTimeout(() => reject(new Error("Request timed out!")), 1000));

Promise.race([fetchData, timeout])
    .then((result) => console.log("Success:", result))
    .catch((err) => console.error("Race lost:", err.message)); // Outputs: "Race lost: Request timed out!"
```

> **Human Analogy:** A **100-meter sprint** where the race ends the exact millisecond the first runner crosses the finish line—whether they cross triumphantly (fulfilled) or trip and fall across the line (rejected).

## Summary

* **`Promise.resolve(val)`:** Returns an immediately fulfilled Promise with `val`.
* **`Promise.reject(err)`:** Returns an immediately rejected Promise with `err`.
* **`Promise.all([...])`:** Waits for **all** Promises to fulfill; rejects immediately if **any one** fails.
* **`Promise.allSettled([...])`:** Waits for **all** Promises to finish (pass or fail) and returns an array of `{ status, value/reason }` objects.
* **`Promise.any([...])`:** Resolves with the **first fulfilled** Promise; rejects with an `AggregateError` only if **all** Promises fail.
* **`Promise.race([...])`:** Settles immediately with the result or error of whichever Promise finishes **first**.

## References

1. [MDN Web Docs: Promise Static Methods Overview](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#static_methods)
2. [MDN Web Docs: Promise.resolve()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)
3. [MDN Web Docs: Promise.reject()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/reject)
4. [MDN Web Docs: Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
5. [MDN Web Docs: Promise.allSettled()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
6. [MDN Web Docs: Promise.any()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/any)
7. [MDN Web Docs: Promise.race()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race)