# JavaScript Best Practices

Writing code that simply runs is not enough—good JavaScript code should be easy to read, debug, and maintain by anyone on the team. Below are the core coding standards and best practices to follow across every project.

## 1. Proper Indentation

Consistent indentation (typically 2 spaces in JavaScript) visually shows where blocks, loops, and functions start and end.

```javascript
// Hard to read
function checkEligibility(age) {
if (age >= 18) {
return true;
}
return false;
}

// Clean and properly indented
function checkEligibility(age) {
  if (age >= 18) {
    return true;
  }
  return false;
}
```

## 2. Meaningful Variable Names

Use clear, descriptive camelCase names that explain what data a variable holds instead of single letters or vague abbreviations.

```javascript
// Avoid
const d = 30;
const arr = ["CSK", "MI", "RCB"];

// Prefer
const maxDeliveryDays = 30;
const qualifiedTeams = ["CSK", "MI", "RCB"];
```

## 3. Meaningful Function Names

Functions perform actions, so name them using clear **verb + noun** phrases that describe what they do or return.

```javascript
// Avoid
function data(items) { ... }

// Prefer
function calculateTotalPrice(cartItems) { ... }
function isValidEmail(emailAddress) { ... }
```

## 4. Descriptive Loop Variable Names

Avoid generic names like `item`, `el`, or `x` inside loops when iterating over domain data. Name the loop variable after a single unit of the collection.

```javascript
const players = [
  { name: "Virat", runs: 82 },
  { name: "Rohit", runs: 64 }
];

// Avoid
for (const x of players) {
  console.log(x.name);
}

// Prefer
for (const player of players) {
  console.log(player.name);
}
```

## 5. Avoid Unnecessary Global Variables

Variables declared in the global scope can be accidentally overwritten by any function or third-party script. Keep variables scoped inside the specific function or block where they are needed, and pass values as function arguments instead.

```javascript
// Avoid relying on global state
let taxRate = 0.18;
function getFinalPrice(price) {
  return price + price * taxRate;
}

// Prefer passing inputs explicitly
function calculateFinalPrice(basePrice, taxRate = 0.18) {
  return basePrice + basePrice * taxRate;
}
```

## 6. Prefer `const` When Reassignment Is Not Required

Default to `const` for all variable declarations. It signals to readers that the variable reference will not be reassigned later in the block.

```javascript
const apiEndpoint = "https://api.example.com/matches";
const maxRetries = 3;
```

## 7. Use `let` When Reassignment Is Required

Use `let` only when a variable's value intentionally changes over time, such as loop counters or running totals.

```javascript
let totalScore = 0;
for (let over = 1; over <= 5; over++) {
  totalScore += 8;
}
```

## 8. Avoid Using `var`

Never use `var` in modern JavaScript. It ignores block scope (`if` and `for` blocks), allows accidental re-declaration in the same scope, and hoists as `undefined`, leading to hard-to-trace bugs. Always use `const` or `let`.

## 9. Write Reusable Functions

Break large blocks of logic into small, focused functions where each function handles one clear responsibility.

```javascript
function formatCurrency(amount) {
  return `₹${amount.toFixed(2)}`;
}

console.log(formatCurrency(499));   // "₹499.00"
console.log(formatCurrency(1250.5)); // "₹1250.50"
```

## 10. Avoid Unnecessary Code Duplication (DRY)

Repeating the same logic in multiple places means any future bug fix or rule change has to be updated everywhere. Extract repeated logic into a shared helper function or loop.

```javascript
// Avoid repeating discount logic
const shirtFinal = 1000 - 1000 * 0.1;
const shoesFinal = 2500 - 2500 * 0.1;

// Prefer a reusable helper
function applyDiscount(price, discountPercent) {
  return price - (price * discountPercent) / 100;
}

const discountedShirt = applyDiscount(1000, 10);
const discountedShoes = applyDiscount(2500, 10);
```

## 11. Use Appropriate Array Utility Methods

Pick the built-in array method that matches your exact goal instead of writing manual `for` loops for every task:

* Use `.map()` to transform each element into a new array of the same length.
* Use `.filter()` to select elements matching a condition.
* Use `.find()` to retrieve the first matching object.
* Use `.reduce()` to calculate a single combined value (like a sum or grouped object).
* Use `.forEach()` only for side effects like logging when no return array is needed.

## 12. Handle Errors Properly

Validate function inputs early, wrap risky operations (like `JSON.parse()` or network requests) in `try...catch` blocks, and throw descriptive `new Error("...")` instances instead of ignoring failures.

```javascript
function divideNumbers(numerator, denominator) {
  if (denominator === 0) {
    throw new Error("Cannot divide by zero.");
  }
  return numerator / denominator;
}
```

## 13. Write Clean and Readable Code

* Return early from functions to avoid deeply nested `if...else` blocks.
* Use strict equality (`===` and `!==`) instead of loose equality (`==` and `!=`).
* Use template literals (`` `Hello, ${userName}` ``) instead of messy string concatenation (`+`).
* Keep comments focused on **why** something non-obvious is done rather than stating what the code already says.

## 14. Follow All Best Practices Mentioned in the LMS

Before submitting or committing any assignment, review your code against all LMS guidelines:

* Check naming conventions, indentation, and formatting consistency.
* Remove leftover `console.log()` debugging lines and unused variables.
* Verify edge cases (empty arrays, `0`, `null`, `undefined`, invalid inputs) before pushing your final code.