# JavaScript Objects and Object Utility Methods

Objects are collections of key-value pairs used to store structured data and complex entities in JavaScript. Understanding built-in `Object` methods, destructuring, and immutability patterns is essential for modern JavaScript development.

## 1. `Object.keys()`

* **What does it do?** Extracts all enumerable own property names (keys) of an object.
* **What does it return?** An **Array of strings** representing the object's keys.

```javascript
const user = {
  id: 101,
  username: "coder_jane",
  role: "Admin"
};

const keys = Object.keys(user);
console.log(keys); // ["id", "username", "role"]
```

* **When to use it?** When you need to check how many properties an object has (`Object.keys(obj).length`) or loop through its keys using array methods like `.forEach()` or `.map()`.

## 2. `Object.values()`

* **What does it do?** Extracts all enumerable own property values of an object.
* **What does it return?** An **Array** containing the object's values.

```javascript
const scores = {
  math: 92,
  science: 88,
  history: 95
};

const values = Object.values(scores);
console.log(values); // [92, 88, 95]

// Example: Calculating the sum of all values
const total = Object.values(scores).reduce((sum, val) => sum + val, 0);
console.log(total); // 275
```

## 3. `Object.entries()`

* **What does it do?** Converts an object's enumerable key-value pairs into an array of `[key, value]` pairs.
* **What does it return?** A **nested Array** of `[key, value]` tuples.

```javascript
const product = {
  name: "Laptop",
  price: 1200,
  inStock: true
};

const entries = Object.entries(product);
console.log(entries);
// [ ["name", "Laptop"], ["price", 1200], ["inStock", true] ]

// Great for iterating with for...of and destructuring:
for (const [key, value] of Object.entries(product)) {
  console.log(`${key}: ${value}`);
}
```

> **Tip:** You can convert an array of `[key, value]` pairs back into an object using `Object.fromEntries(entries)`.

## 4. `Object.assign(target, ...sources)`

* **What does it do?** Copies all enumerable own properties from one or more `source` objects into a `target` object.
* **What does it return?** The modified **`target` object**.
* **Modifies original?** **Yes, it mutates the `target` object** (unless you pass an empty object `{}` as the first argument).

```javascript
const defaults = { theme: "light", notifications: true };
const userPrefs = { theme: "dark" };

// Pass {} as target to create a new merged object without mutating `defaults`
const settings = Object.assign({}, defaults, userPrefs);

console.log(settings); // { theme: "dark", notifications: true }
console.log(defaults); // { theme: "light", notifications: true } (unchanged)
```

> **Note:** `Object.assign()` performs a **shallow copy**—nested objects are still copied by reference.

## 5. `Object.freeze()`

* **What does it do?** Completely locks down an object so it can no longer be modified.
  * Prevents adding new properties.
  * Prevents deleting existing properties.
  * Prevents changing the values of existing properties.
* **What does it return?** The same frozen object.

```javascript
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000
};

Object.freeze(config);

config.timeout = 10000; // Fails silently (throws TypeError in strict mode)
config.retries = 3;     // Ignored
delete config.apiUrl;   // Ignored

console.log(config); // { apiUrl: "https://api.example.com", timeout: 5000 }
console.log(Object.isFrozen(config)); // true
```

> **Limitation:** `Object.freeze()` is **shallow**. If an object contains nested objects, those nested objects can still be mutated unless frozen recursively.

## 6. `Object.seal()`

* **What does it do?** Seals an object so its structure is fixed, while still allowing updates to existing values:
  * Prevents adding new properties.
  * Prevents deleting existing properties.
  * **Allows** modifying the values of existing properties.
* **What does it return?** The same sealed object.

```javascript
const userProfile = {
  username: "alex",
  status: "offline"
};

Object.seal(userProfile);

userProfile.status = "online"; // Allowed! Existing property can be updated
userProfile.age = 25;          // Ignored (cannot add new properties)
delete userProfile.username;   // Ignored (cannot delete properties)

console.log(userProfile); // { username: "alex", status: "online" }
```

### `Object.freeze()` vs. `Object.seal()`

| Operation | Normal Object | `Object.seal()` | `Object.freeze()` |
| :--- | :--- | :--- | :--- |
| **Add new properties** | Allowed | **Blocked** | **Blocked** |
| **Delete properties** | Allowed | **Blocked** | **Blocked** |
| **Modify existing values** | Allowed | **Allowed** | **Blocked** |

## 7. `Object.hasOwn(obj, prop)`

* **What does it do?** Checks whether an object has the specified property as its **own** direct property (not inherited through the prototype chain).
* **What does it return?** A **boolean** (`true` or `false`).
* **Why use it?** It is the modern, safer replacement for `obj.hasOwnProperty(prop)` (which fails on objects created with `Object.create(null)` or objects that override `hasOwnProperty`).

```javascript
const car = {
  brand: "Toyota",
  year: 2023
};

console.log(Object.hasOwn(car, "brand"));    // true
console.log(Object.hasOwn(car, "toString")); // false (inherited from Object.prototype)
```

## 8. Object Destructuring (ES6)

**Object destructuring** is a concise syntax that allows you to unpack properties from objects directly into distinct variables.

```javascript
const employee = {
  id: 42,
  fullName: "Priya Sharma",
  department: "Engineering",
  address: {
    city: "Bengaluru"
  }
};

// 1. Basic destructuring
const { fullName, department } = employee;
console.log(fullName); // "Priya Sharma"

// 2. Renaming variables while destructuring
const { id: employeeId } = employee;
console.log(employeeId); // 42

// 3. Default values (used if property is undefined)
const { role = "Software Engineer" } = employee;
console.log(role); // "Software Engineer"

// 4. Nested destructuring
const { address: { city } } = employee;
console.log(city); // "Bengaluru"
```

## 9. Spread Operator (`...`) with Objects (ES2018)

The spread syntax (`...`) expands the enumerable own properties of an object into another object literal. It is the cleanest modern way to clone, merge, and immutably update objects.

```javascript
const baseUser = { name: "Sam", age: 30, country: "India" };

// 1. Shallow cloning an object
const clonedUser = { ...baseUser };

// 2. Updating a property immutably (later properties overwrite earlier ones)
const updatedUser = { ...baseUser, age: 31 };
console.log(updatedUser); // { name: "Sam", age: 31, country: "India" }

// 3. Merging multiple objects
const contactInfo = { email: "sam@example.com", country: "USA" };
const fullProfile = { ...baseUser, ...contactInfo };
console.log(fullProfile);
// { name: "Sam", age: 30, country: "USA", email: "sam@example.com" }
```

## 10. Mutable vs. Immutable Operations on Objects

In JavaScript, objects are **reference types**. Modifying an object directly mutates the original reference in memory, which can cause unintended side effects across your application (especially in state-driven libraries like React).

### Mutable Operations (Modifies Original Object)

```javascript
const state = { count: 0, user: "Guest" };

// Direct property mutation
state.count = 1;
state.isLoggedIn = true;
delete state.user;

// Object.assign with existing object as target
Object.assign(state, { count: 2 });
```

### Immutable Operations (Creates a New Object)

```javascript
const state = { count: 0, user: "Guest", role: "viewer" };

// 1. Adding or updating properties immutably (Spread Operator)
const nextState = {
  ...state,
  count: state.count + 1,
  isLoggedIn: true
};

// 2. Removing a property immutably (Rest syntax with Destructuring)
const { role, ...stateWithoutRole } = state;

console.log(state);            // { count: 0, user: "Guest", role: "viewer" } (intact)
console.log(nextState);        // { count: 1, user: "Guest", role: "viewer", isLoggedIn: true }
console.log(stateWithoutRole); // { count: 0, user: "Guest" }
```