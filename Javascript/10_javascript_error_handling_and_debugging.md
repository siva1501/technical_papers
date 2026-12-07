# Error Handling and Debugging

Bugs and unexpected runtime issues happen in every project. Knowing how to catch errors properly, throw meaningful exceptions, and read stack traces makes fixing issues much faster.

## 1. Error Handling Using `try...catch`

A `try...catch` block lets you test risky code (like parsing JSON or reading missing properties) without crashing the entire program. If an error occurs inside `try`, JavaScript immediately jumps to `catch`.

```javascript
const rawMatchJson = '{ "season": 2016, "winner": "SRH" '; // Missing closing brace

try {
  const parsedMatch = JSON.parse(rawMatchJson);
  console.log(parsedMatch.winner);
} catch (error) {
  console.error("Failed to parse match data:", error.message);
}

console.log("Program continues running safely.");
```

You can also add an optional `finally` block at the end, which always runs whether an error happened or not.

---

## 2. Throwing Errors

JavaScript automatically throws errors for syntax or runtime mistakes, but you can also throw your own errors using the `throw` keyword when invalid data enters your function.

```javascript
function calculateStrikeRate(runs, balls) {
  if (balls <= 0) {
    throw new Error("Balls faced must be greater than zero.");
  }

  return (runs / balls) * 100;
}

try {
  console.log(calculateStrikeRate(45, 0));
} catch (error) {
  console.error(error.message); // Balls faced must be greater than zero.
}
```

---

## 3. `throw new Error("...")` vs `throw "..."`

While JavaScript lets you throw any value (even a plain string or number), you should always use `new Error()`.

- **`throw new Error("Error message here")`** creates an actual `Error` object with useful properties: `error.name`, `error.message`, and `error.stack` (the exact file and line number where the error occurred).
- **`throw "Error message here"`** only throws a plain string. There is no stack trace, and any `catch` block expecting `error.message` will get `undefined`.

```javascript
// Bad: throws a plain string without stack trace
try {
  throw "Invalid player ID";
} catch (error) {
  console.log(error.message); // undefined
  console.log(error.stack);   // undefined
}

// Good: throws a proper Error object
try {
  throw new Error("Invalid player ID");
} catch (error) {
  console.log(error.name);    // "Error"
  console.log(error.message); // "Invalid player ID"
  console.log(error.stack);   // Shows exact file path and line number
}
```

---

## 4. Importance of the `catch` Block

The `catch` block prevents unhandled exceptions from terminating your Node.js process or freezing a web page. More importantly, it gives you a place to:

- Log clear context about what failed so you can debug it later.
- Return a safe fallback value or show a clean message to the user.
- Never leave a `catch` block completely empty (`catch (error) {}`), because hiding errors makes bugs almost impossible to track down.

---

## 5. Reading Error Messages

Every standard JavaScript error message has two parts: **the error type** and **the description**.

```text
TypeError: Cannot read properties of undefined (reading 'runs')
```

Common built-in error types:
- **`ReferenceError`**: You used a variable name that has not been declared or is out of scope.
- **`TypeError`**: You tried to do something with the wrong data type (like calling a non-function or reading a property on `undefined` or `null`).
- **`SyntaxError`**: Invalid JavaScript syntax (missing bracket, extra comma, or broken `JSON.parse()`).
- **`RangeError`**: A number or array length is outside the allowed range (often caused by infinite recursion).

---

## 6. Tracing Issues Using Stack Traces

A **stack trace** shows the exact chain of function calls that led to the error, starting from where the crash happened at the top and working backward.

```text
Error: Player not found
    at getPlayerRuns (/home/user/project/src/stats.js:12:11)
    at printMatchSummary (/home/user/project/src/index.js:28:22)
    at Object.<anonymous> (/home/user/project/src/index.js:40:1)
```

How to read it:
1. **Start at the first `at` line** (`stats.js:12:11`)—this tells you the exact file, line `12`, and column `11` where the error was thrown.
2. **Look at the lines below it** (`index.js:28:22`) to see which function called `getPlayerRuns` and passed the bad input.
3. Ignore internal Node.js lines (`node:internal/...`) and focus on your own project file paths.

---

## 7. Debugging Strategies

When code does not work as expected, follow a systematic approach instead of guessing:

1. **Reproduce the bug consistently:** Find the exact input or test case that triggers the problem.
2. **Read the error and stack trace first:** Check the line number and variable values right before that line runs.
3. **Inspect intermediate values:** Use `console.log({ variableName })` or `console.table()` at key steps to verify that data looks the way you expect.
4. **Use the VS Code Debugger:** Set breakpoints by clicking next to line numbers and step through code line-by-line (`Step Over` / `Step Into`) to watch variables change in real time.
5. **Isolate the function:** Test the broken function on its own with a small sample input to confirm the fix before running the whole project.