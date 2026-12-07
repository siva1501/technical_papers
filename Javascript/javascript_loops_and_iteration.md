# JavaScript Loops and Iteration

Loops allow you to execute a block of code repeatedly until a specified condition is met, making it easy to process collections of data like arrays, strings, and objects.

## 1. `for` Loop with Numbers

The classic `for` loop is ideal when you know the exact number of iterations in advance or need direct access to a numeric counter/index.

### Syntax:
```javascript
for (initialization; condition; increment/decrement) {
  // Code to execute on each iteration
}
```

### Example:
```javascript
// Counting from 0 to 4
for (let i = 0; i < 5; i++) {
  console.log(`Iteration number: ${i}`);
}

// Looping through an array using its numeric index
const fruits = ["Apple", "Banana", "Cherry"];
for (let i = 0; i < fruits.length; i++) {
  console.log(`${i}: ${fruits[i]}`);
}
```
* **Control Keywords:** Supports `break` (exits the loop immediately) and `continue` (skips the current iteration and moves to the next).

---

## 2. `for...in` Loop

The `for...in` loop iterates over all **enumerable property keys (names)** of an object (including inherited enumerable properties).

### Example:
```javascript
const user = {
  name: "Alice",
  role: "Developer",
  age: 28
};

for (const key in user) {
  console.log(`${key}: ${user[key]}`);
}
// Output:
// name: Alice
// role: Developer
// age: 28
```

> **Best Practice:** Avoid using `for...in` on **arrays**. It iterates over keys as strings (`"0"`, `"1"`, etc.), does not guarantee order in all edge cases, and will also pick up any custom properties added to the array object. Use `for...of` or `.forEach()` for arrays instead.

---

## 3. `for...of` Loop (ES6)

The `for...of` loop iterates directly over the **values** of any **iterable object**—such as Arrays, Strings, Maps, Sets, and NodeLists.

### Examples:
```javascript
// Iterating over an Array
const colors = ["Red", "Green", "Blue"];
for (const color of colors) {
  console.log(color);
}
// Output: Red, Green, Blue

// Iterating over a String
const word = "Code";
for (const char of word) {
  console.log(char);
}
// Output: C, o, d, e
```
* **Note:** Plain JavaScript objects (`{ a: 1, b: 2 }`) are **not** iterable by default, so using `for...of` directly on a plain object throws a `TypeError` (use `Object.keys()`, `Object.values()`, or `Object.entries()` with `for...of` instead).
* Supports `break`, `continue`, and `await` inside `async` functions.

---

## 4. `forEach()`

`forEach()` is a built-in **Array method** that executes a provided callback function once for each element in an array in ascending index order.

### Syntax & Example:
```javascript
const numbers = [10, 20, 30];

numbers.forEach((value, index, array) => {
  console.log(`Index ${index}: ${value}`);
});
// Output:
// Index 0: 10
// Index 1: 20
// Index 2: 30
```

### Important Limitations of `forEach()`:
1. **Cannot stop early:** You **cannot** use `break` or `continue` inside `.forEach()`. Using `return` only skips the current callback iteration (like `continue`), not the entire loop.
2. **Always returns `undefined`:** Unlike `.map()`, `.forEach()` is strictly for side effects and cannot be chained to return a new array.
3. **Not `async/await` friendly:** `.forEach()` does not wait for Promises inside `async` callbacks to resolve before moving to the next element.

---

## 5. `while` Loop

The `while` loop repeats a block of code **as long as a specified condition evaluates to `true`**. It is best used when you don't know ahead of time how many iterations will be needed.

### Example:
```javascript
let attempts = 0;
let isConnected = false;

while (!isConnected && attempts < 3) {
  attempts++;
  console.log(`Connection attempt #${attempts}...`);
  if (attempts === 2) {
    isConnected = true;
    console.log("Connected!");
  }
}
```

### Related: `do...while` Loop
A variation that executes the code block **at least once** before checking the condition:
```javascript
let count = 5;
do {
  console.log(`Count is: ${count}`); // Runs once even though count < 3 is false
  count++;
} while (count < 3);
```

> **Warning:** Always ensure the condition inside a `while` loop eventually becomes `false`, otherwise you will create an **infinite loop** that freezes your browser or crashes your Node.js process.

---

## 6. Differences Between Different Types of Loops

| Loop Type | Best Used For | What It Iterates Over | Supports `break` / `continue`? | Works with `async/await`? |
| :--- | :--- | :--- | :--- | :--- |
| **`for` (numeric)** | Known iteration counts, custom step increments, or reverse loops | Numeric index/counter | Yes | Yes |
| **`for...in`** | Inspecting keys/properties of plain Objects | Enumerable **keys** (property names) | Yes | Yes |
| **`for...of`** | Cleanly reading values from Arrays, Strings, Sets, Maps | Iterable **values** | Yes | Yes |
| **`.forEach()`** | Functional-style array iteration when you need both value & index | Array elements (`value`, `index`, `array`) | **No** (`return` acts like `continue`) | **No** (does not await promises) |
| **`while`** | Unknown iteration counts driven by a dynamic condition | Runs until condition is `false` | Yes | Yes |

### Quick Rule of Thumb:
* Looping over **Object properties**? $\rightarrow$ Use `for...in` (or `Object.entries()` with `for...of`).
* Looping over **Array values**? $\rightarrow$ Use `for...of` (or `.forEach()` if you don't need `break` or `await`).
* Need a **custom counter** or stepping backwards? $\rightarrow$ Use a standard `for` loop.
* Looping until a **condition changes**? $\rightarrow$ Use a `while` loop.