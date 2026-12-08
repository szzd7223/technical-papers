# Promisifying Callbacks & Promise Static Methods

## 1. How to Promisify an Asynchronous Callback-Based Function
- Promisifying means wrapping an older callback-based function inside `new Promise((resolve, reject) => ...)` so you can use `.then()` / `.catch()` or `async` / `await`.

### Example 1: Promisifying `setTimeout`
```javascript
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

delay(1000).then(() => console.log("1 second passed!"));
```

### Example 2: Promisifying `fs.readFile` (Node.js)
```javascript
const fs = require("fs");

// Manual wrapper
function readFilePromise(filePath) {
  return new Promise((resolve, reject) => {
    fs.readFile(filePath, "utf8", (err, data) => {
      if (err) {
        reject(err); // Reject on error
        return;
      }
      resolve(data); // Resolve with file contents
    });
  });
}

readFilePromise("./notes.txt")
  .then((content) => console.log(content))
  .catch((err) => console.error("Read failed:", err.message));
```

- **Built-in Node.js shortcut:** `util.promisify()` automatically converts standard `(err, result)` callback functions into Promise-returning functions:
```javascript
const util = require("util");
const fs = require("fs");

const readFileAsync = util.promisify(fs.readFile);
```

---

## 2. Promise Static Methods

### `Promise.resolve(value)`
- Returns a Promise that is already fulfilled with the given value. Useful for testing or wrapping sync values in a Promise.

```javascript
Promise.resolve("Hello").then((msg) => console.log(msg)); // "Hello"
```

### `Promise.reject(error)`
- Returns a Promise that is already rejected with the given error.

```javascript
Promise.reject(new Error("Something went wrong"))
  .catch((err) => console.error(err.message)); // "Something went wrong"
```

---

### `Promise.all(promises)`
- Waits for all promises to fulfill and returns an array of their results (in the same order).
- **Fail-fast:** If any single promise rejects, `Promise.all` immediately rejects with that error.

```javascript
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3])
  .then((results) => console.log(results)) // [10, 20, 30]
  .catch((err) => console.error(err));
```

---

### `Promise.allSettled(promises)`
- Waits for all promises to settle (whether fulfilled or rejected). Never rejects.
- Returns an array of result objects with `{ status: "fulfilled", value }` or `{ status: "rejected", reason }`.

```javascript
const p1 = Promise.resolve("OK");
const p2 = Promise.reject(new Error("Failed"));

Promise.allSettled([p1, p2]).then((results) => {
  console.log(results);
  // [
  //   { status: "fulfilled", value: "OK" },
  //   { status: "rejected", reason: Error: Failed }
  // ]
});
```

---

### `Promise.any(promises)`
- Resolves as soon as any one promise fulfills (ignores rejections unless *all* reject).
- If all promises reject, it rejects with an `AggregateError`.

```javascript
const slow = new Promise((res) => setTimeout(() => res("Slow"), 500));
const fast = new Promise((res) => setTimeout(() => res("Fast"), 100));
const failing = Promise.reject(new Error("Fail"));

Promise.any([failing, slow, fast])
  .then((winner) => console.log(winner)); // "Fast"
```

---

### `Promise.race(promises)`
- Settles as soon as the first promise settles (whether it fulfills or rejects).
- Great for implementing timeouts.

```javascript
const fetchRequest = new Promise((res) => setTimeout(() => res("Data"), 2000));
const timeout = new Promise((_, rej) => setTimeout(() => rej(new Error("Timed out")), 500));

Promise.race([fetchRequest, timeout])
  .then((data) => console.log(data))
  .catch((err) => console.error(err.message)); // "Timed out"
```

---

## Quick Comparison

| Method | Resolves when... | Rejects when... |
| :--- | :--- | :--- |
| `Promise.all` | All fulfill | Any one rejects (fail-fast) |
| `Promise.allSettled` | All settle (fulfilled or rejected) | Never rejects |
| `Promise.any` | First one fulfills | All reject (`AggregateError`) |
| `Promise.race` | First one fulfills | First one rejects |
