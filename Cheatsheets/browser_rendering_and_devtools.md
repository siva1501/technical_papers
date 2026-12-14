# Browsers: Browser Rendering and Chrome Developer Tools

A beginner-friendly guide to how browsers display webpages and how
developers inspect, debug, and improve them.

> **Learning goal:** Understand how a browser turns HTML, CSS, and
> JavaScript into a webpage, and learn how to use Chrome DevTools while
> building projects such as a Todo List or Trello clone.

------------------------------------------------------------------------

# Part 1: Browser Rendering

## 1. What is a browser?

A **web browser** is an application that lets us access and view
websites on the internet.

Examples:

-   Google Chrome
-   Mozilla Firefox
-   Microsoft Edge
-   Safari
-   Brave

When you enter a website address, such as `https://example.com`, the
browser generally:

1.  Finds the server for the website.
2.  Sends a request to the server.
3.  Receives resources such as HTML, CSS, JavaScript, images, and fonts.
4.  Processes those resources.
5.  Displays the webpage so you can interact with it.

The process of turning webpage resources into visible pixels is called
**browser rendering**.

## 2. What is browser rendering?

**Browser rendering** is the process of converting webpage
resources---especially HTML and CSS, with JavaScript able to change the
page---into the visual page shown on the screen.

### Example

HTML:

``` html
<!DOCTYPE html>
<html>
<head>
  <title>My Page</title>
</head>
<body>
  <h1>Hello, Siva!</h1>
  <p>Welcome to browser rendering.</p>
</body>
</html>
```

CSS:

``` css
h1 {
  color: blue;
}

p {
  font-size: 20px;
}
```

The browser reads the HTML to understand the page structure and the CSS
to understand its appearance. It then lays out and draws the content.

**What you should understand:** HTML describes the structure, CSS
describes the presentation, and JavaScript can change the content or
behaviour.

## 3. Browser architecture

A browser is made up of several cooperating parts. Exact implementations
differ between browsers, but these are useful high-level concepts.

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  User Interface                      Browser controls such as the
                                      address bar, tabs, and back button.

  Browser Process / Browser Engine    Coordinates browser-level work and
                                      manages tabs, navigation, and other
                                      processes.

  Rendering Engine                    Parses webpage resources and
                                      displays the page.

  JavaScript Engine                   Executes JavaScript code.

  Networking                          Handles requests and responses over
                                      the network.

  UI Backend / Graphics System        Helps draw interface elements and
                                      graphics.

  Storage                             Manages data such as cookies,
                                      cache, and browser storage.
  -----------------------------------------------------------------------

### Simplified browser architecture diagram

``` mermaid
flowchart TD
    A[User Interface<br/>Address bar, tabs, buttons] --> B[Browser coordination]
    B --> C[Networking]
    C --> D[Web server]
    D --> E[HTML, CSS, JavaScript, images]
    E --> F[Rendering engine]
    E --> G[JavaScript engine]
    F --> H[Pixels on screen]
    G --> F
    G <--> I[Browser APIs]
    I --> F
```

### Example: opening a website

When you enter `https://example.com`:

1.  The browser receives the address.
2.  Networking obtains the page resources from the server.
3.  The rendering engine processes HTML and CSS.
4.  The JavaScript engine executes JavaScript when needed.
5.  JavaScript can use browser APIs and change the DOM.
6.  The browser renders the resulting page.

**Remember:**

-   Rendering engine: processes webpage content and renders it.
-   JavaScript engine: executes JavaScript.
-   Networking: transfers resources between the browser and server.

Examples of JavaScript engines:

-   Chrome: V8
-   Firefox: SpiderMonkey
-   Safari: JavaScriptCore

## 4. HTML parsing

**Parsing** means reading code and understanding its structure according
to the language rules.

The browser parses HTML and builds a structure called the **DOM tree**.

Example HTML:

``` html
<!DOCTYPE html>
<html>
<head>
  <title>My Website</title>
</head>
<body>
  <h1>Hello, Siva!</h1>
  <p>Learning browser rendering.</p>
</body>
</html>
```

The browser reads the tags and their relationships. It creates objects
representing the document.

## 5. What is the DOM?

DOM stands for **Document Object Model**.

The DOM is a programming interface that represents an HTML document as a
tree of objects. JavaScript can use it to read and change the page.

### Example HTML

``` html
<html>
  <body>
    <h1>Hello</h1>
    <p>Welcome</p>
  </body>
</html>
```

### Simplified DOM tree

``` mermaid
flowchart TD
    A[Document] --> B[html]
    B --> C[head]
    B --> D[body]
    D --> E[h1: Hello]
    D --> F[p: Welcome]
```

### Why do we need the DOM?

JavaScript uses the DOM to access and modify HTML elements.

``` html
<h1 id="heading">Hello</h1>

<script>
  const heading = document.getElementById("heading");
  heading.textContent = "Hello, Siva!";
</script>
```

The heading displayed on the page changes to `Hello, Siva!`.

-   `document` represents the page document.
-   `getElementById()` finds the element with the specified ID.
-   `textContent` reads or changes the text inside the element.

**Remember:** DOM = the page's document structure represented as
objects.

## 6. CSS parsing

CSS describes how HTML elements should look.

Example:

``` css
h1 {
  color: red;
  font-size: 30px;
}

p {
  color: blue;
}
```

The browser parses CSS rules and works out which styles apply to each
element. The CSS rules are represented internally through the **CSSOM**.

## 7. What is the CSSOM?

CSSOM stands for **CSS Object Model**.

It is the browser's object representation of CSS rules and styles. The
browser uses CSS information when calculating the appearance of
elements.

Example CSS:

``` css
body {
  background-color: white;
}

h1 {
  color: red;
}
```

### Simplified CSSOM idea

``` mermaid
flowchart TD
    A[CSS rules] --> B[body rule]
    A --> C[h1 rule]
    B --> D[background-color: white]
    C --> E[color: red]
```

### DOM vs CSSOM

  -----------------------------------------------------------------------
  DOM                                 CSSOM
  ----------------------------------- -----------------------------------
  Document Object Model               CSS Object Model

  Built from HTML                     Built from CSS

  Represents document elements and    Represents CSS rules and style
  their relationships                 information

  Describes the document structure    Helps determine how elements look
  -----------------------------------------------------------------------

**Remember:**

-   DOM = structure.
-   CSSOM = style rules.

## 8. What is the Render Tree?

The browser uses the DOM and CSS information to determine what needs to
be rendered and how it should look. This is often explained using a
**render tree**.

The render tree represents the visible content and its computed styling.
It is not simply a copy of the DOM.

### Example

HTML:

``` html
<body>
  <h1>Hello, Siva!</h1>
  <p>Welcome.</p>
  <div style="display: none;">Hidden content</div>
</body>
```

The `div` with `display: none` is not displayed and does not take up
layout space, so it is excluded from the render tree.

### Simplified relationship

``` mermaid
flowchart TD
    A[HTML] --> B[DOM]
    C[CSS] --> D[CSSOM]
    B --> E[Style calculation]
    D --> E
    E --> F[Render information for visible content]
```

**Important:** An element with `visibility: hidden` is different from
one with `display: none`. A `visibility: hidden` element generally keeps
its layout space.

## 9. What is Layout?

**Layout** is the process of calculating the size and position of
elements on the page.

The browser works out details such as:

-   Width and height
-   Position
-   Margins and padding
-   How elements fit into the page

Example:

``` css
.box {
  width: 200px;
  height: 100px;
  margin: 20px;
  padding: 10px;
}
```

The browser calculates the box's dimensions and where it should appear.

Layout is also commonly called **reflow**, especially when discussing
recalculations after changes.

## 10. What is Paint?

After layout, the browser needs to draw the visual parts of the page.
This is called **painting**.

Painting can include:

-   Text
-   Background colours
-   Borders
-   Images
-   Shadows

Example:

``` css
.box {
  background-color: blue;
  color: white;
  border: 2px solid black;
}
```

The browser paints the blue background, white text, and black border.

**Remember:**

-   Layout: Where is it, and how much space does it occupy?
-   Paint: What visual pixels need to be drawn?

## 11. What is Compositing?

A browser may paint page content into multiple layers. **Compositing**
combines the relevant layers to produce the final image shown on the
screen.

For example, a page may have a background, content, and an element that
moves independently. The browser can manage some content in separate
layers and combine them.

### Simplified rendering pipeline

``` mermaid
flowchart TD
    A[DOM] --> C[Style calculation]
    B[CSSOM] --> C
    C --> D[Layout]
    D --> E[Paint]
    E --> F[Compositing]
    F --> G[Final pixels on screen]
```

This is a simplified learning model. Real browsers can optimise
rendering and may skip or repeat some stages depending on what changed.

## 12. What is the Critical Rendering Path?

The **Critical Rendering Path (CRP)** is the sequence of work a browser
performs to turn HTML, CSS, and other resources into pixels on the
screen.

A simplified learning sequence is:

1.  Parse HTML and construct the DOM.
2.  Parse CSS and construct CSS style information (CSSOM).
3.  Calculate styles and determine what should be rendered.
4.  Calculate layout.
5.  Paint.
6.  Composite layers.

### Diagram

``` mermaid
flowchart TD
    A[HTML response] --> B[Build DOM]
    C[CSS resources] --> D[Build CSSOM]
    B --> E[Style calculation]
    D --> E
    E --> F[Render information]
    F --> G[Layout]
    G --> H[Paint]
    H --> I[Compositing]
    I --> J[Pixels displayed]
```

### Why is it important?

Understanding the Critical Rendering Path helps developers improve page
loading and rendering performance.

Ways to improve performance include:

-   Avoid unnecessary CSS and JavaScript.
-   Optimise images.
-   Reduce render-blocking resources where appropriate.
-   Avoid unnecessary DOM changes.
-   Reduce expensive layout recalculations.
-   Load only the resources the page needs.

------------------------------------------------------------------------

# Part 2: Chrome Developer Tools

## 13. What are Developer Tools?

**Developer Tools (DevTools)** are built-in browser tools that help
developers inspect, debug, test, and improve websites.

Chrome DevTools is included with Google Chrome.

### How to open Chrome DevTools

**Method 1:** Right-click a webpage and select **Inspect**.

**Method 2:** Press `F12`.

**Method 3:** Press `Ctrl + Shift + I`.

The DevTools panel opens. Its tabs include Elements, Console, Sources,
Network, and Application.

## 14. Elements tab

The **Elements** tab lets you inspect the page's HTML and CSS.

You can:

-   Inspect HTML elements.
-   Change text in the current page.
-   Add or remove elements temporarily.
-   Edit CSS properties.
-   Inspect the box model, including margin, border, padding, and
    content.

### Practical example

1.  Open a webpage in Chrome.
2.  Right-click a heading and select **Inspect**.
3.  Find the heading in the Elements panel.
4.  Change its CSS colour.
5.  Observe the page update immediately.

**Important:** Changes made in DevTools are usually temporary. They do
not automatically change your original HTML or CSS files.

## 15. Console tab

The **Console** displays JavaScript messages, warnings, and errors. It
also lets you execute JavaScript directly.

Example:

``` javascript
console.log("Hello, Siva!");
console.log(10 + 20);
```

Output:

``` text
Hello, Siva!
30
```

### Useful console methods

  Method              Purpose
  ------------------- -------------------------------------
  `console.log()`     Displays a normal message or value.
  `console.error()`   Displays an error message.
  `console.warn()`    Displays a warning message.
  `console.table()`   Displays suitable data in a table.
  `console.clear()`   Clears the Console display.

Example:

``` javascript
console.table([
  { name: "Siva", age: 25 },
  { name: "Ravi", age: 24 }
]);
```

The Console displays the array of objects in a table.

### When do we use Console?

-   To check variable values.
-   To test JavaScript statements.
-   To read error messages.
-   To understand what code is doing.
-   To debug problems.

## 16. Sources tab

The **Sources** tab lets you inspect source files and debug JavaScript.

An important debugging feature is a **breakpoint**.

### What is a breakpoint?

A breakpoint is a point where the browser pauses JavaScript execution so
you can inspect what is happening.

Example:

``` javascript
const firstNumber = 10;
const secondNumber = 20;

const result = firstNumber + secondNumber;

console.log(result);
```

### How to set a breakpoint

1.  Open DevTools.
2.  Select the Sources tab.
3.  Open your JavaScript file.
4.  Click the line number where you want execution to pause.
5.  Run or reload the page so that the code executes.
6.  When execution pauses, inspect variables and step through the code.

### Important debugging controls

  Control      Purpose
  ------------ -------------------------------------------------------------
  Resume       Continue execution until the next breakpoint or completion.
  Step Over    Run the current line without entering a called function.
  Step Into    Enter a function call.
  Step Out     Finish the current function and return to its caller.
  Breakpoint   Pause execution at a chosen line.

## 17. Network tab

The **Network** tab shows requests made by a webpage, including API
calls and requests for images, CSS, and JavaScript.

Example:

``` javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

### How to inspect the request

1.  Open DevTools.
2.  Select Network.
3.  Reload the page or run the code.
4.  Select the request in the list.
5.  Inspect its details.

You can examine:

-   Request URL
-   Request method (GET, POST, PUT, DELETE, etc.)
-   Status code
-   Request and response headers
-   Response data
-   Timing information

### Common HTTP status codes

  Status code   Meaning
  ------------- ---------------------------------------------------------
  200           OK --- request succeeded.
  201           Created --- a resource was created.
  400           Bad Request.
  401           Unauthorized --- authentication is required or invalid.
  403           Forbidden --- access is not allowed.
  404           Not Found.
  500           Internal Server Error.

### When do we use Network?

When an API is not working, the Network tab helps us check whether the
request was sent, what response came back, and how long it took.

This will be especially useful when building a Trello clone that
communicates with an API.

## 18. Application tab

The **Application** tab helps you inspect browser storage and other
resources used by a web application.

Three important storage concepts are Local Storage, Session Storage, and
Cookies.

### A. Local Storage

Local Storage stores key-value data in the browser.

Example:

``` javascript
localStorage.setItem("username", "Siva");

const username = localStorage.getItem("username");

console.log(username);
```

Output:

``` text
Siva
```

Local Storage generally keeps data after the browser is closed and
reopened, until the data is removed or cleared.

### B. Session Storage

Session Storage also stores key-value data, but it is associated with a
page session in a particular tab.

Example:

``` javascript
sessionStorage.setItem("username", "Siva");

console.log(sessionStorage.getItem("username"));
```

Session Storage is generally cleared when that tab's page session ends.

### C. Cookies

Cookies are small pieces of data stored by the browser. Depending on
their settings, matching cookies can be sent automatically with HTTP
requests to a server.

Common uses include:

-   Session management.
-   Authentication.
-   User preferences.
-   Tracking.

### Local Storage vs Session Storage vs Cookies

  -----------------------------------------------------------------------
  Feature           Local Storage     Session Storage   Cookies
  ----------------- ----------------- ----------------- -----------------
  Stored by         Browser           Browser, for a    Browser
                                      page session      

  Lifetime          Until removed or  Usually until the Depends on expiry
                    cleared           page session ends settings

  Automatically     No                No                Yes, when
  sent with HTTP                                        applicable
  requests                                              

  Common use        Preferences and   Temporary         Sessions and
                    client-side data  tab-session data  server-related
                                                        state
  -----------------------------------------------------------------------

**Security note:** Do not store passwords or sensitive authentication
secrets in Local Storage or Session Storage. Cookie security settings
such as `HttpOnly`, `Secure`, and `SameSite` are important for session
cookies.

## 19. Performance tab

The **Performance** tab helps developers understand how a webpage
behaves while it loads and runs.

It can help identify:

-   Slow JavaScript execution.
-   Long-running tasks.
-   Rendering and layout work.
-   Frame drops.
-   Performance bottlenecks.

### Example

Suppose a page becomes slow when you click a button. A Performance
recording can help you find which tasks took a long time during that
interaction.

## 20. Memory tab

The **Memory** tab helps developers investigate JavaScript memory use
and find possible memory leaks.

### What is a memory leak?

A memory leak occurs when a program keeps references to objects that it
no longer needs. Because those objects remain reachable, the garbage
collector cannot reclaim their memory.

For example, an application might keep creating event listeners or
storing objects without cleaning them up when they are no longer needed.

Memory tools, including heap snapshots, can help investigate these
problems.

## 21. Device Toolbar

The **Device Toolbar** lets you test how a webpage looks at different
viewport sizes.

Open DevTools and click the device toolbar icon, or use:

`Ctrl + Shift + M`

You can test:

-   Mobile viewport sizes.
-   Tablet viewport sizes.
-   Desktop viewport sizes.
-   Responsive layouts.
-   Different screen dimensions.

### Example

When you build a Todo List, use the Device Toolbar to check whether the
layout fits a mobile screen as well as a desktop screen.

------------------------------------------------------------------------

# Part 3: Practical exercises

Reading is not enough. Open Chrome and practise these activities.

    No. Exercise                                        DevTools area
  ----- ----------------------------------------------- ----------------
      1 Inspect a heading and change its colour.        Elements
      2 Execute JavaScript statements.                  Console
      3 Find a JavaScript error.                        Console
      4 Set a breakpoint and inspect variables.         Sources
      5 Inspect an API request and its response.        Network
      6 Store and retrieve a value.                     Application
      7 Record page activity and inspect performance.   Performance
      8 Test a webpage at mobile and desktop sizes.     Device Toolbar
      9 Inspect Local Storage and Session Storage.      Application
     10 Explore a heap snapshot.                        Memory

## Mini practical exercise: DOM + DevTools

Create a file named `index.html`:

``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Browser Practice</title>
  <style>
    h1 {
      color: blue;
    }
  </style>
</head>
<body>
  <h1 id="heading">Hello, Siva!</h1>
  <button id="changeButton">Change heading</button>

  <script>
    const heading = document.getElementById("heading");
    const changeButton = document.getElementById("changeButton");

    changeButton.addEventListener("click", function () {
      heading.textContent = "I am learning DOM!";
      console.log("The heading was changed.");
    });
  </script>
</body>
</html>
```

### Try these tasks

1.  Open the file in Chrome.
2.  Inspect the heading using Elements.
3.  Change the heading colour using DevTools.
4.  Open Console and click the button.
5.  Check the message in Console.
6.  Open Sources and set a breakpoint inside the click handler.
7.  Reload the page and click the button again.
8.  Use Device Toolbar to test a mobile-sized viewport.

This small exercise connects HTML, CSS, JavaScript, DOM, and DevTools.

------------------------------------------------------------------------

# Part 4: Important interview questions

Try to explain these questions in your own words.

1.  What is browser rendering?
2.  What are the main components of browser architecture?
3.  What is the difference between a rendering engine and a JavaScript
    engine?
4.  What is HTML parsing?
5.  What is DOM?
6.  What is CSSOM?
7.  What is the difference between DOM and CSSOM?
8.  What is a Render Tree?
9.  What is Layout?
10. What is Painting?
11. What is Compositing?
12. What is the Critical Rendering Path?
13. What are Chrome Developer Tools?
14. What is the difference between the Elements and Console tabs?
15. What is a breakpoint?
16. What is the purpose of the Network tab?
17. What is the difference between Local Storage and Session Storage?
18. What are cookies?
19. What is a memory leak?
20. How can you test a responsive webpage?
21. How do you debug JavaScript using Chrome DevTools?

------------------------------------------------------------------------

# Part 5: Learning checklist

Use this checklist to track your progress.

## Browser Rendering

-   [ ] Browser architecture
-   [ ] HTML parsing
-   [ ] DOM
-   [ ] CSS parsing
-   [ ] CSSOM
-   [ ] Render Tree
-   [ ] Layout
-   [ ] Paint
-   [ ] Compositing
-   [ ] Critical Rendering Path

## Chrome Developer Tools

-   [ ] Open DevTools
-   [ ] Elements
-   [ ] Console
-   [ ] Sources
-   [ ] Breakpoints
-   [ ] Network
-   [ ] Application
-   [ ] Local Storage
-   [ ] Session Storage
-   [ ] Cookies
-   [ ] Performance
-   [ ] Memory
-   [ ] Device Toolbar

## Recommended learning order

    Order Topic
  ------- ------------------------------------------
        1 Browser architecture
        2 HTML parsing and DOM
        3 CSS parsing and CSSOM
        4 Render Tree
        5 Layout, Paint, and Compositing
        6 Critical Rendering Path
        7 Chrome DevTools --- Elements and Console
        8 Sources and JavaScript debugging
        9 Network
       10 Application and browser storage
       11 Performance and Memory
       12 Device Toolbar and responsive testing

------------------------------------------------------------------------

# Final summary

The two main topics in this learning module are:

**1. Browser Rendering:** Understand how the browser processes HTML,
CSS, and JavaScript and turns the page into pixels.

**2. Developer Tools:** Learn how to inspect HTML and CSS, execute and
debug JavaScript, monitor API requests, inspect storage, and test
performance and responsive layouts.

> **Learning tip:** First understand the concepts, then practise each
> DevTools feature in Chrome. Focus especially on Elements, Console,
> Sources, and Network while working on your DOM projects.


# Learning References

## 1. DOM – Document Object Model
https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction

## 2. JavaScript DOM Crash Course
https://www.youtube.com/watch?v=0ik6X4DJKCc

## 3. Browser Rendering
https://blog.logrocket.com/how-browser-rendering-works-behind-the-scenes-6782b0e8fb10/

## 4. Chrome Developer Tools
https://developer.chrome.com/docs/devtools/

## 5. Browser APIs – Web Storage
https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API

## 6. Bootstrap CSS Framework
https://getbootstrap.com/docs/

## 7. Postman – API Testing
https://learning.postman.com/docs/introduction/overview/