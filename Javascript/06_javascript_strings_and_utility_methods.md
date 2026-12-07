# JavaScript Strings and String Utility Methods

Strings in JavaScript are used to represent and manipulate text. JavaScript provides a wide variety of built-in methods to inspect, format, extract, and transform string data.

## Core Rule: String Immutability

Before diving into individual methods, keep one fundamental rule in mind:

* **Strings in JavaScript are immutable.** Once a string is created, its individual characters cannot be changed in place.
* **Do string methods modify the original string?** **No, never.** Every single string method in JavaScript is **immutable**—it leaves the original string completely untouched and returns a **new string** (or a boolean, number, or array).

```js
let greeting = "hello";
greeting[0] = "H";        // Fails silently (or throws TypeError in strict mode)
greeting.toUpperCase();   // Returns "HELLO", but does NOT change `greeting`

console.log(greeting);    // "hello" (original string is unchanged)

// To keep the change, reassign or store the returned value:
greeting = greeting.toUpperCase();
console.log(greeting);    // "HELLO"
```

---

## Commonly Used String Methods

### 1. `toUpperCase()`
* **What does it do?** Converts all alphabetic characters in a string to uppercase.
* **Returns:** A new uppercase string.

```js
const status = "active";
console.log(status.toUpperCase()); // "ACTIVE"
```

### 2. `toLowerCase()`
* **What does it do?** Converts all alphabetic characters in a string to lowercase.
* **Returns:** A new lowercase string.

```js
const email = "User@Example.COM";
console.log(email.toLowerCase()); // "user@example.com"
```

### 3. `trim()`
* **What does it do?** Removes whitespace (spaces, tabs, newlines) from both the **beginning and end** of a string. *(Related: `trimStart()` and `trimEnd()`).*
* **Returns:** A new trimmed string.

```js
const rawInput = "   hello world   \n";
console.log(rawInput.trim()); // "hello world"
```

### 4. `includes(searchString, position)`
* **What does it do?** Performs a case-sensitive check to determine whether one string is found within another.
* **Returns:** A **boolean** (`true` or `false`).

```js
const sentence = "JavaScript is versatile";
console.log(sentence.includes("versatile")); // true
console.log(sentence.includes("Versatile")); // false (case-sensitive)
```

### 5. `indexOf(searchValue, fromIndex)`
* **What does it do?** Searches for the first occurrence of a substring (case-sensitive).
* **Returns:** The **starting index** of the first match, or **`-1`** if not found.

```js
const text = "banana";
console.log(text.indexOf("na")); // 2
console.log(text.indexOf("z"));  // -1
```

### 6. `slice(indexStart, indexEnd)`
* **What does it do?** Extracts a section of a string from `indexStart` up to (but **not including**) `indexEnd`. Supports **negative indices** to count backward from the end of the string.
* **Returns:** A new extracted string.

```js
const word = "JavaScript";
console.log(word.slice(0, 4));  // "Java"
console.log(word.slice(4));     // "Script"
console.log(word.slice(-6));    // "Script" (last 6 characters)
```

### 7. `substring(indexStart, indexEnd)`
* **What does it do?** Similar to `slice()`, it extracts characters between `indexStart` and `indexEnd`.
* **Difference from `slice()`:** `substring()` does **not** support negative indices (it treats negative numbers as `0`), and if `indexStart > indexEnd`, it automatically swaps the two arguments.
* **Returns:** A new extracted string.

```js
const word = "JavaScript";
console.log(word.substring(0, 4));  // "Java"
console.log(word.substring(4, 0));  // "Java" (swaps 4 and 0)
console.log(word.substring(-3));    // "JavaScript" (-3 becomes 0)
```

### 8. `replace(pattern, replacement)`
* **What does it do?** Replaces only the **first** occurrence of a matching substring or regular expression.
* **Returns:** A new string with the first match replaced.

```js
const message = "I like cats. My neighbor also has cats.";
console.log(message.replace("cats", "dogs"));
// "I like dogs. My neighbor also has cats."
```

### 9. `replaceAll(pattern, replacement)`
* **What does it do?** Replaces **all** occurrences of a matching substring or global regular expression.
* **Returns:** A new string with every match replaced.

```js
const message = "I like cats. My neighbor also has cats.";
console.log(message.replaceAll("cats", "dogs"));
// "I like dogs. My neighbor also has dogs."
```

### 10. `split(separator, limit)`
* **What does it do?** Divides a string into an ordered list of substrings wherever the `separator` occurs.
* **Returns:** An **Array** of strings.

```js
const tags = "react,javascript,css,html";
console.log(tags.split(","));   // ["react", "javascript", "css", "html"]
console.log("hello".split("")); // ["h", "e", "l", "l", "o"]
```

### 11. `startsWith(searchString, position)`
* **What does it do?** Checks whether a string begins with the characters of a specified string (case-sensitive).
* **Returns:** A **boolean** (`true` or `false`).

```js
const url = "https://example.com";
console.log(url.startsWith("https://")); // true
console.log(url.startsWith("http://"));  // false
```

### 12. `endsWith(searchString, length)`
* **What does it do?** Checks whether a string ends with the characters of a specified string (case-sensitive).
* **Returns:** A **boolean** (`true` or `false`).

```js
const filename = "report_final.pdf";
console.log(filename.endsWith(".pdf")); // true
console.log(filename.endsWith(".doc")); // false
```

### 13. `charAt(index)`
* **What does it do?** Retrieves the character at a specified zero-based index. (Returns an empty string `""` if the index is out of range, unlike bracket notation `str[index]` which returns `undefined`).
* **Returns:** A single-character string (or `""`).

```js
const lang = "JavaScript";
console.log(lang.charAt(0));   // "J"
console.log(lang.charAt(4));   // "S"
console.log(lang.charAt(99));  // ""
```

### 14. `concat(...strings)`
* **What does it do?** Joins two or more strings together. *(In modern JavaScript, template literals `` `${a}${b}` `` or the `+` operator are generally preferred for readability).*
* **Returns:** A new concatenated string.

```js
const first = "Hello";
const second = "World";
console.log(first.concat(", ", second, "!")); // "Hello, World!"
```

---

## Real-World Problem Examples

### 1. Normalizing User Input (Form Validation)
Users often type accidental spaces or mixed casing when entering emails or search queries.

```js
function normalizeEmail(rawEmail) {
  return rawEmail.trim().toLowerCase();
}

console.log(normalizeEmail("  Jane.Doe@Gmail.COM  ")); // "jane.doe@gmail.com"
```

### 2. Generating a URL Slug from a Blog Title
Converting an article title into a clean, URL-friendly slug using method chaining.

```js
function createSlug(title) {
  return title
    .trim()
    .toLowerCase()
    .replaceAll(" ", "-");
}

console.log(createSlug("  Learn JavaScript String Methods  "));
// "learn-javascript-string-methods"
```

### 3. Masking Sensitive Information (Credit Card / Phone Number)
Using `slice()` to hide all digits except the last four.

```js
function maskCardNumber(cardNumber) {
  const lastFour = cardNumber.slice(-4);
  return `****-****-****-${lastFour}`;
}

console.log(maskCardNumber("4532015112830366"));
// "****-****-****-0366"
```

### 4. Extracting Initials from a Full Name
Combining `trim()`, `split()`, `charAt()`, and `toUpperCase()`.

```js
function getInitials(fullName) {
  const parts = fullName.trim().split(" ");
  const firstInitial = parts[0].charAt(0);
  const lastInitial = parts[parts.length - 1].charAt(0);
  return `${firstInitial}${lastInitial}`.toUpperCase();
}

console.log(getInitials("  ada lovelace  ")); // "AL"
```

### 5. Validating File Uploads and Secure Links
Using `startsWith()` and `endsWith()` to enforce security and file-type rules.

```js
function isValidImageUpload(fileUrl) {
  const cleanUrl = fileUrl.trim().toLowerCase();
  const isSecure = cleanUrl.startsWith("https://");
  const isImage = cleanUrl.endsWith(".png") || cleanUrl.endsWith(".jpg");
  return isSecure && isImage;
}

console.log(isValidImageUpload("https://cdn.site.com/avatar.PNG")); // true
console.log(isValidImageUpload("http://cdn.site.com/avatar.png"));  // false
```
