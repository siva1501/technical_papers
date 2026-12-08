# JavaScript Arrays and Array Utility Methods

JavaScript arrays come with a rich set of built-in methods for adding, removing, searching, transforming, and sorting data. Understanding whether a method mutates the original array and what it returns is crucial for writing bug-free code.

---

## A. Basic Array Methods

### 1. `Array.prototype.pop()`
* **What does it do?** Removes the **last** element from an array.
* **What does it return?** The removed element (or `undefined` if the array is empty).
* **Modifies original array?** **Yes (Mutates)**
* **When should we use it?** When implementing a LIFO (Last-In, First-Out) stack or when you need to remove and retrieve the final item of a list.

```javascript
const fruits = ["Apple", "Banana", "Cherry"];
const lastFruit = fruits.pop();

console.log(lastFruit); // "Cherry"
console.log(fruits);    // ["Apple", "Banana"]
```

### 2. `Array.prototype.push()`
* **What does it do?** Appends one or more elements to the **end** of an array.
* **What does it return?** The **new length** of the array.
* **Modifies original array?** **Yes (Mutates)**
* **When should we use it?** When building up an array dynamically by adding new items to the end.

```javascript
const fruits = ["Apple", "Banana"];
const newLength = fruits.push("Cherry", "Date");

console.log(newLength); // 4
console.log(fruits);    // ["Apple", "Banana", "Cherry", "Date"]
```

### 3. `Array.prototype.concat()`
* **What does it do?** Merges two or more arrays (or values) together.
* **What does it return?** A **new combined array**.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When combining lists without altering the source arrays (also commonly done today with the spread operator `[...arr1, ...arr2]`).

```javascript
const frontEnd = ["HTML", "CSS"];
const backEnd = ["Node", "SQL"];
const fullStack = frontEnd.concat(backEnd);

console.log(fullStack); // ["HTML", "CSS", "Node", "SQL"]
console.log(frontEnd);  // ["HTML", "CSS"] (unchanged)
```

### 4. `Array.prototype.slice(start, end)`
* **What does it do?** Extracts a shallow copy of a portion of an array from `start` index up to (but **not including**) `end` index.
* **What does it return?** A **new array** containing the extracted elements.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When cloning an array (`arr.slice()`) or extracting a subset (e.g., pagination) without modifying the original data.

```javascript
const letters = ["a", "b", "c", "d", "e"];
const sub = letters.slice(1, 4);

console.log(sub);     // ["b", "c", "d"]
console.log(letters); // ["a", "b", "c", "d", "e"] (unchanged)
```

### 5. `Array.prototype.splice(start, deleteCount, ...itemsToAdd)`
* **What does it do?** Changes the contents of an array by removing, replacing, or inserting elements at a specific index.
* **What does it return?** An **array containing the deleted elements** (or an empty array `[]` if nothing was removed).
* **Modifies original array?** **Yes (Mutates)**
* **When should we use it?** When you need to insert or delete items in the *middle* of an existing array in place. (For an immutable alternative in modern JS, use `toSpliced()`).

```javascript
const months = ["Jan", "March", "April", "June"];
// At index 1, delete 0 items, insert "Feb"
const removed = months.splice(1, 0, "Feb");

console.log(removed); // []
console.log(months);  // ["Jan", "Feb", "March", "April", "June"]
```

### 6. `Array.prototype.join(separator)`
* **What does it do?** Concatenates all elements of an array into a single string, separated by the specified `separator` (defaults to a comma `,`).
* **What does it return?** A **string**.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When formatting an array of words, tags, or URL segments into a readable string or CSV line.

```javascript
const words = ["JavaScript", "is", "awesome"];
const sentence = words.join(" ");

console.log(sentence); // "JavaScript is awesome"
console.log(words);    // ["JavaScript", "is", "awesome"]
```

### 7. `Array.prototype.flat(depth)`
* **What does it do?** Flattens nested sub-arrays up to the specified `depth` (defaults to `1`; pass `Infinity` to flatten all levels).
* **What does it return?** A **new flattened array**.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When working with nested arrays (e.g., grouped API responses or matrix data) that need to be normalized into a single-level list.

```javascript
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat());    // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2));   // [1, 2, 3, 4, 5, 6]
console.log(nested);           // [1, [2, 3], [4, [5, 6]]] (unchanged)
```

---

## B. Array Finding Methods

### 1. `Array.prototype.find(callback)`
* **What does it do?** Iterates through the array and checks each element against a testing function.
* **What does it return?** The **value of the first element** that passes the test (returns `true`), or `undefined` if no element matches.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When searching an array of **objects** for a specific record (e.g., finding a user by `id`).

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" }
];
const user = users.find((u) => u.id === 2);

console.log(user); // { id: 2, name: "Bob" }
```

### 2. `Array.prototype.indexOf(searchElement, fromIndex)`
* **What does it do?** Searches the array for an exact primitive value using strict equality (`===`).
* **What does it return?** The **first index** at which the element is found, or **`-1`** if it is not present.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When you need the exact numeric position of a primitive value (like a string or number) in an array.

```javascript
const roles = ["viewer", "editor", "admin"];
console.log(roles.indexOf("editor")); // 1
console.log(roles.indexOf("owner"));  // -1
```

### 3. `Array.prototype.includes(searchElement, fromIndex)`
* **What does it do?** Checks whether an array contains a certain primitive value (properly handles `NaN`, unlike `indexOf`).
* **What does it return?** A **boolean** (`true` or `false`).
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** Whenever you simply need a yes/no check for existence (much cleaner than checking `arr.indexOf(x) !== -1`).

```javascript
const allowedExt = [".jpg", ".png", ".webp"];
console.log(allowedExt.includes(".png")); // true
console.log(allowedExt.includes(".gif")); // false
```

### 4. `Array.prototype.findIndex(callback)`
* **What does it do?** Executes a testing function on each element until one returns `true`.
* **What does it return?** The **index of the first matching element**, or **`-1`** if none match.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When you need the index of an **object** or complex condition (for example, to pass that index into `splice()`).

```javascript
const tasks = [
  { id: 10, done: true },
  { id: 20, done: false }
];
const idx = tasks.findIndex((task) => !task.done);

console.log(idx); // 1
```

---

## C. Higher-Order Array Methods

Higher-order methods accept a callback function as an argument to operate on array elements.

### 1. `Array.prototype.forEach(callback)`
* **What does it do?** Executes a provided function once for each array element in order.
* **What does it return?** Always **`undefined`**.
* **Modifies original array?** **No** (though your callback code *could* mutate elements manually).
* **When should we use it?** Strictly for **side effects** (e.g., logging to console, saving to a database, updating DOM elements) when you do not need a new array back.

```javascript
const prices = [10, 20, 30];
prices.forEach((price) => console.log(`$${price}`));
```

### 2. `Array.prototype.filter(callback)`
* **What does it do?** Tests every element against a predicate function that returns `true` or `false`.
* **What does it return?** A **new array** containing only the elements for which the callback returned a truthy value (or `[]` if none matched).
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When selecting a subset of items matching specific criteria (e.g., active users, in-stock products).

```javascript
const scores = [45, 82, 91, 60, 74];
const passing = scores.filter((score) => score >= 70);

console.log(passing); // [82, 91, 74]
console.log(scores);  // [45, 82, 91, 60, 74] (unchanged)
```

### 3. `Array.prototype.map(callback)`
* **What does it do?** Transforms every element in an array by passing it through a callback function.
* **What does it return?** A **new array of the exact same length** containing the transformed results.
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** Whenever you want to convert data from one shape/format to another 1-to-1 (e.g., extracting names from user objects, applying tax to prices, rendering UI lists).

```javascript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map((num) => num * 2);

console.log(doubled); // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4] (unchanged)
```

### 4. `Array.prototype.reduce(callback, initialValue)`
* **What does it do?** Executes a reducer callback `(accumulator, currentValue)` on each element to fold the array down into a single accumulated output.
* **What does it return?** The **single accumulated value** (can be a number, string, object, or another array).
* **Modifies original array?** **No (Immutable)**
* **When should we use it?** When calculating totals/averages, grouping items into an object/dictionary, or flattening complex data structures. *(Always provide an `initialValue` to avoid errors on empty arrays).*

```javascript
const cart = [
  { item: "Book", price: 15 },
  { item: "Pen", price: 5 },
  { item: "Bag", price: 30 }
];

const totalCost = cart.reduce((sum, product) => sum + product.price, 0);
console.log(totalCost); // 50
```

### 5. `Array.prototype.sort(compareFn)`
* **What does it do?** Sorts the elements of an array in place. **Warning:** By default (without a `compareFn`), it converts elements to strings and sorts alphabetically (UTF-16 order), meaning `[10, 2]` sorts as `[10, 2]`!
* **What does it return?** A **reference to the same sorted original array**.
* **Modifies original array?** **Yes (Mutates)** — *(Use `[...arr].sort()` or ES2023 `arr.toSorted()` to avoid mutating).*
* **When should we use it?** When ordering lists alphabetically, numerically, or by object properties.

```javascript
const nums = [10, 2, 30, 5];

// Numeric ascending sort
nums.sort((a, b) => a - b);
console.log(nums); // [2, 5, 10, 30]

// Safe immutable sort using spread syntax
const desc = [...nums].sort((a, b) => b - a);
console.log(desc); // [30, 10, 5, 2]
```

---

## D. Advanced Array Concepts

### 1. Array Methods Chaining
Because immutable array methods like `.filter()`, `.map()`, and `.slice()` return a **new array**, you can chain them together sequentially to build clean, readable data pipelines without temporary variables.

```javascript
const orders = [
  { id: 1, status: "delivered", amount: 50 },
  { id: 2, status: "pending",   amount: 120 },
  { id: 3, status: "delivered", amount: 80 }
];

// Pipeline: Filter delivered orders -> Extract amounts -> Sum total
const deliveredRevenue = orders
  .filter((order) => order.status === "delivered")
  .map((order) => order.amount)
  .reduce((total, amount) => total + amount, 0);

console.log(deliveredRevenue); // 130
```

> **Note:** You cannot chain after `.forEach()` (returns `undefined`) or after `.reduce()` unless the reduced value is itself an array.

---

### 2. Mutable vs. Immutable Array Methods

Understanding mutation is vital—especially in modern frameworks like React or Redux, where mutating state directly prevents UI re-renders and introduces subtle bugs.

| Mutable Methods (Modify Original) | Immutable Methods (Return New Copy/Value) |
| :--- | :--- |
| `push()`, `pop()` | `concat()` |
| `shift()`, `unshift()` | `slice()` |
| `splice()` | `map()`, `filter()`, `reduce()` |
| `sort()`, `reverse()` | `flat()`, `flatMap()` |
| `fill()` | `find()`, `findIndex()`, `includes()`, `indexOf()`, `join()` |
| *(ES2023 Immutable Equivalents)* | `toSpliced()`, `toSorted()`, `toReversed()`, `with()` |

---

### 3. When to Use `forEach()` vs. `map()`, `filter()`, and `reduce()`

Choosing the right method signals your exact intent to anyone reading your code:

1. **Use `map()` when:** You want to **transform** every element in an array into a new array of the **exact same length**.
   * *Anti-pattern:* Using `forEach()` to push transformed items into an external empty array.
2. **Use `filter()` when:** You want to **select a subset** of elements based on a condition, resulting in a new array that is **shorter or equal in length**.
3. **Use `reduce()` when:** You want to **derive a single combined value** (a sum, count, grouped object, etc.) from all elements in the array.
4. **Use `forEach()` when:** You **do not want a new array** returned, and you are simply performing an external action (side effect) for each item—such as logging, sending analytics, or mutating DOM nodes.

## When to Use `forEach()` vs `map()`, `filter()`, and `reduce()`

Choosing the right array method makes your intent immediately clear:

* **Use `.forEach()`** only when you want to perform a **side effect** for each item (such as printing to the console or saving to a database) and do **not** need a new array back.
* **Use `.map()`** when you want to **transform** every element into a new array of the exact same length.
* **Use `.filter()`** when you want to **select** a subset of elements that pass a condition.
* **Use `.reduce()`** when you want to **combine** all elements into a single value (like a sum, average, or summary object).

```javascript
const matchScores = [15, 42, 8, 67, 30];

// forEach: side effect only (returns undefined)
matchScores.forEach((score) => {
  console.log(`Recorded score: ${score}`);
});

// filter: select scores above 25 -> [42, 67, 30]
const goodScores = matchScores.filter((score) => score > 25);

// map: double each score -> [30, 84, 16, 134, 60]
const doubledScores = matchScores.map((score) => score * 2);

// reduce: sum all scores -> 162
const totalRuns = matchScores.reduce((total, score) => total + score, 0);
```

---

## Array Methods Chaining

Because methods like `.filter()`, `.map()`, and `.sort()` return a new array, you can chain them together back-to-back to build clean data-processing pipelines without creating temporary variables.

```javascript
const players = [
  { name: "Virat", runs: 82, isOut: false },
  { name: "Rohit", runs: 45, isOut: true },
  { name: "Hardik", runs: 34, isOut: false },
  { name: "Gill", runs: 12, isOut: true }
];

// Find not-out batters, format their summary strings, and join them
const notOutSummaries = players
  .filter((player) => !player.isOut)
  .map((player) => `${player.name} (${player.runs}*)`)
  .join(", ");

console.log(notOutSummaries); // "Virat (82*), Hardik (34*)"
```

*Tip: Always make sure every method in the chain returns an array before calling another array method on it (for example, `.reduce()` or `.join()` must come at the end since they return a single value or string).*