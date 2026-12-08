# Promisification

## 1. What is Promisification?

* **Definition:** **Promisification** is the process of converting an older, callback-based asynchronous function into a modern function that returns a **Promise**.
* **Why It Exists:** Many legacy JavaScript libraries and built-in Node.js APIs were written before Promises (ES6) and `async/await` (ES8) existed, meaning they rely on error-first callbacks (`(err, result) => ...`). Promisification wraps those older functions so you can consume them cleanly using `.then()`, `.catch()`, and `async/await`.
* **No Logic Change:** Promisification does **not** change what the underlying function actually does—it simply wraps it in a modern Promise interface.

> **Human Analogy:** Think of **Promisification** like a **travel power adapter**. Your older appliance (the callback function) still works fine, and your modern wall outlet (`.then()` / `async/await`) provides clean power—you just place a small adapter in between so they connect seamlessly without rewiring the appliance.

## 2. How Do You Convert an Asynchronous Callback-Based Function into a Promise-Based Function?

To promisify any callback-based function manually, follow this three-step blueprint:

1. **Create a Wrapper Function:** Define a new function that accepts the same normal input arguments (excluding the callback).
2. **Return `new Promise((resolve, reject) => ...)`:** Inside the wrapper, immediately return a new Promise object.
3. **Map the Callback to `resolve` and `reject`:** Call the original callback-based function inside the Promise executor, passing a custom callback that calls `reject(err)` if an error occurs, or `resolve(data)` if it succeeds.

### Code Example (Manual Promisification):

```javascript
// 1. Original older callback-based function (Error-First Callback style)
function getUserFromLegacyDB(userId, callback) {
    setTimeout(() => {
        if (userId <= 0) {
            callback(new Error("Invalid User ID"), null);
        } else {
            callback(null, { id: userId, name: "Alice" });
        }
    }, 1000);
}

// 2. Promisified wrapper function
function getUserPromise(userId) {
    return new Promise((resolve, reject) => {
        getUserFromLegacyDB(userId, (err, user) => {
            if (err) {
                reject(err); // Pass error to .catch() / try-catch
            } else {
                resolve(user); // Pass data to .then() / await
            }
        });
    });
}

// 3. Consuming the newly promisified function with async/await
async function run() {
    try {
        const user = await getUserPromise(101);
        console.log("Loaded User:", user);
    } catch (error) {
        console.error("Failed:", error.message);
    }
}

run();
```

### Bonus: Automatic Promisification in Node.js (`util.promisify`)

In Node.js, you do not even have to write the `new Promise` wrapper manually for standard `(err, result)` functions. Node's built-in `util` module includes `util.promisify()` to convert them automatically:

```javascript
const util = require("util");
const getUserAutoPromise = util.promisify(getUserFromLegacyDB);
```

## 3. How Do You Convert `setTimeout()` into a Promise-Based Function?

* **Why Promisify `setTimeout()`?** By default, `setTimeout(callback, delay)` uses a callback and cannot be paused directly with `await`. Wrapping it in a Promise creates a clean, reusable `delay()` or `sleep()` utility function.
* **No Rejection Needed:** A timer does not normally fail, so you only pass `resolve` directly as the callback to `setTimeout`.

### Code Example:

```javascript
// Promisified setTimeout helper
function delay(ms) {
    return new Promise((resolve) => {
        setTimeout(resolve, ms);
    });
}

// Usage with .then()
delay(2000).then(() => {
    console.log("2 seconds have passed!");
});

// Usage with async/await (Clean pause without blocking the main thread)
async function countdown() {
    console.log("3...");
    await delay(1000);
    console.log("2...");
    await delay(1000);
    console.log("1...");
    await delay(1000);
    console.log("Go!");
}

countdown();
```

## 4. How Do You Convert `fs.readFile()` into a Promise-Based Function?

In Node.js, the traditional `fs.readFile(path, encoding, callback)` uses an error-first callback. There are **three ways** to work with `fs.readFile()` as a Promise:

### Method 1: Manual Wrapper (`new Promise`)

Great for understanding how Promisification works under the hood:

```javascript
const fs = require("fs");

function readFilePromise(filePath, encoding = "utf8") {
    return new Promise((resolve, reject) => {
        fs.readFile(filePath, encoding, (err, data) => {
            if (err) {
                reject(err);
            } else {
                resolve(data);
            }
        });
    });
}

// Consuming it
readFilePromise("notes.txt")
    .then((content) => console.log("File Content:", content))
    .catch((err) => console.error("Error reading file:", err.message));
```

### Method 2: Using Node's `util.promisify()`

Converts `fs.readFile` into a Promise-returning function in a single line:

```javascript
const fs = require("fs");
const util = require("util");

const readFileAsync = util.promisify(fs.readFile);

async function displayFile() {
    try {
        const content = await readFileAsync("notes.txt", "utf8");
        console.log("File Content:", content);
    } catch (err) {
        console.error("Error reading file:", err.message);
    }
}
```

### Method 3: Native `fs/promises` API (Modern Standard)

Modern Node.js versions already include built-in Promise versions of all file system methods via `fs/promises` (or `require("fs").promises`), so no manual conversion is needed in production code:

```javascript
const fs = require("fs/promises");

async function displayFileModern() {
    try {
        const content = await fs.readFile("notes.txt", "utf8");
        console.log("File Content:", content);
    } catch (err) {
        console.error("Error reading file:", err.message);
    }
}
```

## Summary

* **Promisification:** Wrapping an older callback-based function inside a `new Promise()` so it returns a Promise instead of requiring a callback.
* **Manual Blueprint:** Return `new Promise((resolve, reject) => ...)`, call the legacy function inside it, and map errors to `reject(err)` and results to `resolve(data)`.
* **Promisifying `setTimeout()`:** Wrap `setTimeout(resolve, ms)` inside a Promise to create a clean `await delay(ms)` helper.
* **Promisifying `fs.readFile()`:** Can be done manually via `new Promise()`, automatically via Node's `util.promisify(fs.readFile)`, or natively via `require("fs/promises")`.

## References

1. [JavaScript.info: Promisification](https://javascript.info/promisify)
2. [Node.js Documentation: util.promisify()](https://nodejs.org/api/util.html#utilpromisifyoriginal)
3. [Node.js Documentation: File System Promises API (`fs/promises`)](https://nodejs.org/api/fs.html#promises-api)
4. [MDN Web Docs: Promise() Constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)