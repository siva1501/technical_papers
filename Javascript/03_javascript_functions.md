# JavaScript Functions

Functions are reusable blocks of code designed to perform specific tasks. In JavaScript, functions are **first-class citizens**, meaning they can be stored in variables, passed as arguments to other functions, and returned from functions.

---

## 1. Different Ways of Declaring a Function

### Function Declaration (Function Statement)
Defined using the `function` keyword followed by a mandatory function name.
```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Alice")); // "Hello, Alice!"
```

### Function Expression
A function assigned to a variable. It can be named or anonymous.
```javascript
const greet = function(name) {
  return `Hello, ${name}!`;
};

console.log(greet("Bob")); // "Hello, Bob!"
```

### Arrow Function (ES6)
A shorter, modern syntax for writing function expressions using the `=>` (fat arrow) token.
```javascript
// Standard arrow function
const add = (a, b) => {
  return a + b;
};

// Concise body (implicit return for single-line expressions)
const multiply = (a, b) => a * b;
```

### Anonymous Function
A function without a name. Commonly used inside function expressions, event listeners, or as callbacks passed directly to other functions.
```javascript
// Used as a callback inside setTimeout
setTimeout(function() {
  console.log("Executed after 1 second!");
}, 1000);
```

---

## 2. Named Functions vs. Anonymous Functions

| Feature | Named Function | Anonymous Function |
| :--- | :--- | :--- |
| **Syntax** | `function fetchData() {}` | `function() {}` or `() => {}` |
| **Debugging & Stack Traces** | Displays the exact function name in error stack traces, making debugging easier. | Shows up as `(anonymous)` in stack traces, which can be harder to trace. |
| **Recursion** | Can easily call itself by its own name inside its body. | Cannot directly reference itself by name (unless assigned to a variable). |
| **Readability** | Self-documenting; the name explains *what* the function does. | Concise; ideal for short, one-off inline callbacks (e.g., `.map()`, `.filter()`). |

```javascript
// Named function expression (great for debugging and recursion)
const factorial = function calcFactorial(n) {
  if (n <= 1) return 1;
  return n * calcFactorial(n - 1);
};
```

---

## 3. Arrow Functions vs. Regular Functions

Arrow functions are not just a shorthand syntax—they behave differently from regular functions in several crucial ways:

| Feature | Regular Function | Arrow Function (`=>`) |
| :--- | :--- | :--- |
| **`this` Binding** | Has its own dynamic `this` context depending on *how* it is called. | Does **not** have its own `this`; inherits `this` lexically from its surrounding scope. |
| **`arguments` Object** | Has access to the array-like `arguments` object. | Does **not** have its own `arguments` object (use rest parameters `...args` instead). |
| **Constructors (`new`)** | Can be used as a constructor function with the `new` keyword. | Cannot be used as a constructor (throws a `TypeError`). |
| **Implicit Return** | Always requires the `return` keyword to return a value. | Implicitly returns the result if written on a single line without `{}`. |

### Example of `this` Behavior:
```javascript
const team = {
  name: "Frontend Devs",
  members: ["Alice", "Bob"],
  printMembers() {
    // Arrow function inherits `this` from `printMembers` (which is `team`)
    this.members.forEach((member) => {
      console.log(`${member} is in ${this.name}`);
    });
  }
};

team.printMembers();
// Output:
// Alice is in Frontend Devs
// Bob is in Frontend Devs
```

---

## 4. Function Hoisting

**Hoisting** is JavaScript's behavior of moving declarations to the top of their containing scope during the compilation phase before code execution.

* **Function Declarations are fully hoisted:** Both the function's name and its body are hoisted, allowing you to call the function *before* it appears in your code.
* **Function Expressions & Arrow Functions are NOT hoisted:** They follow the hoisting rules of the variable keyword used (`const`, `let`, or `var`). Calling them before initialization results in an error.

```javascript
// 1. Works because function declarations are fully hoisted
sayHi(); // "Hi!"

function sayHi() {
  console.log("Hi!");
}

// 2. Fails because `const` variables are in the Temporal Dead Zone (TDZ)
// sayHello(); // ReferenceError: Cannot access 'sayHello' before initialization

const sayHello = () => {
  console.log("Hello!");
};
```

---

## 5. What Happens When a Function Does Not Have a `return` Statement?

If a function completes execution without encountering a `return` statement—or has an empty `return;` statement—JavaScript automatically returns **`undefined`**.

```javascript
function logMessage(msg) {
  console.log(msg);
  // No return statement
}

const result = logMessage("Testing");
console.log(result); // undefined
```

---

## 6. Passing Functions to Other Functions (Callbacks)

Because functions are values in JavaScript, you can pass a function as an argument to another function and invoke it later ("on demand").

* The function being passed is called a **Callback Function**.
* The function receiving it is called a **Higher-Order Function**.

> **Important:** Pass the function reference (`sayGoodbye`), **not** the function call (`sayGoodbye()`), unless you want it to execute immediately.

```javascript
function greetUser(name, callback) {
  console.log(`Welcome, ${name}!`);
  // Invoke the passed function on demand
  callback();
}

function askQuestion() {
  console.log("How can I help you today?");
}

// Passing `askQuestion` without parentheses
greetUser("Sam", askQuestion);
// Output:
// Welcome, Sam!
// How can I help you today?
```

---

## 7. Variable Number of Arguments Passed to Functions

Sometimes you don't know ahead of time how many arguments a caller will pass to your function. JavaScript handles this in two ways:

### 1. Rest Parameters (`...args`) — Modern ES6 Standard
Collects all remaining arguments passed to a function into a **real JavaScript Array**, allowing you to use array methods like `.reduce()`, `.map()`, and `.forEach()`.

```javascript
function sumAll(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(sumAll(1, 2));          // 3
console.log(sumAll(10, 20, 30, 40)); // 100
```

### 2. The `arguments` Object — Legacy Approach
An array-like object available inside regular (non-arrow) functions containing all passed arguments. It lacks built-in array methods like `.map()` or `.reduce()` and is generally replaced by rest parameters in modern code.

```javascript
function showArgs() {
  console.log(arguments.length); // Number of arguments passed
  console.log(arguments[0]);     // First argument
}

showArgs("apple", "banana"); // 2, "apple"
```

---

## 8. Default Parameters

Introduced in ES6, **default parameters** allow you to initialize function parameters with default values if no value or `undefined` is passed when the function is called.

```javascript
function createProfile(username, role = "Member", isActive = true) {
  return { username, role, isActive };
}

console.log(createProfile("jdoe"));
// { username: "jdoe", role: "Member", isActive: true }

console.log(createProfile("admin_user", "Admin", false));
// { username: "admin_user", role: "Admin", isActive: false }

// Passing `undefined` triggers the default value, whereas `null` does not
console.log(createProfile("alex", undefined));
// { username: "alex", role: "Member", isActive: true }
```

---

## 9. Closures

A **closure** is created when an inner function remembers and continues to have access to variables from its outer (lexical) scope, **even after the outer function has finished executing**.

### Why Closures Are Useful:
* **Data Encapsulation / Privacy:** Create private variables that cannot be modified directly from the outside.
* **State Preservation:** Maintain state across multiple function calls without polluting the global scope.

```javascript
function createCounter() {
  let count = 0; // Private variable inside outer scope

  // Inner function forms a closure over `count`
  return function increment() {
    count++;
    return count;
  };
}

const counter = createCounter(); // `createCounter` finishes executing here

console.log(counter()); // 1 (`increment` still remembers `count`!)
console.log(counter()); // 2
console.log(counter()); // 3
```