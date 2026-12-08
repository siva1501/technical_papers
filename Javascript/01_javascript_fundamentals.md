# JavaScript Fundamentals

Understanding the core building blocks of JavaScript is essential for writing clean, predictable, and bug-free code. Below is a detailed breakdown of foundational JavaScript concepts.

---

## 1. Different Data Types in JavaScript

JavaScript is a dynamically typed language, meaning variables do not have fixed types—the values assigned to them do. Data types in JavaScript are divided into two categories: **Primitive** and **Non-Primitive (Reference)**.

### Primitive Data Types (Immutable, stored by value)
1. **String:** Represents textual data.
   ```javascript
   let name = "Alice";
   ```
2. **Number:** Represents both integer and floating-point numbers (includes `Infinity`, `-Infinity`, and `NaN`).
   ```javascript
   let age = 25;
   let price = 19.99;
   ```
3. **BigInt:** Represents integers with arbitrary precision (larger than $2^{53} - 1$).
   ```javascript
   let largeNumber = 9007199254740991n;
   ```
4. **Boolean:** Represents logical entities: `true` or `false`.
   ```javascript
   let isActive = true;
   ```
5. **Undefined:** A variable that has been declared but has not yet been assigned a value.
   ```javascript
   let user; // undefined
   ```
6. **Null:** Represents the intentional absence of any object value.
   ```javascript
   let data = null;
   ```
7. **Symbol:** Represents a unique and immutable identifier, often used as object keys.
   ```javascript
   let id = Symbol("id");
   ```

### Non-Primitive Data Types (Mutable, stored by reference)
1. **Object:** Collections of key-value pairs (includes plain objects, arrays, functions, dates, etc.).
   ```javascript
   let person = { name: "Bob", age: 30 };
   let colors = ["red", "green", "blue"]; // Arrays are technically objects
   ```

---

## 2. Truthy and Falsy Values

In JavaScript, values are automatically converted (coerced) to a boolean (`true` or `false`) when evaluated in a boolean context, such as an `if` statement or a logical operation.

### Falsy Values
There are **only 8 falsy values** in JavaScript. Everything else is truthy.
1. `false`
2. `0` (zero)
3. `-0` (negative zero)
4. `0n` (BigInt zero)
5. `""`, `''`, `` `` (empty string)
6. `null`
7. `undefined`
8. `NaN` (Not a Number)

### Truthy Values
Any value not on the falsy list is considered **truthy**, including:
* Non-empty strings (even `"false"` or `"0"`)
* Non-zero numbers (e.g., `42`, `-1`)
* Empty arrays (`[]`)
* Empty objects (`{}`)
* Functions (`function() {}`)

```javascript
if ("0") {
  console.log("This runs because '0' is a non-empty string (truthy).");
}

if (0) {
  console.log("This will NOT run because 0 is falsy.");
}
```

---

## 3. Difference Between `null` and `undefined`

While both represent "no value," they serve different purposes in JavaScript:

| Feature | `undefined` | `null` |
| :--- | :--- | :--- |
| **Meaning** | A variable has been declared, but no value has been assigned yet. | An intentional assignment representing "no value" or "empty." |
| **Who sets it?** | Typically set automatically by the JavaScript engine. | Explicitly set by the developer. |
| **Type (`typeof`)** | `"undefined"` | `"object"` (a historic bug in JS that remains for compatibility). |
| **JSON Serialization** | Omitted when converting an object to JSON (`JSON.stringify`). | Preserved as `null` when converting to JSON. |

```javascript
let a;
console.log(a); // undefined

let b = null;
console.log(b); // null
```

---

## 4. Difference Between `==` and `===`

Both operators compare two values for equality, but they handle data types differently.

### `==` (Loose Equality)
* Compares values **after** performing **type coercion** (converting one or both values to a common type).
* Can lead to unexpected results.

```javascript
console.log(5 == "5");        // true (string "5" is coerced to number 5)
console.log(0 == false);      // true (false is coerced to 0)
console.log(null == undefined); // true (special rule in JS)
```

### `===` (Strict Equality)
* Compares both **value and data type** without performing type coercion.
* If the types are different, it immediately returns `false`.
* **Best Practice:** Always default to `===` to prevent subtle bugs.

```javascript
console.log(5 === "5");        // false (number vs. string)
console.log(0 === false);      // false (number vs. boolean)
console.log(null === undefined); // false (different types)
```

---

## 5. Why Using `value === undefined` is Better Than Using `!value`

Using `!value` (logical NOT) checks if a variable is **falsy**, not just `undefined`. If `0`, `false`, or an empty string `""` are valid values for your variable, `!value` will mistakenly treat them as missing.

### The Problem with `!value`
Imagine a function that accepts a count of items. `0` is a valid count.

```javascript
function processItems(count) {
  if (!count) {
    console.log("Count is missing!");
    return;
  }
  console.log(`Processing ${count} items.`);
}

processItems(0); // Output: "Count is missing!" (BUG!)
```

### The Solution: `value === undefined`
By explicitly checking `value === undefined` (or `value === undefined || value === null`), you ensure valid falsy values like `0`, `""`, or `false` are not ignored.

```javascript
function processItems(count) {
  if (count === undefined) {
    console.log("Count is missing!");
    return;
  }
  console.log(`Processing ${count} items.`);
}

processItems(0); // Output: "Processing 0 items." (Correct!)
```

---

## 6. Different Methods of `console`

The `console` object provides access to the browser's or Node.js's debugging console. Using specialized console methods helps categorize output and makes debugging much faster.

### `console.log()`
Used for general-purpose logging of variables, messages, and objects.
```javascript
console.log("User logged in:", { id: 101, username: "dev_jane" });
```

### `console.error()`
Outputs an error message. In browsers, this is styled in red, includes a stack trace, and can be filtered specifically under the "Errors" tab in DevTools.
```javascript
console.error("Failed to fetch user data: Network timeout.");
```

### `console.info()`
Outputs informational messages. Functionally similar to `console.log()`, though some browsers display a small "i" icon next to it and allow filtering by "Info" level.
```javascript
console.info("Application initialized on port 3000.");
```

### `console.warn()`
Outputs a warning message. In browsers, this is typically highlighted in yellow with a warning icon, indicating a potential issue that doesn't break execution (e.g., deprecated API usage).
```javascript
console.warn("API v1 is deprecated. Please migrate to API v2.");
```

### `console.table()`
Displays tabular data (arrays of objects or objects with key-value pairs) as a clean, sortable table in the console, making large datasets much easier to read.
```javascript
const users = [
  { id: 1, name: "Alice", role: "Admin" },
  { id: 2, name: "Bob", role: "Editor" },
  { id: 3, name: "Charlie", role: "Viewer" }
];

console.table(users);
```
## Strict Equality (`===`) vs Loose Equality (`==`)

JavaScript provides two equality operators to compare values:

* **`===` (Strict Equality):** Compares both the **value** and the **data type** without converting types. Always prefer `===` to avoid unexpected bugs.
* **`==` (Loose Equality):** Converts operands to a matching type (type coercion) before comparing values.

```javascript
console.log(5 === "5");      // false (number vs string)
console.log(5 == "5");       // true (string "5" is converted to number 5)

console.log(0 === false);    // false
console.log(0 == false);     // true

console.log(null === undefined); // false
console.log(null == undefined);  // true
```

---

## `null` vs `undefined`

Both represent the absence of a value, but they are used differently:

* **`undefined`:** Automatically assigned by JavaScript when a variable is declared without a value, a function has no `return` statement, or an object property does not exist.
* **`null`:** Intentionally assigned by the developer to represent an empty or unknown value.

```javascript
let playerTeam;
console.log(playerTeam); // undefined (not assigned yet)

let selectedCaptain = null;
console.log(selectedCaptain); // null (intentionally empty)

console.log(typeof undefined); // "undefined"
console.log(typeof null);      // "object" (a well-known legacy quirk in JavaScript)
```

---

## Why `value === undefined` Is Better Than `!value`

Using `!value` checks whether a value is **falsy** (`false`, `0`, `""`, `null`, `undefined`, `NaN`). If `0` or an empty string `""` is a valid input, `!value` will accidentally treat it as missing.

```javascript
function printRuns(runs) {
  // Buggy check: treats 0 runs as missing!
  if (!runs) {
    console.log("No runs recorded");
    return;
  }
  console.log(`Runs scored: ${runs}`);
}

printRuns(0); // Prints "No runs recorded" (Bug!)

function printRunsSafely(runs) {
  // Accurate check: only triggers when runs is actually undefined
  if (runs === undefined) {
    console.log("No runs recorded");
    return;
  }
  console.log(`Runs scored: ${runs}`);
}

printRunsSafely(0); // Prints "Runs scored: 0"
```

---

## Console Methods

The built-in `console` object provides several methods for logging and debugging different kinds of output:

* **`console.log()`:** Prints general messages and variable values.
* **`console.info()`:** Prints informational messages.
* **`console.warn()`:** Prints warning messages (highlighted in yellow in browser DevTools).
* **`console.error()`:** Prints error messages to `stderr` (highlighted in red with a stack trace).
* **`console.table()`:** Displays arrays or objects in a clean, readable table format.

```javascript
const squad = [
  { name: "Virat", role: "Batsman" },
  { name: "Bumrah", role: "Bowler" }
];

console.log("Match initialized");
console.info("Overs per innings: 20");
console.warn("Rain forecast in 30 minutes");
console.error("Failed to fetch live scorecard");
console.table(squad);
```