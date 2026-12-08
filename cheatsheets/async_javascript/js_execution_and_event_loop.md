# How JavaScript Executes Code & The Event Loop

## 1. How JS Executes Code
- JavaScript is single-threaded and synchronous by default: it has one Call Stack, meaning it can only do one thing at a time, executing code line by line.
- Call Stack: A LIFO (Last In, First Out) data structure that tracks which function is currently running. When a function is called, it is pushed onto the stack; when it returns, it is popped off.
- Memory Heap: Where objects, functions, and variables are allocated in memory.

```javascript
function first() {
  console.log("1. Inside first");
  second();
  console.log("3. Back in first");
}

function second() {
  console.log("2. Inside second");
}

first();
// Call stack: first() -> second() -> pops second() -> pops first()
```

---

## 2. Synchronous vs Asynchronous

| Feature | Synchronous (Sync) | Asynchronous (Async) |
| :--- | :--- | :--- |
| **Execution** | Line by line, one task at a time | Starts a task and moves on without waiting |
| **Blocking** | Blocking: slow tasks freeze the rest of the program | Non-blocking: app stays responsive while waiting |
| **Use cases** | Simple math, variable assignments, array loops | Network requests (`fetch`), timers (`setTimeout`), file I/O |

```javascript
// Synchronous
console.log("Step 1");
console.log("Step 2");
console.log("Step 3");
// Output: Step 1 -> Step 2 -> Step 3

// Asynchronous
console.log("Start");
setTimeout(() => {
  console.log("Timer done");
}, 1000);
console.log("End");
// Output: Start -> End -> Timer done
```

---

## 3. Ways to Make Code Asynchronous
1. **Callbacks with Web/Node APIs:** `setTimeout()`, `setInterval()`, DOM event listeners, `fs.readFile()`.
2. **Promises:** `.then()`, `.catch()`, `.finally()`, `fetch()`.
3. **`async` / `await`:** Syntactic sugar over Promises that makes async code look synchronous.

---

## 4. What are Web Browser APIs?
- Web APIs are features provided by the browser environment (not the JavaScript engine itself) that handle asynchronous work outside the Call Stack.
- Examples:
  - `setTimeout` / `setInterval` (Timers)
  - `fetch()` (Network requests)
  - DOM APIs (`document.addEventListener("click", ...)`)
  - `localStorage`, Geolocation, `console`
- *(In Node.js, similar non-blocking APIs like `fs` and `http` are provided by C++ / `libuv`.)*

---

## 5. What is the Event Loop?
- The **Event Loop** is the mechanism that coordinates the Call Stack, Web APIs, and Queues so JavaScript can run asynchronous code without blocking.
- How it works step by step:
  1. Synchronous code runs on the Call Stack.
  2. Async tasks (like `setTimeout` or `fetch`) are handed off to Web APIs.
  3. When a Web API finishes, its callback is placed into a queue:
     - **Microtask Queue (Higher Priority):** Promise callbacks (`.then`, `.catch`, `.finally`), `queueMicrotask`.
     - **Callback / Macrotask Queue (Lower Priority):** `setTimeout`, `setInterval`, DOM events.
  4. The Event Loop continuously checks: *"Is the Call Stack empty?"*
     - If empty, it drains all Microtasks first, then picks one Macrotask and pushes it onto the Call Stack.

```javascript
console.log("1. Sync start");

setTimeout(() => {
  console.log("4. Macrotask (setTimeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3. Microtask (Promise)");
});

console.log("2. Sync end");

// Output order:
// 1. Sync start
// 2. Sync end
// 3. Microtask (Promise)   <-- Microtask runs BEFORE setTimeout even with 0ms!
// 4. Macrotask (setTimeout)
```
