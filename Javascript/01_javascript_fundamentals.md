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