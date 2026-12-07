# JavaScript Modules and Documentation

Splitting code into separate files keeps projects organized and easier to maintain. Knowing how to read official documentation like MDN also saves hours of guesswork when working with built-in methods.

## 1. Importing and Exporting Modules (`require` and `module.exports`)

In Node.js (using the CommonJS module system), each `.js` file is treated as its own separate module. Variables and functions inside a file stay private unless you explicitly export them.

### Exporting with `module.exports`

You can export a single function/value or an object containing multiple functions.

```javascript
// mathHelpers.js
function calculateRunRate(totalRuns, oversBowled) {
  if (oversBowled === 0) {
    return 0;
  }
  return Number((totalRuns / oversBowled).toFixed(2));
}

function calculateRequiredRuns(targetScore, currentScore) {
  return Math.max(0, targetScore - currentScore);
}

// Export multiple functions as an object
module.exports = {
  calculateRunRate,
  calculateRequiredRuns
};
```

### Importing with `require()`

Use `require()` with a relative file path (`./` or `../`) to load local modules, or just the package name for built-in/installed packages.

```javascript
// matchSummary.js
const { calculateRunRate, calculateRequiredRuns } = require("./mathHelpers");

const currentRunRate = calculateRunRate(145, 16);
const runsNeeded = calculateRequiredRuns(180, 145);

console.log(`Current Run Rate: ${currentRunRate}`); // 9.06
console.log(`Runs Needed: ${runsNeeded}`);           // 35
```

*Note: Modern JavaScript (ES Modules) also supports `export` and `import` syntax, which works in browsers and newer Node.js setups when `"type": "module"` is set in `package.json`.*

## 2. Searching and Using MDN (Mozilla Developer Network)

MDN (`developer.mozilla.org`) is the most reliable reference for JavaScript, HTML, and Web APIs.

### How to Search MDN Quickly
Instead of scrolling through random forum posts, search with the object or feature name plus `mdn`:
- `"array slice mdn"`
- `"string replaceAll mdn"`
- `"object entries mdn"`
- `"try catch mdn"`

Always check the **Browser Compatibility** table at the bottom of an MDN page if you are using a newer method (like `Array.prototype.toSorted()` or `Object.hasOwn()`) to confirm it works in your Node.js or browser version.

## 3. Understanding Method Documentation

Every built-in method page on MDN follows a predictable layout so you can find answers in seconds:

1. **Summary (Top Paragraph):** One or two sentences explaining what the method does and—importantly—whether it mutates the original value or returns a new one.
2. **Syntax Block:** Shows how to call the method and which parameters are optional (written inside square brackets `[ ]`).
   ```text
   slice()
   slice(start)
   slice(start, end)
   ```
3. **Parameters Section:** Explains what data type each argument expects and what happens if you omit it or pass negative numbers.
4. **Return Value Section:** Tells you the exact type returned (for example, `undefined`, a boolean, an index number, or a new array).
5. **Examples Section:** Shows practical code snippets covering normal usage and edge cases.

## 4. Reading Parameters, Return Values, and Examples

When checking an unfamiliar method on MDN, verify three things before using it in your code:

- **Parameters (Inputs):** Check the order of arguments and whether optional parameters have default values. For example, in `array.reduce(callbackFn, initialValue)`, noticing that `initialValue` is optional—but prevents crashes on empty arrays—saves you from a common bug.
- **Return Value (Output):** Check what comes back when nothing matches. For example:
  - `Array.prototype.find()` returns `undefined` if no element matches.
  - `Array.prototype.indexOf()` returns `-1` if no element matches.
  - `Array.prototype.filter()` returns an empty array `[]` if no element matches.
- **Mutation Warning:** Look closely at the description to see if the method modifies data in place (like `.splice()` or `.sort()`) or creates a shallow copy (like `.slice()` or `.map()`).

### Reference Link
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)