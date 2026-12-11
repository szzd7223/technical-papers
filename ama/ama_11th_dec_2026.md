# JavaScript & Web Development: Quick Notes

## 1. `map()` without a return

`map()` creates a new array using the value returned by the callback. If
you omit `return`, each item in the new array is `undefined`.

``` js
const result = [1, 2, 3].map(n => {
  n * 2; // no return
});
// [undefined, undefined, undefined]
```

## 2. `Date.now()`

Returns the current time as the number of milliseconds since **1 January
1970 (UTC)**.

``` js
const timestamp = Date.now();
```

## 3. Important DOM methods

- `getElementById()`: Select an element by its ID.
- `querySelector()`: Select the first matching CSS selector.
- `querySelectorAll()`: Select all matching elements.
- `createElement()`: Create an element.
- `append()` / `appendChild()`: Add content or an element.
- `remove()`: Remove an element.
- `addEventListener()`: Listen for events.
- `setAttribute()`: Set an attribute.

## 4. CDN

A **Content Delivery Network** is a network of servers distributed
across locations. It delivers files such as images, CSS, JavaScript, and
videos from a server closer to the user, often improving load times.

## 5. Open Graph tags

Open Graph tags control how a page appears when shared on social
platforms.

``` html
<meta property="og:title" content="Page title">
<meta property="og:description" content="Page description">
<meta property="og:image" content="https://example.com/image.jpg">
<meta property="og:url" content="https://example.com/page">
<meta property="og:type" content="website">
```

## 6. `async` and `await`

`async` makes a function return a Promise. `await` pauses that async
function until a Promise settles, then returns its resolved value (or
throws if it rejects).

``` js
async function getData() {
  const response = await fetch("/api/data");
  const data = await response.json();
  return data;
}
```

## 7. Last occurrence of a character in a string

Use `lastIndexOf()`.

``` js
"banana".lastIndexOf("a"); // 5
```

It returns `-1` if the character is not found.

## 8. Callback hell

Callback hell is deeply nested callbacks that make asynchronous code hard
to read, debug, and maintain. Promises and `async`/`await` help avoid it.

## 9. Concurrency in Node.js

Node.js handles many I/O operations concurrently using its event loop
and non-blocking APIs. Use `Promise.all()` to start independent
asynchronous tasks together. For CPU-intensive JavaScript work, use
worker threads or separate processes.

## 10. JavaScript event loop

The event loop coordinates the call stack and task queues. When the call
stack is empty, it processes queued work. Promise callbacks (microtasks)
are processed before the next task such as a timer callback.

## 11. Append an element to the DOM

Create the element, set it up, then append it to a parent.

``` js
const item = document.createElement("li");
item.textContent = "New item";
document.querySelector("ul").append(item);
```

## 12. Parameters vs. arguments

-   **Parameters** are variable names listed in a function definition.
-   **Arguments** are the actual values passed when calling the
    function.

``` js
function greet(name) { // name is a parameter
  console.log(`Hello, ${name}`);
}

greet("Sam"); // "Sam" is an argument
```

## 13. Two components of an execution context

Commonly described in two phases:

- **Memory creation phase**: Sets up memory for variables and functions.
- **Execution phase**: Runs the code.

An execution context also holds variable bindings and a `this` binding.

## 14. `null` vs. `undefined`

-   `undefined` usually means a value has not been assigned.
-   `null` is an intentional absence of a value.

``` js
let a;
const b = null;

console.log(a); // undefined
console.log(b); // null
```

## 15. DOM

The **Document Object Model (DOM)** is a tree-like representation of an
HTML document. JavaScript can use it to read, change, add, or remove
page elements and respond to user events.
