# JavaScript Variables and Scope

Understanding how variables are declared, initialized, and accessed across different scopes is critical for writing predictable, maintainable JavaScript code and avoiding accidental bugs.

## 1. Scopes in JavaScript

**Scope** determines the accessibility (visibility) of variables, functions, and objects in different parts of your code during runtime.

### Global Scope
* Variables declared outside of any function or block are in the **global scope**.
* They can be accessed and modified from anywhere in your program.

```javascript
const appName = "TaskMaster"; // Global variable

function showApp() {
  console.log(appName); // Accessible inside functions
}

showApp(); // Output: "TaskMaster"
console.log(appName); // Accessible globally
```

### Function Scope
* Variables declared inside a function are in the **function (local) scope**.
* They can only be accessed from within that specific function and cannot be reached from the outside.

```javascript
function calculateTotal() {
  const taxRate = 0.08; // Function-scoped
  console.log(taxRate); // Works: 0.08
}

calculateTotal();
// console.log(taxRate); // ReferenceError: taxRate is not defined
```

### Block Scope
* Introduced in ES6 (2015), a **block** is any code enclosed within curly braces `{}` (such as `if` statements, `for` loops, or standalone blocks).
* Variables declared with `let` and `const` inside a block are restricted to that block. (`var` ignores block scope).

```javascript
if (true) {
  let blockScoped = "I stay inside the if-block";
  const alsoBlockScoped = "Me too";
  var notBlockScoped = "I leak out!";
}

// console.log(blockScoped);     // ReferenceError
// console.log(alsoBlockScoped); // ReferenceError
console.log(notBlockScoped);     // Works: "I leak out!"
```

---

## 2. `var`, `let`, and `const`

JavaScript provides three keywords to declare variables, each with distinct rules regarding scope, reassignment, and hoisting.

| Feature | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Scope** | Function-scoped | Block-scoped | Block-scoped |
| **Re-declaration** | Allowed in the same scope | **Not** allowed in the same scope | **Not** allowed in the same scope |
| **Reassignment** | Allowed | Allowed | **Not** allowed |
| **Hoisting** | Hoisted and initialized as `undefined` | Hoisted, but stays in the Temporal Dead Zone (TDZ) | Hoisted, but stays in the Temporal Dead Zone (TDZ) |
| **Global Object Property** | Attaches to `window` (in browsers) | Does not attach to `window` | Does not attach to `window` |

### Quick Examples:
```javascript
// var: Can be redeclared and reassigned
var x = 10;
var x = 20; 
x = 30;

// let: Cannot be redeclared in the same scope, but can be reassigned
let y = 10;
// let y = 20; // SyntaxError: Identifier 'y' has already been declared
y = 20;

// const: Cannot be redeclared or reassigned
const z = 10;
// z = 20; // TypeError: Assignment to constant variable.
```

> **Note on `const` with Objects and Arrays:** `const` prevents *reassignment* of the variable identifier, not mutation of its contents. You can still modify properties of a `const` object or push items into a `const` array.
> ```javascript
> const user = { name: "Alice" };
> user.name = "Bob"; // Allowed!
> // user = { name: "Charlie" }; // TypeError!
> ```

---

## 3. Why We Must Not Use `var`

In modern JavaScript (ES6+), using `var` is strongly discouraged in favor of `const` and `let` for several reasons:

1. **Lack of Block Scope (Variable Leakage):**
   Variables declared with `var` inside `if` blocks or `for` loops leak into the surrounding function or global scope, easily causing accidental overwrites.
   ```javascript
   for (var i = 0; i < 3; i++) {
     // loop logic
   }
   console.log(i); // 3 (i leaked out of the loop!)
   ```

2. **Silent Re-declaration:**
   `var` allows you to declare the exact same variable name twice in the same scope without throwing an error, which can silently overwrite existing data.
   ```javascript
   var userRole = "admin";
   // ... 200 lines of code later ...
   var userRole = "guest"; // No error thrown; overwrites "admin"
   ```

3. **Confusing Hoisting Behavior:**
   `var` declarations are hoisted to the top of their scope and initialized with `undefined`. Accessing a `var` variable before its declaration doesn't throw an error—it silently evaluates to `undefined`, making bugs harder to trace.
   ```javascript
   console.log(status); // undefined (instead of a helpful ReferenceError)
   var status = "active";
   ```

4. **Pollutes the Global `window` Object:**
   Declaring a `var` in the global scope attaches it as a property on the browser's `window` object, risking collisions with built-in browser properties or third-party libraries.

---

## 4. Why Using Global Variables is Bad

While global variables might seem convenient at first, relying on them leads to fragile applications:

1. **Naming Collisions:**
   In larger applications or when integrating third-party scripts, two separate parts of the codebase might accidentally use the same global variable name, overwriting each other's values.
2. **Unpredictable State & Hard Debugging:**
   Because *any* function anywhere in your codebase can read or modify a global variable, tracking down which function changed a value at a specific time becomes a nightmare.
3. **Tight Coupling & Poor Reusability:**
   Functions that depend on global variables cannot easily be moved to another file or project because they rely on external state rather than explicit inputs (parameters).
4. **Memory Leaks:**
   Global variables stay in memory for the entire lifespan of the page or application because the garbage collector cannot safely clean them up while they remain globally accessible.

**Best Practice:** Keep variables in the smallest scope possible (prefer block/function scope) and pass data explicitly into functions via arguments.

---

## 5. Variable Declaration, Initialization, and Reassignment

Understanding the lifecycle of a variable helps clarify how JavaScript executes your code step-by-step:

### 1. Declaration
Registering a variable name in the current scope using `let`, `const`, or `var`. (Note: `const` cannot be declared without immediate initialization).
```javascript
let score; // Declared (default value is automatically undefined)
```

### 2. Initialization
Assigning an initial value to a declared variable for the very first time.
```javascript
score = 0; // Initialized

// Declaration and initialization combined in one step:
let level = 1;
const maxLives = 3;
```

### 3. Reassignment
Updating an already-initialized variable with a new value using the assignment operator (`=`).
```javascript
score = 100; // Reassigned
level = 2;   // Reassigned

// maxLives = 5; // Error: const variables cannot be reassigned
```