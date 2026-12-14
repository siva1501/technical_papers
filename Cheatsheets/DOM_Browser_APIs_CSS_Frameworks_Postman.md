# DOM, Browser APIs, CSS Frameworks and Postman

# Part 1: DOM – Document Object Model

## 1. What is DOM?

DOM stands for Document Object Model.

The DOM is a programming interface that allows JavaScript to access, change, add, and remove HTML elements.

In simple words:

**DOM connects JavaScript with HTML.**

For example, consider this HTML:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="heading">Hello World</h1>
    <button id="changeButton">Click Me</button>
</body>
</html>
```

JavaScript can access the heading and change its content.

```javascript
const heading = document.getElementById("heading");

heading.textContent = "Welcome to JavaScript!";
```

The heading changes from:

Hello World

To:

Welcome to JavaScript!

## 2. How does the DOM work?

When the browser loads an HTML document:

1. The browser reads the HTML.
2. It creates a DOM tree.
3. JavaScript can access the DOM tree.
4. JavaScript can modify HTML elements.
5. The browser updates the webpage.

Example DOM structure:

```text
        Document
           |
          html
         /    \
       head   body
                |
               h1
                |
           Hello World
```

## 3. Selecting HTML Elements

JavaScript provides different methods to select HTML elements.

### getElementById()

Selects an element using its ID.

```javascript
const heading = document.getElementById("heading");
```

### getElementsByClassName()

Selects elements using their class name.

```javascript
const messages = document.getElementsByClassName("message");
```

### getElementsByTagName()

Selects elements using their HTML tag name.

```javascript
const paragraphs = document.getElementsByTagName("p");
```

### querySelector()

Selects the first matching element using a CSS selector.

```javascript
const heading = document.querySelector("#heading");
const message = document.querySelector(".message");
```

### querySelectorAll()

Selects all matching elements.

```javascript
const messages = document.querySelectorAll(".message");
```

## 4. Changing HTML Content

JavaScript can change the content of HTML elements.

### textContent

Changes or reads text content.

```javascript
const heading = document.querySelector("h1");

heading.textContent = "Hello Siva";
```

### innerHTML

Reads or changes HTML content.

```javascript
const container = document.querySelector("#container");

container.innerHTML = "<h2>Welcome</h2>";
```

Be careful with `innerHTML` when inserting untrusted data because it can introduce cross-site scripting vulnerabilities.

## 5. Changing CSS Using JavaScript

You can modify CSS styles using JavaScript.

```javascript
const heading = document.querySelector("h1");

heading.style.color = "red";
heading.style.fontSize = "30px";
```

### classList

The `classList` property helps manage CSS classes.

```javascript
const heading = document.querySelector("h1");

heading.classList.add("active");
heading.classList.remove("active");
heading.classList.toggle("active");
```

Important methods:

| Method | Purpose |
|---|---|
| add() | Adds a class |
| remove() | Removes a class |
| toggle() | Adds or removes a class |
| contains() | Checks whether a class exists |

## 6. Creating HTML Elements

JavaScript can create new HTML elements dynamically.

```javascript
const newParagraph = document.createElement("p");

newParagraph.textContent = "This is a new paragraph.";

document.body.append(newParagraph);
```

## 7. Removing HTML Elements

You can remove an element using `remove()`.

```javascript
const paragraph = document.querySelector("p");

paragraph.remove();
```

## 8. DOM Events

An event is an action that happens in the browser.

Examples:

- Clicking a button.
- Typing into an input.
- Submitting a form.
- Moving the mouse.
- Pressing a keyboard key.

### addEventListener()

It allows JavaScript to listen for events.

```html
<button id="clickButton">Click Me</button>
```

```javascript
const clickButton = document.querySelector("#clickButton");

clickButton.addEventListener("click", function () {
    console.log("Button clicked!");
});
```

When the user clicks the button, the message appears in the Console.

## 9. Event Object

The event object contains information about an event.

```javascript
document.addEventListener("click", function (event) {
    console.log(event.target);
});
```

`event.target` tells you which element triggered the event.

## 10. Event Bubbling

Event bubbling means an event starts from the target element and moves upward through its parent elements.

Example:

```html
<div id="parent">
    <button id="child">Click Me</button>
</div>
```

```javascript
const parent = document.querySelector("#parent");
const child = document.querySelector("#child");

parent.addEventListener("click", function () {
    console.log("Parent clicked");
});

child.addEventListener("click", function () {
    console.log("Child clicked");
});
```

Clicking the button normally produces:

```text
Child clicked
Parent clicked
```

The click event bubbles from the button to the parent.

## 11. Event Delegation

Event delegation means adding one event listener to a parent element instead of adding separate listeners to many child elements.

Example:

```html
<ul id="items">
    <li>Apple</li>
    <li>Banana</li>
    <li>Orange</li>
</ul>
```

```javascript
const items = document.querySelector("#items");

items.addEventListener("click", function (event) {
    if (event.target.tagName === "LI") {
        console.log(event.target.textContent);
    }
});
```

This is useful when working with dynamically created elements.

## 12. DOM Practical Projects

Practice these projects:

1. Counter Application.
2. Todo List.
3. Form Validation.
4. Dynamic Shopping List.
5. Image Slider.
6. Trello Clone.

---

# Part 2: Browser APIs

## 1. What is a Browser API?

API stands for Application Programming Interface.

A Browser API is a feature provided by the browser that JavaScript can use to interact with the browser environment.

Examples:

| Browser API | Purpose |
|---|---|
| DOM API | Access and modify HTML |
| Fetch API | Make HTTP requests |
| Web Storage API | Store data in the browser |
| Timer API | Schedule code execution |
| Geolocation API | Access location with permission |
| History API | Manage browser navigation |
| Clipboard API | Interact with clipboard data |

## 2. Web Storage API

The Web Storage API allows websites to store data inside the browser.

There are two main types:

1. Local Storage.
2. Session Storage.

Cookies are another browser storage mechanism, but they are not part of the Web Storage API.

## 3. Local Storage

Local Storage stores key-value pairs in the browser.

Important points:

- Data remains after closing the browser.
- Data stays until it is removed or cleared.
- Data is stored as strings.
- It is associated with a website origin.

Example:

```javascript
localStorage.setItem("username", "Siva");

const username = localStorage.getItem("username");

console.log(username);
```

Output:

```text
Siva
```

### Important Local Storage methods

| Method | Purpose |
|---|---|
| setItem() | Store data |
| getItem() | Retrieve data |
| removeItem() | Remove a particular item |
| clear() | Remove all items for that origin |
| key() | Get a key by its index |

## 4. Session Storage

Session Storage stores data for a particular tab's browsing session.

Important points:

- Data is associated with a particular tab session.
- It normally disappears when that tab session ends.
- It stores data as strings.

Example:

```javascript
sessionStorage.setItem("username", "Siva");

const username = sessionStorage.getItem("username");

console.log(username);
```

## 5. Storing Objects in Web Storage

Web Storage stores strings, not JavaScript objects directly.

Use `JSON.stringify()` to convert an object into a string.

```javascript
const employee = {
    name: "Siva",
    role: "Developer"
};

localStorage.setItem("employee", JSON.stringify(employee));
```

Use `JSON.parse()` to convert the string back into an object.

```javascript
const savedEmployee = JSON.parse(
    localStorage.getItem("employee")
);

console.log(savedEmployee.name);
```

## 6. Cookies

Cookies are small pieces of data stored by the browser.

They are commonly used for:

- Login sessions.
- Authentication.
- User preferences.
- Tracking.

Unlike Local Storage and Session Storage, cookies can be automatically included in matching HTTP requests.

Cookies can have security attributes:

- HttpOnly
- Secure
- SameSite
- Expires
- Max-Age

An HttpOnly cookie cannot be accessed through JavaScript.

## 7. Local Storage vs Session Storage vs Cookies

| Feature | Local Storage | Session Storage | Cookies |
|---|---|---|---|
| Lifetime | Until cleared | Tab session | Depends on expiry |
| Sent automatically to server | No | No | Yes, when applicable |
| Stores strings | Yes | Yes | Yes |
| Common usage | Preferences | Temporary tab data | Sessions |

**Security note:** Do not store passwords, secret keys, or sensitive authentication information in Local Storage or Session Storage.

---

# Part 3: CSS Frameworks – Faster UI Development

## 1. What is a CSS Framework?

A CSS framework is a collection of predefined CSS styles and components.

It helps developers build user interfaces faster without writing every CSS rule from scratch.

For example, instead of writing CSS for a button, you can use a ready-made button class from a framework.

## 2. Why do developers use CSS Frameworks?

- Faster development.
- Responsive layouts.
- Reusable components.
- Consistent design.
- Less repetitive CSS.

## 3. Popular CSS Frameworks

### Bootstrap

Bootstrap provides ready-made components such as:

- Buttons.
- Cards.
- Navigation bars.
- Forms.
- Grid layouts.
- Modals.

Example:

```html
<button class="btn btn-primary">
    Click Me
</button>
```

### Tailwind CSS

Tailwind CSS provides utility classes that you combine to create a design.

Example:

```html
<button class="bg-blue-500 text-white p-3 rounded">
    Click Me
</button>
```

### Bulma

Bulma is a CSS framework that uses Flexbox for its layout system.

### Foundation

Foundation provides responsive design tools and reusable UI components.

## 4. Bootstrap vs Tailwind CSS

| Feature | Bootstrap | Tailwind CSS |
|---|---|---|
| Approach | Predefined components and utility classes | Utility-first CSS |
| Styling | Ready-made styles | Compose utility classes |
| Customization | Can customize components | Highly flexible |
| Example | btn btn-primary | bg-blue-500 text-white |

## 5. When should you use a CSS Framework?

Use a CSS framework when:

- Building projects quickly.
- Creating responsive layouts.
- Developing dashboards.
- Building reusable interfaces.

Remember: A CSS framework does not replace CSS knowledge. Learn normal CSS, Flexbox, Grid, and media queries first.

---

# Part 4: Postman – API Testing

## 1. What is Postman?

Postman is a tool used to send HTTP requests and inspect API responses.

It helps developers test APIs without creating a frontend application.

## 2. What is an API?

An API allows two software applications to communicate with each other.

Example:

Imagine you are building a weather application.

Your application sends a request to a weather API.

The server processes the request and sends weather information back.

The application displays that information.

## 3. What is an HTTP Request?

An HTTP request is a message sent by a client to a server.

A request usually contains:

- HTTP method.
- URL.
- Headers.
- Optional request body.

## 4. Important HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace existing data |
| PATCH | Update part of existing data |
| DELETE | Delete data |

## 5. Testing a GET Request

Example API:

https://jsonplaceholder.typicode.com/users

Steps:

1. Open Postman.
2. Create a new HTTP request.
3. Select GET.
4. Enter the API URL.
5. Click Send.
6. Inspect the response.

Example response:

```json
{
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@example.com"
}
```

## 6. Testing a POST Request

POST is commonly used to create a new resource.

Example API:

https://jsonplaceholder.typicode.com/posts

Steps:

1. Select POST.
2. Enter the URL.
3. Open the Body section.
4. Select raw.
5. Select JSON.
6. Enter the data.
7. Click Send.

Example request body:

```json
{
    "title": "Learning JavaScript",
    "body": "Practicing API testing with Postman",
    "userId": 1
}
```

## 7. Request Headers

Headers provide additional information about a request.

Example:

```text
Content-Type: application/json
```

This tells the server that the request body contains JSON data.

## 8. Query Parameters

Query parameters are additional values included in a URL.

Example:

```text
https://jsonplaceholder.typicode.com/posts?userId=1
```

Here:

- `userId` is the parameter name.
- `1` is the parameter value.

## 9. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## 10. Postman Collections

A collection is a group of saved API requests.

For example, an employee application collection might contain:

- GET all employees.
- GET one employee.
- POST employee.
- PUT employee.
- DELETE employee.

Collections help organize and reuse API requests.

---

# Part 5: How These Technologies Work Together

Imagine you are building a Todo application.

| Technology | Responsibility |
|---|---|
| HTML | Create the webpage structure |
| CSS | Style the webpage |
| JavaScript | Add application logic |
| DOM | Add, update, and remove todo items |
| Browser APIs | Store todo information |
| CSS Framework | Build the interface faster |
| Fetch API | Communicate with a backend |
| Postman | Test backend APIs |

## Example Application Flow

1. User enters a todo task.
2. JavaScript reads the input.
3. DOM creates a new todo element.
4. Local Storage saves the task.
5. Fetch API can send the task to a backend server.
6. Postman can be used to test the backend API.

---

# Part 6: Practice Questions

## DOM

1. What is DOM?
2. How does the browser create the DOM?
3. What is the difference between `querySelector()` and `querySelectorAll()`?
4. What is the difference between `textContent` and `innerHTML`?
5. What is `classList`?
6. What is an event listener?
7. What is event bubbling?
8. What is event delegation?

## Browser APIs

1. What is a Browser API?
2. What is Web Storage API?
3. What is Local Storage?
4. What is Session Storage?
5. What are cookies?
6. What is the difference between Local Storage and Session Storage?
7. What is `JSON.stringify()`?
8. What is `JSON.parse()`?

## CSS Frameworks

1. What is a CSS framework?
2. Why do developers use CSS frameworks?
3. What is Bootstrap?
4. What is Tailwind CSS?
5. What is the difference between Bootstrap and Tailwind CSS?

## Postman

1. What is Postman?
2. What is an API?
3. What is an HTTP request?
4. What is the difference between GET and POST?
5. What is the difference between PUT and PATCH?
6. What are request headers?
7. What are query parameters?
8. What is a status code?
9. What is a Postman collection?

---

# Final Learning Roadmap

1. Complete the DOM crash course.
2. Practice selecting and modifying HTML elements.
3. Learn DOM events and event delegation.
4. Build a Todo List project.
5. Learn Browser APIs.
6. Practice Local Storage and Session Storage.
7. Understand Cookies.
8. Learn the basics of Bootstrap or Tailwind CSS.
9. Learn HTTP methods and API fundamentals.
10. Practice GET, POST, PUT, PATCH, and DELETE requests in Postman.\

# Important Learning References

## 1. DOM (Document Object Model)
https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction

## 2. JavaScript DOM Crash Course
https://www.youtube.com/watch?v=0ik6X4DJKCc

## 3. Browser APIs
https://developer.mozilla.org/en-US/docs/Web/API

## 4. Web Storage API (Local Storage & Session Storage)
https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API

## 5. Bootstrap CSS Framework
https://getbootstrap.com/docs/

## 6. HTTP Methods and Status Codes
https://developer.mozilla.org/en-US/docs/Web/HTTP

## 7. Postman – API Testing
https://learning.postman.com/docs/introduction/overview/