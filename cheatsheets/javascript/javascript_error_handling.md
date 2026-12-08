# Error Handling in Javascript

- Errors happen when code encounters unexpected input, missing data, network failures, or bugs.
- Without error handling, an uncaught error immediately **crashes** the script or stops execution.

---

## 1. `try...catch` (and `finally`)

- **`try`**: Wrap code that might throw an error.
- **`catch (error)`**: Runs **only if** an error is thrown inside the `try` block.
- **`finally`** *(optional)*: Always runs after `try`/`catch`, whether an error occurred or not (useful for cleanup like closing connections or hiding loading spinners).

```javascript
try {
  const data = JSON.parse("{ invalid json }");
  console.log(data);
} catch (error) {
  console.log("Failed to parse JSON:", error.message);
} finally {
  console.log("Cleanup complete.");
}
```

---

## 2. Importance of the `catch` Block

- **Prevents application crashes:** Keeps the rest of your program running instead of halting completely.
- **Graceful fallback:** Lets you show a helpful message to the user or return a safe default value.
- **Debugging and logging:** Gives you access to the `error` object so you can log what went wrong and where.
- **Warning — Never swallow errors silently:** An empty `catch (error) {}` hides bugs and makes debugging much harder. Always log or handle the error meaningfully.

```javascript
function getUsername(jsonString) {
  try {
    const user = JSON.parse(jsonString);
    return user.name;
  } catch (error) {
    console.error("Could not read user data:", error.message);
    return "Guest"; // Safe fallback instead of crashing
  }
}

console.log(getUsername("bad-input")); // "Guest"
```

---

## 3. Throwing Errors (`throw`)

- Use `throw` to create your own custom errors when something invalid happens (e.g., bad function arguments, failed validation).
- When `throw` executes, the current function stops immediately and jumps to the nearest `catch` block.

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  console.error("Error:", error.message); // Error: Cannot divide by zero
}
```

---

## 4. `throw new Error("Error message here")` vs `throw "Error message here"`

- You *can* technically `throw` any value in JavaScript (strings, numbers, objects), **but you should always use `new Error(...)`**.

### `throw new Error("Error message here")` (Recommended)
- Creates a proper `Error` object with:
  - `error.name` (e.g., `"Error"`, `"TypeError"`)
  - `error.message` (`"Error message here"`)
  - `error.stack` (the **stack trace** showing the exact file, line number, and function calls)
- Works with `error instanceof Error` checks.

### `throw "Error message here"` (Avoid)
- Throws a plain string primitive, **not** an `Error` object.
- **No stack trace** — you won't know which file or line caused the error.
- Breaks code that expects `error.message` (reading `"Error message".message` returns `undefined`).

```javascript
// Bad: throwing a plain string
try {
  throw "Something went wrong";
} catch (err) {
  console.log(err.message); // undefined
  console.log(err.stack);   // undefined (no stack trace!)
}

// Good: throwing an Error object
try {
  throw new Error("Something went wrong");
} catch (err) {
  console.log(err.name);    // "Error"
  console.log(err.message); // "Something went wrong"
  console.log(err.stack);   // Full stack trace with file & line numbers
}
```

---

## 5. Reading Error Messages and Tracing the Stack Trace

> **Practice tip:** Practice reading error messages and tracing stack traces daily for 2 weeks with different examples. This is one of the highest-leverage debugging skills.

When an error occurs, JavaScript prints three key pieces of information:
1. **Error Type** (e.g., `TypeError`, `ReferenceError`, `SyntaxError`) — tells you *what kind* of mistake happened.
2. **Error Message** — explains *why* it failed.
3. **Stack Trace** — shows the **call chain** from where the error happened (top) back to where it was called (bottom), with `file:line:column`.

### Example Code & Stack Trace
```javascript
function getUserEmail(user) {
  return user.email.toLowerCase(); // Line 2: crashes if user is null/undefined
}

function processOrder(order) {
  const email = getUserEmail(order.customer); // Line 6
  console.log("Sending receipt to:", email);
}

processOrder({ id: 101 }); // Line 10: order.customer is undefined!
```

**Output:**
```text
TypeError: Cannot read properties of undefined (reading 'email')
    at getUserEmail (app.js:2:15)
    at processOrder (app.js:6:17)
    at Object.<anonymous> (app.js:10:1)
```

### How to Trace It Step by Step
1. **Read the top line first:**
   - `TypeError`: You tried to access a property on a non-object (`undefined`).
   - `Cannot read properties of undefined (reading 'email')`: Specifically, `user` was `undefined` when `.email` was accessed.
2. **Look at the top frame of the stack trace:**
   - `at getUserEmail (app.js:2:15)` — the crash happened on **line 2** inside `getUserEmail`.
3. **Follow the frames downward to find the root cause:**
   - `at processOrder (app.js:6:17)` — `getUserEmail` was called on **line 6** with `order.customer`.
   - `at Object.<anonymous> (app.js:10:1)` — `processOrder` was called on **line 10** with `{ id: 101 }`, which is missing `customer`.
4. **Fix the root cause:** Either pass `customer` or validate `order.customer` before accessing `.email`.

### Common Built-in Error Types
- **`ReferenceError`**: Using a variable that has not been declared (or accessing `let`/`const` before initialization).
- **`TypeError`**: Performing an operation on the wrong type (e.g., calling a non-function, reading a property of `undefined` or `null`).
- **`SyntaxError`**: Invalid JavaScript syntax (e.g., missing bracket, invalid `JSON.parse()` input).
- **`RangeError`**: A number or array length is outside its valid range (e.g., infinite recursion causing `Maximum call stack size exceeded`).
