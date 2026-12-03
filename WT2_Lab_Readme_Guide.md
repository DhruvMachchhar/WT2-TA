# Web Technology-II -- Practical README Guide

**Course:** 2401CS491 -- Web Technology-II\
**Programme:** B.Tech. Semester IV (D2D)\
**Academic Year:** 2026--27\
**Purpose:** A step-by-step reference for students and Teaching
Assistants during WT-II laboratory practicals.

> This guide follows the selected lab and program numbers from the
> supplied WT-II lab manual. Examples are learning templates; adjust
> file names, values, and routes to match the exact question given by
> the instructor.

## General preparation

Before starting a practical:

1.  Read the complete program statement.
2.  Identify the technology/module required (JavaScript, Node.js,
    Express, MongoDB, or React).
3.  Create a separate folder for the practical.
4.  Open that folder in VS Code.
5.  Create the required files with the exact names used in your code.
6.  Run the program using the appropriate command.
7.  Check the output and explain the important statements.
8.  Save the working code and take a screenshot if your lab submission
    requires it.

### Useful terminal basics

``` bash
# Show the current directory
cd

# Move into a folder
cd folder-name

# Move one folder back
cd ..

# List files (Windows)
dir

# List files (macOS/Linux)
ls
```

------------------------------------------------------------------------

# Lab 1 -- Program 10: Change HTML heading and background using DOM

## Objective

Create an HTML page and use JavaScript DOM methods to change the heading
text and background colour when a button is clicked.

## Concepts

-   **DOM (Document Object Model):** The browser represents an HTML page
    as objects that JavaScript can access and modify.
-   `document.getElementById()`: Finds an HTML element using its `id`.
-   `textContent`: Changes the text inside an element.
-   `style`: Changes an element's inline CSS styles.
-   `addEventListener()`: Runs a function when a specified event occurs.

## Steps

1.  Create a folder named `lab1-program10`.
2.  Create `index.html` and `script.js` inside it.
3.  Add a heading, a button, and link the external JavaScript file.
4.  Select the heading in JavaScript using its ID.
5.  Add a click event to the button.
6.  Change the heading text and background colour inside the event
    function.
7.  Open `index.html` in a browser and click the button.

## Code

**index.html**

``` html
<!DOCTYPE html>
<html>
<head>
    <title>DOM Example</title>
</head>
<body>
    <h1 id="heading">Welcome to WT-II</h1>
    <button id="changeBtn">Change Heading</button>

    <script src="script.js"></script>
</body>
</html>
```

**script.js**

``` javascript
const heading = document.getElementById("heading");
const button = document.getElementById("changeBtn");

button.addEventListener("click", function () {
    heading.textContent = "Heading Changed!";
    document.body.style.backgroundColor = "lightblue";
});
```

## Explanation

-   `getElementById()` selects the heading and button.
-   `addEventListener("click", ...)` waits for the button click.
-   `textContent` changes the heading.
-   `document.body.style.backgroundColor` changes the page background.

**Common mistake:** The ID used in JavaScript must exactly match the ID
written in HTML. Keep the script tag after the elements or use `defer`
in the head.

------------------------------------------------------------------------

# Lab 2 -- Programs 1, 2 and 4: JavaScript events, validation and jQuery

## Program 1 -- Mouse click and keyboard events

### Objective

Demonstrate mouse click and keyboard events on an HTML element.

### Important events

-   `click`: Occurs when an element is clicked.
-   `dblclick`: Occurs when an element is double-clicked.
-   `keydown`: Occurs when a key is pressed.
-   `keyup`: Occurs when a pressed key is released.

### Steps

1.  Create `index.html` and `script.js`.
2.  Add a button and an input field in HTML.
3.  Select both elements in JavaScript.
4.  Attach mouse events to the button.
5.  Attach keyboard events to the input.
6.  Open the page and test each event.

### Example

**index.html**

``` html
<button id="btn">Click Me</button>
<input type="text" id="userInput" placeholder="Type something">

<script src="script.js"></script>
```

**script.js**

``` javascript
const btn = document.getElementById("btn");
const input = document.getElementById("userInput");

btn.addEventListener("click", function () {
    alert("Button clicked!");
});

input.addEventListener("keydown", function (event) {
    console.log("Key pressed:", event.key);
});

input.addEventListener("keyup", function (event) {
    console.log("Key released:", event.key);
});
```

### Explanation

`event` contains information about the event. For keyboard events,
`event.key` tells which key was pressed or released. Use the browser
console to see the messages.

## Program 2 -- Built-in functions and form validation using conditions and Regex

### Objective

Validate a user's name and mobile number using JavaScript conditions and
regular expressions.

### Concepts

-   **Form validation:** Checking user input before accepting or
    processing it.
-   `trim()`: Removes whitespace from the beginning and end of a string.
-   **Regular expression (Regex):** A pattern used to check whether text
    follows a required format.
-   `test()`: Returns `true` if a string matches a regular-expression
    pattern.

### Steps

1.  Create a form with name and mobile-number fields.
2.  Add a submit button.
3.  Prevent the default form submission.
4.  Read the entered values.
5.  Check that the name is not empty.
6.  Validate the name and mobile number using regular expressions.
7.  Display an error or success message.

### Example

``` html
<form id="myForm">
    <input type="text" id="name" placeholder="Enter name">
    <input type="text" id="mobile" placeholder="Enter 10-digit mobile number">
    <button type="submit">Submit</button>
</form>
<p id="message"></p>

<script>
document.getElementById("myForm").addEventListener("submit", function (e) {
    e.preventDefault();

    const name = document.getElementById("name").value.trim();
    const mobile = document.getElementById("mobile").value.trim();

    const namePattern = /^[A-Za-z ]+$/;
    const mobilePattern = /^[0-9]{10}$/;

    if (!namePattern.test(name)) {
        document.getElementById("message").textContent = "Enter a valid name.";
        return;
    }

    if (!mobilePattern.test(mobile)) {
        document.getElementById("message").textContent = "Enter a valid 10-digit mobile number.";
        return;
    }

    document.getElementById("message").textContent = "Form submitted successfully!";
});
</script>
```

### Explanation

-   `e.preventDefault()` stops the browser from refreshing/submitting
    the form normally.
-   `trim()` removes accidental spaces.
-   `/^[A-Za-z ]+$/` allows English letters and spaces.
-   `/^[0-9]{10}$/` checks for exactly 10 digits.
-   `pattern.test(value)` checks whether the input matches the pattern.

**Note:** This is client-side validation for practice. Real applications
must also validate data on the server.

## Program 4 -- jQuery click event

### Objective

Use jQuery to listen for a button click.

### What is jQuery?

jQuery is a JavaScript library that provides shorter syntax for common
tasks such as selecting HTML elements and handling events.

### Steps

1.  Create an HTML page with a button.
2.  Include the jQuery library before your own jQuery script.
3.  Wait until the document is ready.
4.  Select the button using a jQuery selector.
5.  Attach a click event using `.click()` or `.on("click", ...)`.
6.  Test the button in the browser.

### Example

``` html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery Click</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>
<body>
    <button id="btn">Click Me</button>

    <script>
        $(document).ready(function () {
            $("#btn").on("click", function () {
                alert("Button clicked using jQuery!");
            });
        });
    </script>
</body>
</html>
```

### Explanation

-   `$()` is the jQuery function used to select elements or run code.
-   `$(document).ready()` runs the code after the HTML document is
    ready.
-   `$("#btn")` selects the element whose ID is `btn`.
-   `.on("click", function () { ... })` attaches a click-event handler.

**Common mistake:** Load jQuery before writing or running code that uses
`$`.

------------------------------------------------------------------------

# Lab 3 -- Program 1, 5, 6, 8 and 9: ES6 JavaScript

## Program 1 -- Difference between `var`, `let` and `const`

### Objective

Understand how `var`, `let`, and `const` declare variables in
JavaScript.

  Feature                              `var`            `let`         `const`
  ------------------------------------ ---------------- ------------- -------------
  Scope                                Function scope   Block scope   Block scope
  Redeclaration in same scope          Allowed          Not allowed   Not allowed
  Reassignment                         Allowed          Allowed       Not allowed
  Must be initialized at declaration   No               No            Yes

### Example

``` javascript
var a = 10;
var a = 20;       // Redeclaration allowed
a = 30;           // Reassignment allowed

let b = 10;
// let b = 20;    // Error: cannot redeclare in same scope
b = 20;           // Reassignment allowed

const c = 10;
// c = 20;        // Error: reassignment not allowed
```

### Block-scope example

``` javascript
if (true) {
    var x = 10;
    let y = 20;
    const z = 30;
}

console.log(x); // 10
// console.log(y); // ReferenceError
// console.log(z); // ReferenceError
```

### Explanation

-   `var` is function-scoped, so it is not limited to the `if` block.
-   `let` and `const` are block-scoped, so they are accessible only
    inside the block where they are declared.
-   Use `const` by default when the variable will not be reassigned, and
    `let` when reassignment is needed. Avoid `var` in modern JavaScript
    unless demonstrating it.

**Important:** A `const` object or array can still have its
properties/elements changed. `const` prevents reassignment of the
variable binding; it does not make the object deeply immutable.

## Program 5 -- Spread operator

### Objective

Copy one array into another and combine two arrays using the spread
operator.

### What is the spread operator?

The spread operator (`...`) expands the elements of an iterable, such as
an array, into individual elements.

### Example

``` javascript
const first = [10, 20, 30];

// Copy array
const second = [...first];

console.log("Copied array:", second);

// Combine arrays
const third = [40, 50];

const combined = [...first, ...third];

console.log("Combined array:", combined);
```

### Explanation

-   `[...first]` creates a new array containing the elements of `first`.
-   `[...first, ...third]` combines elements from both arrays.
-   The original arrays remain unchanged when the new array is modified.

## Program 6 -- Rest parameter

### Objective

Create a function that accepts multiple numbers and displays all
received arguments.

### What is the rest parameter?

The rest parameter (`...`) collects multiple function arguments into a
single array. It must be the last parameter in the function parameter
list.

### Example

``` javascript
function displayNumbers(...numbers) {
    console.log(numbers);
}

displayNumbers(10, 20, 30, 40, 50);
```

**Output**

``` text
[10, 20, 30, 40, 50]
```

### Difference between spread operator and rest parameter

  -----------------------------------------------------------------------
  Spread operator                     Rest parameter
  ----------------------------------- -----------------------------------
  Expands elements                    Collects arguments

  Used in function calls, arrays and  Used in function parameter
  other expressions                   definitions

  Example: `Math.max(...arr)`         Example: `function test(...values)`
  -----------------------------------------------------------------------

**Easy way to remember:** Spread = expand; Rest = collect.

## Program 8 -- `for...in` loop

### Objective

Display all property names and values of a student object.

### What is `for...in`?

The `for...in` loop iterates over the enumerable property keys of an
object.

### Example

``` javascript
const student = {
    name: "Dhruv",
    age: 20,
    branch: "CSE"
};

for (let key in student) {
    console.log(key, ":", student[key]);
}
```

**Output**

``` text
name : Dhruv
age : 20
branch : CSE
```

### Explanation

-   `key` stores the current property name.
-   `student[key]` accesses the value of that property.
-   Use `for...in` mainly for object properties. It can also visit
    inherited enumerable properties, so use `Object.keys()` or an
    own-property check when that distinction matters.

## Program 9 -- `for...of` loop

### Objective

Display all elements of an array of student names.

### What is `for...of`?

The `for...of` loop iterates over the values of an iterable, such as an
array or string.

### Example

``` javascript
const students = ["Dhruv", "Uchit", "Hitesh"];

for (let name of students) {
    console.log(name);
}
```

**Output**

``` text
Dhruv
Uchit
Hitesh
```

### Difference between `for...in` and `for...of`

  -----------------------------------------------------------------------
  `for...in`                          `for...of`
  ----------------------------------- -----------------------------------
  Iterates over property keys         Iterates over values

  Commonly used with objects          Commonly used with arrays and other
                                      iterables

  `for (let key in obj)`              `for (let value of arr)`
  -----------------------------------------------------------------------

**Remember:** `for...in` gives keys; `for...of` gives values.

------------------------------------------------------------------------

# Lab 4 -- Program 11: List all local npm packages

## Objective

List all packages installed locally in a Node.js project.

## What is npm?

npm (Node Package Manager) is used to install, update, remove, and
manage packages in Node.js projects.

## Steps

1.  Open the terminal.
2.  Move into the Node.js project folder.
3.  Confirm that the folder contains `package.json`.
4.  Run the command below.

``` bash
npm list
```

To display only top-level packages:

``` bash
npm list --depth=0
```

## Explanation

-   `npm list` displays the dependency tree of installed packages.
-   `--depth=0` displays only the packages directly installed in the
    project, without listing their nested dependencies.
-   Local packages are generally stored in the project's `node_modules`
    folder.
-   `package.json` records project metadata and dependency declarations.

**Common mistake:** Run the command from the project folder. If packages
have not been installed, run `npm install` first when a valid
`package.json`/lock file is present.

------------------------------------------------------------------------

# Lab 5 -- Program 7 and 10: Node.js OS module

## Introduction to the `os` module

Node.js provides the built-in `os` module to retrieve information about
the operating system and the computer on which the Node.js process is
running.

No separate npm installation is required.

``` javascript
const os = require("os");
```

## Program 7 -- Display total memory and free memory in GB

### Objective

Print the system's total memory and currently free memory in gigabytes.

### Steps

1.  Create a file named `memory.js`.
2.  Import the built-in `os` module.
3.  Use `os.totalmem()` to get total memory in bytes.
4.  Use `os.freemem()` to get free memory in bytes.
5.  Convert bytes into gigabytes.
6.  Print both values.

### Code

``` javascript
const os = require("os");

const totalMemory = os.totalmem();
const freeMemory = os.freemem();

const totalGB = (totalMemory / (1024 * 1024 * 1024)).toFixed(2);
const freeGB = (freeMemory / (1024 * 1024 * 1024)).toFixed(2);

console.log("Total Memory:", totalGB, "GB");
console.log("Free Memory:", freeGB, "GB");
```

Run:

``` bash
node memory.js
```

### Why do we divide by `1024 * 1024 * 1024`?

`os.totalmem()` and `os.freemem()` return values in bytes. To convert
bytes into gigabytes using the binary conversion commonly used in
computing:

``` text
1 KB = 1024 bytes
1 MB = 1024 KB
1 GB = 1024 MB
```

Therefore:

``` text
GB = bytes / (1024 × 1024 × 1024)
```

`.toFixed(2)` displays two digits after the decimal point.

**Why is this program useful?** It demonstrates how Node.js can read
system-level information. Free memory changes as programs use and
release memory, so the displayed value can change between runs.

## Program 10 -- CPU cores and network interface details

### Objective

Print: - Number of CPU cores. - Model name of each CPU core. - Network
interface details.

### Steps

1.  Create `systemInfo.js`.
2.  Import the `os` module.
3.  Use `os.cpus()` to get CPU information.
4.  Print the number of CPU entries.
5.  Loop through the CPU array and print each model.
6.  Use `os.networkInterfaces()` to get network interface details.
7.  Print the returned information.

### Code

``` javascript
const os = require("os");

const cpuInfo = os.cpus();

console.log("Number of CPU cores:", cpuInfo.length);

cpuInfo.forEach((cpu, index) => {
    console.log("CPU", index + 1, ":", cpu.model);
});

console.log("Network Interface Details:");
console.log(os.networkInterfaces());
```

Run:

``` bash
node systemInfo.js
```

### Explanation

-   `os.cpus()` returns an array containing information about logical
    CPU cores.
-   `cpuInfo.length` gives the number of entries in that array (logical
    processors, not necessarily physical cores).
-   `cpu.model` gives the CPU model string.
-   `os.networkInterfaces()` returns network-interface information,
    including addresses and address families.

**Common mistake:** The number returned by `os.cpus().length` represents
logical CPU entries and may differ from the number of physical CPU
cores.

------------------------------------------------------------------------

# Lab 6 -- Programs 1, 2, 5 and 6: Node.js core modules

## Program 1 -- `child_process.exec()`

### Objective

Run a shell command from a Node.js program to check the installed
Node.js version.

### What is `child_process`?

The `child_process` module allows a Node.js application to create child
processes and execute operating-system commands.

### Code

``` javascript
const { exec } = require("child_process");

exec("node -v", function (error, stdout, stderr) {
    if (error) {
        console.log("Error:", error.message);
        return;
    }

    if (stderr) {
        console.log("Standard Error:", stderr);
    }

    console.log("Node Version:", stdout);
});
```

Run:

``` bash
node execDemo.js
```

### Explanation

-   `exec()` runs a command in a shell.
-   `error` contains information if the command fails.
-   `stdout` contains normal command output.
-   `stderr` contains standard error output.
-   The callback runs after the command completes.

## Program 2 -- `child_process.spawn()`

### Objective

Use `spawn()` to execute a command that displays files and folders in
the current directory.

### What is `spawn()`?

`spawn()` starts a child process and provides its output as streams. It
is useful for commands that may produce a large amount of output.

### Windows example

``` javascript
const { spawn } = require("child_process");

const process = spawn("cmd", ["/c", "dir"]);

process.stdout.on("data", function (data) {
    console.log(data.toString());
});

process.stderr.on("data", function (data) {
    console.log("Error:", data.toString());
});

process.on("close", function (code) {
    console.log("Process exited with code:", code);
});
```

### macOS/Linux alternative

Use:

``` javascript
const process = spawn("ls", ["-la"]);
```

Keep the same stream and close-event handlers.

### Explanation

-   `spawn(command, args)` starts a process.
-   `stdout` receives normal output in chunks.
-   `stderr` receives error output in chunks.
-   The `close` event indicates that the process has ended.

**Difference between `exec()` and `spawn()`**

  -----------------------------------------------------------------------
  `exec()`                            `spawn()`
  ----------------------------------- -----------------------------------
  Runs command through a shell        Starts a process directly by
                                      default

  Collects output and provides it in  Provides output as streams
  a callback                          

  Convenient for short output         Useful for large/continuous output
  -----------------------------------------------------------------------

Avoid passing untrusted user input into shell commands.

## Program 5 -- Create a URL object using a base URL

### Objective

Create a URL object with a base URL, append a pathname and query
parameter, and print the final URL.

### Code

``` javascript
const myURL = new URL("/products", "https://example.com");

myURL.searchParams.append("category", "laptop");
myURL.searchParams.append("price", "50000");

console.log("Final URL:", myURL.href);
console.log("Protocol:", myURL.protocol);
console.log("Hostname:", myURL.hostname);
console.log("Pathname:", myURL.pathname);
console.log("Query:", myURL.search);
```

### Explanation

-   `new URL(path, base)` creates a URL using a base address.
-   `/products` becomes the pathname.
-   `searchParams.append()` adds query parameters.
-   `.href` returns the complete URL.
-   `.protocol`, `.hostname`, `.pathname`, and `.search` access
    individual URL parts.

## Program 6 -- EventEmitter and custom event

### Objective

Create an EventEmitter instance, register a `greet` event, and trigger
it manually using `.emit()`.

### What is EventEmitter?

Node.js uses the EventEmitter class to create and handle custom events.
A listener function runs when its registered event is emitted.

### Code

``` javascript
const EventEmitter = require("events");

const event = new EventEmitter();

event.on("greet", function () {
    console.log("Hello! Welcome to Node.js events.");
});

event.emit("greet");
```

### Explanation

-   `require("events")` imports the events module.
-   `new EventEmitter()` creates an event emitter object.
-   `.on("greet", callback)` registers a listener.
-   `.emit("greet")` triggers the event.
-   The registered callback executes when the event is emitted.

**Remember:** `.on()` listens; `.emit()` triggers.

------------------------------------------------------------------------

# Lab 7 -- Synchronous/asynchronous concepts, Programs 6 and 10

## Synchronous vs asynchronous execution

### Synchronous execution

Synchronous code executes one operation at a time. The next operation
waits until the current operation finishes.

### Asynchronous execution

Asynchronous operations allow the program to continue executing other
code while waiting for an operation to complete. A callback, Promise, or
`async/await` can handle the result later.

### Example: synchronous file reading

``` javascript
const fs = require("fs");

console.log("First");

const data = fs.readFileSync("info.txt", "utf8");

console.log(data);
console.log("Last");
```

The file-reading operation completes before the next statement runs.

### Example: asynchronous file reading

``` javascript
const fs = require("fs");

console.log("First");

fs.readFile("info.txt", "utf8", function (err, data) {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data);
});

console.log("Last");
```

The `Last` message can appear before the file content because
`readFile()` uses a callback after the asynchronous operation completes.

### Difference

  -----------------------------------------------------------------------
  Synchronous                         Asynchronous
  ----------------------------------- -----------------------------------
  Current operation blocks further    Program can continue while the
  execution in that flow              operation is pending

  Simpler sequential flow             Uses callbacks, Promises, or
                                      `async/await`

  Example: `fs.readFileSync()`        Example: `fs.readFile()`
  -----------------------------------------------------------------------

**Why is asynchronous programming useful?** It helps Node.js handle I/O
operations without blocking the main JavaScript execution flow while
waiting for file, network, or database operations.

## Program 6 -- Create a folder using `fs.mkdir()`

### Objective

Create a folder named `my-data` and display an appropriate message if it
already exists.

### Code

``` javascript
const fs = require("fs");

fs.mkdir("my-data", function (err) {
    if (err) {
        if (err.code === "EEXIST") {
            console.log("Folder already exists.");
        } else {
            console.log("Error:", err.message);
        }
        return;
    }

    console.log("Folder created successfully.");
});
```

### Explanation

-   `require("fs")` imports the File System module.
-   `fs.mkdir()` creates a directory.
-   The callback receives an error if the operation fails.
-   `err.code === "EEXIST"` checks whether the folder already exists.
-   If there is no error, the folder was created successfully.

## Program 10 -- Monitor file changes using `fs.watch()`

### Objective

Monitor changes in `watchme.txt` and print `File Changed` when the file
changes.

### Steps

1.  Create `watchme.txt` in the same folder as the JavaScript file.
2.  Create `watch.js`.
3.  Import the `fs` module.
4.  Use `fs.watch()` to monitor the file.
5.  Print a message when a change event occurs.
6.  Run the program and edit/save `watchme.txt`.

### Code

``` javascript
const fs = require("fs");

fs.watch("watchme.txt", function (eventType, filename) {
    if (eventType === "change") {
        console.log("File Changed");
    }
});
```

Run:

``` bash
node watch.js
```

### Explanation

-   `fs.watch()` monitors a file or directory for changes.
-   `eventType` can indicate a `"change"` or `"rename"` event.
-   When the file content is changed and saved, the callback may run.
-   The exact number and timing of events can vary by operating system.

**Common mistake:** Do not expect the program to exit immediately. The
watcher keeps the process active. Press `Ctrl + C` to stop it.

------------------------------------------------------------------------

# Lab 8 -- General steps: Create and run an HTTP server using Node.js

## Objective

Create a basic web server using Node.js's built-in `http` module.

## What is an HTTP server?

An HTTP server receives requests from clients (such as browsers) and
sends responses back.

## Steps

1.  Create a project folder, for example `http-server`.
2.  Open it in VS Code.
3.  Create a file named `server.js`.
4.  Import the built-in `http` module.
5.  Create a server using `http.createServer()`.
6.  Handle the incoming request and send a response.
7.  Start the server using `.listen()`.
8.  Open the server URL in a browser.

## Example code

**server.js**

``` javascript
const http = require("http");

const server = http.createServer(function (req, res) {
    res.writeHead(200, { "Content-Type": "text/html" });

    res.end("<h1>Hello World from Node.js HTTP Server!</h1>");
});

server.listen(3000, function () {
    console.log("Server running at http://localhost:3000");
});
```

## Run the server

``` bash
node server.js
```

Open:

``` text
http://localhost:3000
```

## Important methods and properties

-   `http.createServer(callback)`: Creates an HTTP server.
-   `req`: Contains information about the incoming request, such as URL
    and method.
-   `res`: Used to send a response to the client.
-   `res.writeHead()`: Sets the HTTP status code and response headers.
-   `res.end()`: Ends the response and can send response content.
-   `server.listen(port)`: Starts listening on the specified port.

## How to create multiple pages

Use `req.url` to identify the requested path.

``` javascript
const http = require("http");

const server = http.createServer(function (req, res) {
    res.writeHead(200, { "Content-Type": "text/html" });

    if (req.url === "/") {
        res.end("<h1>Home Page</h1>");
    } else if (req.url === "/about") {
        res.end("<h1>About Page</h1>");
    } else if (req.url === "/contact") {
        res.end("<h1>Contact Page</h1>");
    } else {
        res.writeHead(404, { "Content-Type": "text/html" });
        res.end("<h1>404 - Page Not Found</h1>");
    }
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Common mistake:** If port 3000 is already in use, choose another
available port or stop the other process.

------------------------------------------------------------------------

# Lab 9 -- General steps: Create and run an Express server

## Objective

Create a basic web server using Express.js and implement simple routes.

## What is Express.js?

Express.js is a web framework for Node.js. It simplifies server
creation, request handling, and routing.

## Steps

1.  Create a folder named `express-server`.
2.  Open the folder in VS Code.
3.  Initialize the Node.js project.
4.  Install Express.
5.  Create `server.js`.
6.  Import Express and create an application.
7.  Define routes using HTTP methods such as `app.get()`.
8.  Start the server using `app.listen()`.
9.  Open the route URLs in a browser.

## Commands

``` bash
npm init -y
npm install express
```

## Example code

**server.js**

``` javascript
const express = require("express");

const app = express();

app.get("/", function (req, res) {
    res.send("<h1>Home Page</h1>");
});

app.get("/about", function (req, res) {
    res.send("<h1>About Page</h1>");
});

app.get("/contact", function (req, res) {
    res.send("<h1>Contact Page</h1>");
});

app.listen(3000, function () {
    console.log("Express server running on port 3000");
});
```

Run:

``` bash
node server.js
```

Open:

``` text
http://localhost:3000
http://localhost:3000/about
http://localhost:3000/contact
```

## Important Express methods

-   `express()`: Creates an Express application.
-   `app.get(path, callback)`: Handles GET requests for a path.
-   `res.send()`: Sends a response.
-   `app.listen(port, callback)`: Starts the server.

**Common mistake:** Install Express in the project folder where
`package.json` is located.

------------------------------------------------------------------------

# Lab 10 -- Program 2: Demonstrate Mongoose functions

## Objective

Understand and demonstrate commonly used Mongoose functions.

## What is Mongoose?

Mongoose is an Object Data Modeling (ODM) library for Node.js and
MongoDB. It provides schemas and models to work with MongoDB documents
using JavaScript.

## Install Mongoose

``` bash
npm init -y
npm install mongoose
```

## Important Mongoose concepts

-   **Connection:** Connects the Node.js application to MongoDB.
-   **Schema:** Defines the structure and rules for documents.
-   **Model:** Provides methods to interact with a MongoDB collection.
-   **Document:** An individual record stored in a collection.

## Example

Create `mongooseDemo.js`.

``` javascript
const mongoose = require("mongoose");

// Connect to MongoDB
mongoose.connect("mongodb://127.0.0.1:27017/wt2db")
    .then(() => console.log("MongoDB Connected"))
    .catch((err) => console.log(err));

// Create Schema
const studentSchema = new mongoose.Schema({
    name: String,
    branch: String,
    enrollmentNo: String
});

// Create Model
const Student = mongoose.model("Student", studentSchema);

async function demo() {
    try {
        // CREATE
        const newStudent = await Student.create({
            name: "Dhruv",
            branch: "CSE",
            enrollmentNo: "1201"
        });

        console.log("Inserted:", newStudent);

        // READ
        const students = await Student.find();
        console.log("All Students:", students);

        // UPDATE
        const updated = await Student.findByIdAndUpdate(
            newStudent._id,
            { branch: "IT" },
            { new: true }
        );

        console.log("Updated:", updated);

        // DELETE
        const deleted = await Student.findByIdAndDelete(newStudent._id);
        console.log("Deleted:", deleted);

    } catch (err) {
        console.log(err);
    } finally {
        await mongoose.disconnect();
    }
}

mongoose.connection.once("open", demo);
```

Run:

``` bash
node mongooseDemo.js
```

## Important Mongoose functions

  Function                      Use
  ----------------------------- ----------------------------
  `mongoose.connect()`          Connect to MongoDB
  `new mongoose.Schema()`       Define document structure
  `mongoose.model()`            Create a model
  `Model.create()`              Insert a document
  `Model.find()`                Find multiple documents
  `Model.findOne()`             Find one matching document
  `Model.findById()`            Find a document by ID
  `Model.findByIdAndUpdate()`   Update a document by ID
  `Model.findByIdAndDelete()`   Delete a document by ID

**Important:** MongoDB must be running and accessible at the connection
URL. The example uses a local MongoDB server. The connection and
operations are asynchronous, so `await` is used inside an `async`
function.

------------------------------------------------------------------------

# Lab 11 -- Programs 1 and 2: Middleware in Express

## What is middleware?

Middleware is a function that runs during the request-response cycle. It
can access the request (`req`), response (`res`), and the `next()`
function.

## Why is middleware required?

Middleware is used to:

-   Log incoming requests.
-   Read and parse request bodies.
-   Check authentication or permissions.
-   Handle common request-processing tasks.
-   Serve static files.
-   Handle errors.

Middleware helps avoid repeating the same request-processing code in
every route.

## Program 1 -- Demonstrate middleware in Express

### Steps

1.  Create an Express project.
2.  Install Express.
3.  Create `server.js`.
4.  Create a middleware function.
5.  Use `app.use()` to register it.
6.  Call `next()` to pass control to the next middleware or route.
7.  Create a route and test it.

### Code

``` javascript
const express = require("express");

const app = express();

// Custom middleware
function myMiddleware(req, res, next) {
    console.log("Middleware executed");
    console.log("Request URL:", req.url);
    next();
}

// Register middleware
app.use(myMiddleware);

app.get("/", function (req, res) {
    res.send("Home Page");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Explanation

-   `myMiddleware` is a middleware function.
-   `req` contains request information.
-   `res` is used to send the response.
-   `next()` passes control forward.
-   `app.use(myMiddleware)` registers middleware for incoming requests
    that match its mount path.

**Important:** If middleware neither sends a response nor calls
`next()`, the request may remain pending.

## Program 2 -- Static middleware in Express

### What is static middleware?

Static middleware serves files such as HTML, CSS, JavaScript, images,
and other assets directly from a folder.

Express provides `express.static()` for this purpose.

### Steps

1.  Create an Express project.
2.  Create a folder named `public`.
3.  Put a file such as `index.html` inside `public`.
4.  Register `express.static("public")` in the Express application.
5.  Start the server.
6.  Open the static file URL in a browser.

### Folder structure

``` text
static-demo/
│
├── server.js
├── package.json
└── public/
    ├── index.html
    └── style.css
```

### Code

**server.js**

``` javascript
const express = require("express");

const app = express();

// Serve static files from public folder
app.use(express.static("public"));

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**public/index.html**

``` html
<!DOCTYPE html>
<html>
<head>
    <title>Static Middleware</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Hello from Static Middleware!</h1>
</body>
</html>
```

**public/style.css**

``` css
body {
    background-color: lightblue;
    text-align: center;
}
```

Open:

``` text
http://localhost:3000/
```

### Explanation

-   `express.static("public")` tells Express to serve files from the
    `public` folder.
-   The browser can request the files without creating a separate route
    for each file.
-   `index.html` is served for the root path when it is present in the
    static directory.

------------------------------------------------------------------------

# Lab 12 -- General steps: Create a CRUD API using Express and MongoDB

## Objective

Create a RESTful CRUD API using Node.js, Express, and MongoDB. The lab
manual specifies a Faculty CRUD API for this lab.

## What is a REST API?

A REST API allows a client to communicate with a server using HTTP
requests and responses.

## CRUD operations and HTTP methods

  Operation   HTTP method   Example endpoint
  ----------- ------------- ----------------------
  Create      POST          `/api/faculties`
  Read all    GET           `/api/faculties`
  Read one    GET           `/api/faculties/:id`
  Update      PUT           `/api/faculties/:id`
  Delete      DELETE        `/api/faculties/:id`

## Required packages

``` bash
npm init -y
npm install express mongoose cors
npm install --save-dev nodemon
```

## Suggested folder structure

As requested for this lab, keep the project to `routes`, `controllers`,
and `models`. Do not create a separate middleware folder.

``` text
faculty-api/
│
├── models/
│   └── Faculty.js
│
├── controllers/
│   └── facultyController.js
│
├── routes/
│   └── facultyRoutes.js
│
├── server.js
├── package.json
└── .gitignore
```

### Purpose of each folder

-   `models/`: Defines the MongoDB document structure using Mongoose
    schemas.
-   `controllers/`: Contains the functions that perform CRUD operations.
-   `routes/`: Defines API endpoints and connects them to controller
    functions.
-   `server.js`: Connects the application, registers middleware and
    routes, and starts the server.

## Step 1 -- Create the model

**models/Faculty.js**

``` javascript
const mongoose = require("mongoose");

const facultySchema = new mongoose.Schema({
    facultyName: {
        type: String,
        required: true
    },
    facultyExp: {
        type: Number,
        required: true
    },
    facultyImage: {
        type: String
    }
});

const Faculty = mongoose.model("Faculty", facultySchema);

module.exports = Faculty;
```

## Step 2 -- Create the controller

**controllers/facultyController.js**

``` javascript
const Faculty = require("../models/Faculty");

// CREATE
exports.createFaculty = async (req, res) => {
    try {
        const faculty = await Faculty.create(req.body);
        res.status(201).json(faculty);
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
};

// READ ALL
exports.getFaculties = async (req, res) => {
    try {
        const faculties = await Faculty.find();
        res.json(faculties);
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
};

// READ ONE
exports.getFacultyById = async (req, res) => {
    try {
        const faculty = await Faculty.findById(req.params.id);

        if (!faculty) {
            return res.status(404).json({ message: "Faculty not found" });
        }

        res.json(faculty);
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
};

// UPDATE
exports.updateFaculty = async (req, res) => {
    try {
        const faculty = await Faculty.findByIdAndUpdate(
            req.params.id,
            req.body,
            { new: true, runValidators: true }
        );

        if (!faculty) {
            return res.status(404).json({ message: "Faculty not found" });
        }

        res.json(faculty);
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
};

// DELETE
exports.deleteFaculty = async (req, res) => {
    try {
        const faculty = await Faculty.findByIdAndDelete(req.params.id);

        if (!faculty) {
            return res.status(404).json({ message: "Faculty not found" });
        }

        res.json({ message: "Faculty deleted successfully" });
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
};
```

## Step 3 -- Create the routes

**routes/facultyRoutes.js**

``` javascript
const express = require("express");
const router = express.Router();

const facultyController = require("../controllers/facultyController");

router.post("/", facultyController.createFaculty);
router.get("/", facultyController.getFaculties);
router.get("/:id", facultyController.getFacultyById);
router.put("/:id", facultyController.updateFaculty);
router.delete("/:id", facultyController.deleteFaculty);

module.exports = router;
```

## Step 4 -- Create the main server

**server.js**

``` javascript
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const facultyRoutes = require("./routes/facultyRoutes");

const app = express();

app.use(cors());
app.use(express.json());

// Register routes
app.use("/api/faculties", facultyRoutes);

// Connect MongoDB and start server
mongoose.connect("mongodb://127.0.0.1:27017/facultyDB")
    .then(() => {
        console.log("MongoDB Connected");

        app.listen(3000, () => {
            console.log("Server running on port 3000");
        });
    })
    .catch((err) => console.log("MongoDB Error:", err));
```

## Step 5 -- Run the API

Make sure MongoDB is running, then execute:

``` bash
node server.js
```

Or use nodemon:

``` bash
npx nodemon server.js
```

## Step 6 -- Test the API

Use Postman or another API client.

  Method   URL                                        Purpose
  -------- ------------------------------------------ -------------------
  POST     `http://localhost:3000/api/faculties`      Add faculty
  GET      `http://localhost:3000/api/faculties`      Get all faculties
  GET      `http://localhost:3000/api/faculties/ID`   Get one faculty
  PUT      `http://localhost:3000/api/faculties/ID`   Update faculty
  DELETE   `http://localhost:3000/api/faculties/ID`   Delete faculty

Example POST JSON body:

``` json
{
    "facultyName": "ABC",
    "facultyExp": 5,
    "facultyImage": "faculty.jpg"
}
```

## Important concepts to explain to students

-   `express.json()` parses incoming JSON request bodies and makes the
    data available in `req.body`.
-   `cors()` allows requests from a different origin when permitted by
    the CORS configuration.
-   `req.params.id` reads the ID from the URL.
-   `req.body` contains data sent by the client.
-   `router` groups related endpoints.
-   The controller contains the actual operation logic.
-   The model communicates with MongoDB through Mongoose.

**Note:** This is a teaching example. For a production application, add
stronger input validation, restricted CORS settings,
authentication/authorization where required, and safe handling of
database errors.

------------------------------------------------------------------------

# Lab 14 -- React development environment and useful commands

## What is React?

React is a JavaScript library used to build user interfaces using
reusable components.

## Prerequisites

-   Node.js installed.
-   npm installed (included with Node.js).
-   VS Code or another code editor.
-   A web browser.

Check installations:

``` bash
node -v
npm -v
```

## Create a React app using Create React App (CRA)

The command used in the traditional CRA-based lab workflow is:

``` bash
npx create-react-app my-app
```

Move into the project:

``` bash
cd my-app
```

Start the development server:

``` bash
npm start
```

The app generally opens at:

``` text
http://localhost:3000
```

> **Tooling note:** Create React App is a legacy/deprecated project
> setup choice for new React applications. Use it when following this
> lab's CRA workflow. For new projects outside this lab requirement,
> consider a currently recommended setup such as Vite.

## Important React/npm commands

  Command                         Purpose
  ------------------------------- -----------------------------------------
  `node -v`                       Check Node.js version
  `npm -v`                        Check npm version
  `npx create-react-app my-app`   Create a CRA React project
  `cd my-app`                     Move into the project
  `npm start`                     Start CRA development server
  `npm install`                   Install dependencies from package files
  `npm install package-name`      Install a package
  `npm uninstall package-name`    Remove a package
  `npm list --depth=0`            List top-level local packages
  `npm run build`                 Create a production build
  `npm test`                      Run configured tests
  `Ctrl + C`                      Stop the running development server

## Basic CRA folder structure

``` text
my-app/
│
├── node_modules/
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── App.css
│   └── index.js
├── package.json
└── package-lock.json
```

### Important files

-   `public/index.html`: Contains the root HTML page.
-   `src/index.js`: Entry point that renders the React application.
-   `src/App.js`: Main application component.
-   `src/App.css`: Styles for the application component.
-   `package.json`: Project details, scripts, and dependencies.
-   `node_modules/`: Installed packages.

**Common mistake:** Run `npm start` from inside the React project
folder, not from its parent folder.

------------------------------------------------------------------------

# Lab 16 -- Props, event handling and conditional rendering

## Program 1 -- Props in React

### What are props?

Props (properties) are used to pass data from a parent component to a
child component. Props are read-only in the receiving component.

### Steps

1.  Create a parent component.
2.  Create a child component.
3.  Pass data to the child using attributes.
4.  Receive the data through the child component's props parameter.
5.  Display the received values.

### Example

**Student.js**

``` jsx
function Student(props) {
    return (
        <div>
            <h2>{props.name}</h2>
            <p>Branch: {props.branch}</p>
        </div>
    );
}

export default Student;
```

**App.js**

``` jsx
import Student from "./Student";

function App() {
    return (
        <div>
            <Student name="Dhruv" branch="CSE" />
            <Student name="Uchit" branch="CSE" />
        </div>
    );
}

export default App;
```

### Explanation

-   `name` and `branch` are props.
-   The parent passes values to the child.
-   The child accesses them using `props.name` and `props.branch`.
-   The same child component can be reused with different data.

## Program 2 -- Event handling in React

### What is event handling?

Event handling means executing a function in response to an action such
as a button click or input change.

### Example

``` jsx
function App() {

    function handleClick() {
        alert("Button clicked!");
    }

    return (
        <div>
            <button onClick={handleClick}>
                Click Me
            </button>
        </div>
    );
}

export default App;
```

### Important rules

-   React event names use camelCase, such as `onClick` and `onChange`.
-   Pass a function reference: `onClick={handleClick}`.
-   Do not call the function immediately: `onClick={handleClick()}` is
    generally incorrect for this use.
-   Use an arrow function when passing an argument:
    `onClick={() => handleDelete(id)}`.

## Program 3 -- Conditional rendering

### What is conditional rendering?

Conditional rendering means displaying an element only when a particular
condition is true.

### Example using `if`

``` jsx
function App() {
    const isDisplay = true;

    if (isDisplay) {
        return <h1>Welcome Student!</h1>;
    }

    return <h1>Element is hidden</h1>;
}

export default App;
```

### Example using logical AND (`&&`)

``` jsx
function App() {
    const isDisplay = true;

    return (
        <div>
            {isDisplay && <h1>Welcome Student!</h1>}
        </div>
    );
}

export default App;
```

### Explanation

-   If `isDisplay` is `true`, the heading is displayed.
-   If `isDisplay` is `false`, the heading is not displayed.
-   `&&` renders the right-hand expression only when the condition is
    truthy.

------------------------------------------------------------------------

# Lab 17 -- Rules and usage of the `map()` method in React

## What is `map()`?

`map()` is a JavaScript array method that creates a new array by
applying a function to every element of the original array.

In React, it is commonly used to display arrays of students, faculties,
products, or other records.

## Basic syntax

``` javascript
array.map((item) => {
    return item;
});
```

## Example: Display students

``` jsx
function App() {

    const students = [
        { id: 1, name: "Dhruv", branch: "CSE" },
        { id: 2, name: "Uchit", branch: "CSE" },
        { id: 3, name: "Hitesh", branch: "IT" }
    ];

    return (
        <div>
            <h2>Student List</h2>

            {students.map((s) => (
                <div key={s.id}>
                    <h3>{s.name}</h3>
                    <p>{s.branch}</p>
                </div>
            ))}
        </div>
    );
}

export default App;
```

## How does it work?

1.  React evaluates the `map()` expression.
2.  `map()` visits each array element.
3.  `s` represents the current student object.
4.  JSX is returned for each student.
5.  React displays the resulting list of elements.

## Important rules

1.  Use `map()` when you want to transform each array element into JSX.
2.  Return JSX from the callback.
3.  Give each repeated element a stable, unique `key`.
4.  Prefer a unique ID as the key instead of the array index when
    records can be inserted, deleted, or reordered.
5.  Use parentheses for concise JSX returns:
    `map((item) => (<div>...</div>))`.
6.  Do not use `map()` when you only need to perform an action without
    creating a new array; `forEach()` may be more appropriate.

## Common mistakes

**Missing key**

``` jsx
students.map((s) => <p>{s.name}</p>)
```

Better:

``` jsx
students.map((s) => <p key={s.id}>{s.name}</p>)
```

**Forgetting to return JSX with curly braces**

Incorrect:

``` jsx
students.map((s) => {
    <p key={s.id}>{s.name}</p>
})
```

Correct:

``` jsx
students.map((s) => {
    return <p key={s.id}>{s.name}</p>;
})
```

Or use parentheses for an implicit return.

------------------------------------------------------------------------

# Lab 18 -- React Routing: Complete basic guide

## What is routing?

Routing allows a React application to display different components based
on the URL without loading a completely new HTML page for every route.

For example:

-   `/` -- Home
-   `/about` -- About
-   `/contact` -- Contact
-   `/services` -- Services

## What is React Router?

React Router is a library used to manage navigation and routing in React
applications.

## Step 1 -- Install React Router

Inside the React project folder, run:

``` bash
npm install react-router-dom
```

## Step 2 -- Create page components

Suggested structure:

``` text
src/
│
├── pages/
│   ├── Home.js
│   ├── About.js
│   ├── Contact.js
│   └── Services.js
│
├── App.js
└── index.js
```

Example `Home.js`:

``` jsx
function Home() {
    return <h1>Home Page</h1>;
}

export default Home;
```

Create similar components for About, Contact, and Services.

## Step 3 -- Configure routes

**App.js**

``` jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

import Home from "./pages/Home";
import About from "./pages/About";
import Contact from "./pages/Contact";
import Services from "./pages/Services";

function App() {
    return (
        <BrowserRouter>

            <nav>
                <Link to="/">Home</Link> |
                <Link to="/about">About</Link> |
                <Link to="/contact">Contact</Link> |
                <Link to="/services">Services</Link>
            </nav>

            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/contact" element={<Contact />} />
                <Route path="/services" element={<Services />} />
            </Routes>

        </BrowserRouter>
    );
}

export default App;
```

## Important routing components

  Component         Purpose
  ----------------- -----------------------------------------
  `BrowserRouter`   Enables browser-based routing
  `Routes`          Groups route definitions
  `Route`           Maps a URL path to an element
  `Link`            Navigates without a full page reload
  `NavLink`         Link that can identify the active route
  `useNavigate()`   Navigates programmatically
  `useParams()`     Reads URL parameters

## Dynamic routing example

A route can contain a dynamic parameter:

``` jsx
<Route path="/student/:id" element={<Student />} />
```

Inside `Student.js`:

``` jsx
import { useParams } from "react-router-dom";

function Student() {
    const { id } = useParams();

    return <h2>Student ID: {id}</h2>;
}

export default Student;
```

Opening `/student/101` displays Student ID: 101.

## Programmatic navigation

``` jsx
import { useNavigate } from "react-router-dom";

function Login() {
    const navigate = useNavigate();

    function handleLogin() {
        navigate("/home");
    }

    return <button onClick={handleLogin}>Login</button>;
}
```

## Important points

-   Use `Link` instead of a normal anchor tag for internal React
    navigation.
-   Place your route definitions inside `BrowserRouter`.
-   Use `Routes` to group `Route` elements.
-   Each `Route` maps a path to an element.
-   For a 404 page, use a wildcard route:

``` jsx
<Route path="*" element={<h1>Page Not Found</h1>} />
```

------------------------------------------------------------------------

# Lab 19 -- React Hooks: `useState()` and `useEffect()`

## What are React Hooks?

Hooks are React functions that allow function components to use React
features such as state and lifecycle-related effects.

## Program 1 -- `useState()`

### What is `useState()`?

`useState()` is a React Hook used to store and update component state.

### Syntax

``` jsx
const [state, setState] = useState(initialValue);
```

-   `state`: Current state value.
-   `setState`: Function used to update the state.
-   `initialValue`: Initial state value.

### Example: Counter

``` jsx
import React, { useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>

            <button onClick={() => setCount(count - 1)}>
                Decrement
            </button>
        </div>
    );
}

export default Counter;
```

### Explanation

1.  `useState(0)` initializes the count to 0.
2.  `count` stores the current value.
3.  `setCount()` updates the value.
4.  When state changes, React re-renders the component.

**Important:** Do not directly change state like `count = count + 1`.
Use the setter function.

## Program 2 -- `useEffect()`

### What is `useEffect()`?

`useEffect()` is a React Hook used to perform side effects in a
component, such as fetching data, setting up subscriptions, or
interacting with browser APIs.

### Syntax

``` jsx
useEffect(() => {
    // Side effect

    return () => {
        // Optional cleanup
    };
}, [dependencies]);
```

### Example: Run effect once after initial mount

``` jsx
import React, { useEffect } from "react";

function App() {

    useEffect(() => {
        console.log("Component mounted");
    }, []);

    return <h1>Welcome to React</h1>;
}

export default App;
```

### Dependency-array behaviour

  Dependency array      Behaviour
  --------------------- --------------------------------------------------
  No dependency array   Effect runs after every committed render
  `[]`                  Effect runs after initial mount
  `[count]`             Effect runs after mount and when `count` changes

### Example: Effect when count changes

``` jsx
import React, { useState, useEffect } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    useEffect(() => {
        document.title = "Count: " + count;
    }, [count]);

    return (
        <div>
            <h2>{count}</h2>
            <button onClick={() => setCount(count + 1)}>
                Increase
            </button>
        </div>
    );
}

export default Counter;
```

### Explanation

-   The effect runs after React commits the updated UI.
-   `count` is in the dependency array.
-   When `count` changes, the effect runs again and updates the browser
    tab title.

**Important:** In React development Strict Mode, effects may run an
extra setup/cleanup cycle to help identify problems. Do not assume a
development effect always runs exactly once.

------------------------------------------------------------------------

# Lab 20 -- Create a simple calculator using React

## Objective

Create a calculator that performs addition, subtraction, multiplication,
and division.

## Steps

1.  Create a React component named `Calculator.js`.
2.  Import `useState`.
3.  Create state variables for the first number, second number, and
    result.
4.  Create input fields for both numbers.
5.  Create buttons for the four operations.
6.  Write a function for each operation or use one common function.
7.  Display the result.
8.  Handle division by zero.

## Example code

**Calculator.js**

``` jsx
import React, { useState } from "react";

function Calculator() {

    const [num1, setNum1] = useState("");
    const [num2, setNum2] = useState("");
    const [result, setResult] = useState("");

    const calculate = (operator) => {
        const a = Number(num1);
        const b = Number(num2);

        if (num1 === "" || num2 === "") {
            setResult("Enter both numbers");
            return;
        }

        if (operator === "+") {
            setResult(a + b);
        } else if (operator === "-") {
            setResult(a - b);
        } else if (operator === "*") {
            setResult(a * b);
        } else if (operator === "/") {
            if (b === 0) {
                setResult("Cannot divide by zero");
            } else {
                setResult(a / b);
            }
        }
    };

    return (
        <div>
            <h2>Simple Calculator</h2>

            <input
                type="number"
                value={num1}
                onChange={(e) => setNum1(e.target.value)}
                placeholder="First Number"
            />

            <input
                type="number"
                value={num2}
                onChange={(e) => setNum2(e.target.value)}
                placeholder="Second Number"
            />

            <br />

            <button onClick={() => calculate("+")}>+</button>
            <button onClick={() => calculate("-")}>-</button>
            <button onClick={() => calculate("*")}>*</button>
            <button onClick={() => calculate("/")}>/</button>

            <h3>Result: {result}</h3>
        </div>
    );
}

export default Calculator;
```

## Explanation

-   `useState()` stores input values and the result.
-   `onChange` updates the input state.
-   `Number()` converts input strings into numbers.
-   `calculate()` performs the selected operation.
-   Division by zero is handled separately.

To use it in `App.js`:

``` jsx
import Calculator from "./Calculator";

function App() {
    return <Calculator />;
}

export default App;
```

------------------------------------------------------------------------

# Lab 21 -- React CRUD using a static array

## Objective

Perform Create, Read, Update, and Delete operations on products stored
in a React state array.

## What is CRUD?

  Operation   Meaning
  ----------- -------------------------
  Create      Add a new record
  Read        Display records
  Update      Edit an existing record
  Delete      Remove a record

## Important concepts

-   `useState()`: Stores the array and form data.
-   `map()`: Displays records and creates an updated array.
-   `filter()`: Removes a selected record.
-   `concat()`: Adds a new record without modifying the original array.
-   `editId`: Stores the ID of the record being edited.
-   `nextId`: Stores the next automatically assigned ID.

## General steps

1.  Create a component such as `CrudProducts.js`.
2.  Create a state array containing initial products.
3.  Create form state for the input fields.
4.  Create an automatic ID state.
5.  Create an `editId` state initialized to `null`.
6.  Handle input changes.
7.  In the submit function, check whether `editId` is `null`.
8.  If `editId` is not `null`, update the matching record using `map()`.
9.  Otherwise, create a new record using `concat()` and increment the
    ID.
10. Create an edit function to load selected data into the form.
11. Create a delete function using `filter()`.
12. Display records using `map()` inside a table.

## Basic code structure

``` jsx
import React, { useState } from "react";

function CrudProducts() {

    const [product, setProduct] = useState([
        { id: 1, name: "Laptop", price: 50000 },
        { id: 2, name: "Mouse", price: 500 }
    ]);

    const [form, setForm] = useState({
        name: "",
        price: ""
    });

    const [nextId, setNextId] = useState(3);
    const [editId, setEditId] = useState(null);

    const handleChange = (e) => {
        setForm({
            name: e.target.name === "name" ? e.target.value : form.name,
            price: e.target.name === "price" ? e.target.value : form.price
        });
    };

    const handleSubmit = (e) => {
        e.preventDefault();

        if (!form.name || !form.price) {
            alert("Please fill all fields");
            return;
        }

        if (editId !== null) {
            const updatedList = product.map((p) => {
                if (p.id === editId) {
                    return {
                        id: p.id,
                        name: form.name,
                        price: Number(form.price)
                    };
                }

                return p;
            });

            setProduct(updatedList);
            setEditId(null);

        } else {
            const newProduct = {
                id: nextId,
                name: form.name,
                price: Number(form.price)
            };

            setProduct(product.concat(newProduct));
            setNextId(nextId + 1);
        }

        setForm({ name: "", price: "" });
    };

    const handleEdit = (p) => {
        setForm({
            name: p.name,
            price: p.price
        });

        setEditId(p.id);
    };

    const handleDelete = (id) => {
        const updatedList = product.filter((p) => p.id !== id);
        setProduct(updatedList);

        if (editId === id) {
            setEditId(null);
            setForm({ name: "", price: "" });
        }
    };

    return (
        <div>
            <h2>Product CRUD</h2>

            <form onSubmit={handleSubmit}>
                <input
                    name="name"
                    value={form.name}
                    onChange={handleChange}
                    placeholder="Product Name"
                />

                <input
                    name="price"
                    type="number"
                    value={form.price}
                    onChange={handleChange}
                    placeholder="Product Price"
                />

                <button type="submit">
                    {editId !== null ? "Update" : "Add"}
                </button>
            </form>

            <table border="1" cellPadding="10">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Name</th>
                        <th>Price</th>
                        <th>Actions</th>
                    </tr>
                </thead>

                <tbody>
                    {product.map((p) => (
                        <tr key={p.id}>
                            <td>{p.id}</td>
                            <td>{p.name}</td>
                            <td>{p.price}</td>
                            <td>
                                <button
                                    type="button"
                                    onClick={() => handleEdit(p)}
                                >
                                    Edit
                                </button>

                                <button
                                    type="button"
                                    onClick={() => handleDelete(p.id)}
                                >
                                    Delete
                                </button>
                            </td>
                        </tr>
                    ))}
                </tbody>
            </table>
        </div>
    );
}

export default CrudProducts;
```

## How the CRUD flow works

### Create

-   User fills the form.
-   `editId` is `null`.
-   Create a new object using `nextId`.
-   Add it using `product.concat(newProduct)`.
-   Increment `nextId`.

### Read

-   `product.map()` visits every product.
-   JSX creates a table row for each product.
-   `key={p.id}` provides a stable key.

### Update

-   Clicking Edit loads the selected product into the form.
-   `editId` stores the selected product's ID.
-   Submit checks `editId`.
-   `map()` returns an updated object for the matching ID and returns
    other records unchanged.
-   The ID remains the same.

### Delete

-   Clicking Delete passes the selected ID.
-   `filter()` keeps all records whose IDs do not match.
-   `setProduct()` updates the array.

**Important:** This is static-array CRUD. Data is stored in React state,
so it is not permanently saved in a database and will reset when the
application is reloaded.

------------------------------------------------------------------------

# Lab 22 and Lab 23 -- MockAPI and React CRUD

## What is MockAPI?

MockAPI is an online service that provides mock REST API endpoints. It
allows students to practise API operations such as GET, POST, PUT, and
DELETE without creating their own backend or database.

MockAPI stores sample resources on the service and provides an API URL
that a React application can call.

## Lab 22 -- Create a MockAPI project

The lab manual specifies the following Faculty fields:

1.  `FacultyID`
2.  `FacultyName`
3.  `FacultyExp`
4.  `FacultyImage`

### General steps

1.  Open the MockAPI website: https://mockapi.io/
2.  Sign up or log in.
3.  Create a new project.
4.  Create a resource named `faculties`.
5.  Add the required fields:
    -   `FacultyID`
    -   `FacultyName`
    -   `FacultyExp`
    -   `FacultyImage`
6.  Add sample faculty records.
7.  Copy the resource API endpoint.
8.  Test the endpoint in a browser or API client.

**Note:** MockAPI may provide its own record ID automatically. If the
practical specifically requires a `FacultyID` field, add and use that
field as part of the resource data too.

## What is an API endpoint?

An API endpoint is a URL through which a client can access or modify a
resource.

Example format:

``` text
https://YOUR_PROJECT.mockapi.io/api/v1/faculties
```

Use the actual endpoint copied from your MockAPI project.

## Lab 23 -- Perform CRUD using MockAPI and React

The lab manual specifies different minimum API counts:

  Practical            Minimum MockAPI resources/APIs
  ------------------ --------------------------------
  Lab 23 Program 1                                  3
  Lab 23 Program 2                                  8
  Lab 23 Program 3                                 15

Follow the minimum required by the assigned program.

## HTTP methods used

  Method   Purpose
  -------- ---------------------------
  GET      Fetch records
  POST     Add a new record
  PUT      Update an existing record
  DELETE   Delete a record

## Step 1 -- Create a React application

``` bash
npx create-react-app mockapi-crud
cd mockapi-crud
npm start
```

## Step 2 -- Store the API URL

Use the actual endpoint copied from MockAPI.

``` javascript
const API_URL = "YOUR_MOCKAPI_ENDPOINT";
```

## Step 3 -- Fetch records (READ)

``` javascript
const fetchFaculties = async () => {
    const response = await fetch(API_URL);
    const data = await response.json();

    setFaculties(data);
};
```

Call `fetchFaculties()` when the component loads, usually using
`useEffect()`.

## Step 4 -- Add a record (CREATE)

``` javascript
const addFaculty = async (faculty) => {
    const response = await fetch(API_URL, {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(faculty)
    });

    const data = await response.json();
    console.log(data);
};
```

## Step 5 -- Update a record (UPDATE)

``` javascript
const updateFaculty = async (id, updatedFaculty) => {
    const response = await fetch(`${API_URL}/${id}`, {
        method: "PUT",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(updatedFaculty)
    });

    const data = await response.json();
    console.log(data);
};
```

## Step 6 -- Delete a record (DELETE)

``` javascript
const deleteFaculty = async (id) => {
    const response = await fetch(`${API_URL}/${id}`, {
        method: "DELETE"
    });

    if (!response.ok) {
        throw new Error("Unable to delete faculty");
    }
};
```

## Step 7 -- Display data in React

``` jsx
{faculties.map((faculty) => (
    <div key={faculty.id}>
        <h3>{faculty.FacultyName}</h3>
        <p>Experience: {faculty.FacultyExp}</p>
        <img
            src={faculty.FacultyImage}
            alt={faculty.FacultyName}
            width="100"
        />
    </div>
))}
```

## Step 8 -- Important React concepts

-   Use `useState()` to store API records and form values.
-   Use `useEffect()` to fetch records when the component loads.
-   Use `fetch()` to communicate with the API.
-   Use `async/await` to handle asynchronous requests.
-   Use `JSON.stringify()` to convert JavaScript objects into JSON
    request bodies.
-   Use `response.json()` to parse JSON responses.
-   Check `response.ok` to detect unsuccessful HTTP responses.
-   Refresh the displayed list after creating, updating, or deleting a
    record.

## Example: Fetch data when the component loads

``` jsx
import React, { useState, useEffect } from "react";

function FacultyList() {

    const [faculties, setFaculties] = useState([]);

    const API_URL = "YOUR_MOCKAPI_ENDPOINT";

    useEffect(() => {
        fetchFaculties();
    }, []);

    const fetchFaculties = async () => {
        try {
            const response = await fetch(API_URL);

            if (!response.ok) {
                throw new Error("Failed to fetch faculties");
            }

            const data = await response.json();
            setFaculties(data);

        } catch (error) {
            console.log(error.message);
        }
    };

    return (
        <div>
            <h2>Faculty List</h2>

            {faculties.map((faculty) => (
                <div key={faculty.id}>
                    <h3>{faculty.FacultyName}</h3>
                    <p>{faculty.FacultyExp} years</p>
                </div>
            ))}
        </div>
    );
}

export default FacultyList;
```

**Common mistakes**

1.  Using the wrong API endpoint.
2.  Forgetting to set the `Content-Type` header for JSON requests.
3.  Forgetting `JSON.stringify()` in POST and PUT requests.
4.  Using the wrong record ID in the URL.
5.  Not checking `response.ok`.
6.  Forgetting to update the React state after an API operation.
7.  Using field names in React that do not match the fields created in
    MockAPI.
8.  Forgetting that API calls are asynchronous.

------------------------------------------------------------------------

# Quick revision -- Important commands and concepts

## Node.js and npm

``` bash
node -v
npm -v
npm init -y
npm install express
npm install mongoose
npm install cors
npm install --save-dev nodemon
npm list --depth=0
node server.js
npx nodemon server.js
```

## React

``` bash
npx create-react-app my-app
cd my-app
npm start
npm install react-router-dom
npm run build
```

## Important JavaScript methods

  -----------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------
  `map()`                             Creates a new array by transforming
                                      each element

  `filter()`                          Creates a new array containing
                                      elements that pass a condition

  `find()`                            Returns the first matching element

  `forEach()`                         Executes a function for each array
                                      element

  `includes()`                        Checks whether a string or array
                                      contains a value

  `concat()`                          Combines arrays or adds elements
                                      into a new array

  `trim()`                            Removes whitespace from the ends of
                                      a string

  `test()`                            Tests a string against a regular
                                      expression
  -----------------------------------------------------------------------

## Important React concepts

  Concept                 Purpose
  ----------------------- -------------------------------------------------
  Components              Reusable UI building blocks
  JSX                     JavaScript syntax extension used to describe UI
  Props                   Pass data from parent to child
  Event handling          Respond to user actions
  Conditional rendering   Display UI based on a condition
  `map()`                 Render lists
  Routing                 Navigate between pages
  `useState()`            Store component state
  `useEffect()`           Perform side effects
  CRUD                    Create, Read, Update, Delete
  `fetch()`               Make HTTP requests

------------------------------------------------------------------------

# Lab demonstration checklist for Teaching Assistants

Use this checklist while guiding students during practical sessions.

-   [ ] Student understands the objective of the program.
-   [ ] Student can identify the required files and folders.
-   [ ] Student knows which package or module is required.
-   [ ] Student can explain the important functions and methods.
-   [ ] Student can run the program without errors.
-   [ ] Student can explain the output.
-   [ ] Student can identify and fix common errors.
-   [ ] Student can make a small modification to the program
    independently.

## Final note

This README is a practical guide for the selected WT-II programs. Always
follow the exact practical statement, required output, and instructions
given by the faculty. The examples here are intended to help students
understand the workflow and concepts rather than replace their own
implementation and practice.
