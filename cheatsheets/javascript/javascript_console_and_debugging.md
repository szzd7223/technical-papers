# Console Methods and Debugging Strategies in Javascript

## 1. Different `console` Methods

- **`console.log()`**: General-purpose logging for values and messages.
- **`console.info()`**: Informational messages (similar to `log`, styled as info in some browsers).
- **`console.warn()`**: Prints a yellow warning icon/message (non-fatal issues).
- **`console.error()`**: Prints a red error message with a stack trace (for errors/failures).
- **`console.table()`**: Displays arrays of objects or objects in a clean, readable table.
- **`console.dir()`**: Displays an interactive tree of an object's properties.
- **`console.time()` / `console.timeEnd()`**: Measures how long a block of code takes to run.
- **`console.group()` / `console.groupEnd()`**: Groups related logs together with indentation.

```javascript
console.log("App started");
console.info("User logged in");
console.warn("API rate limit almost reached");
console.error("Failed to fetch data");

const users = [
  { id: 1, name: "Alice", role: "Admin" },
  { id: 2, name: "Bob", role: "User" }
];
console.table(users);

console.time("loop");
for (let i = 0; i < 100000; i++) {}
console.timeEnd("loop"); // e.g., loop: 2.1ms
```

---

## 2. Debugging Strategies

### 1. Read the Error Message & Stack Trace First
- Identify the **error type** (`TypeError`, `ReferenceError`, `SyntaxError`), **message**, and **line number** in the stack trace before guessing.

### 2. Log with Labels (Object Shorthand)
- Instead of `console.log(x, y)`, wrap variables in `{}` so you see both the name and the value:
```javascript
const price = 100;
const discount = 0.2;
console.log({ price, discount }); // { price: 100, discount: 0.2 }
```

### 3. Check Types and Values
- Many JS bugs come from unexpected `undefined`, `null`, or wrong types (like a string `"5"` instead of `5`).
- Check with `typeof value`, `Array.isArray(value)`, or `console.log(value === undefined)`.

### 4. Isolate the Problem (Divide and Conquer)
- Comment out parts of the code or test a single function with hardcoded sample inputs to narrow down *exactly* which line breaks.

### 5. Use Breakpoints / `debugger`
- Put `debugger;` in your code (or click a line number in VS Code / Chrome DevTools) to pause execution, inspect variables step-by-step, and watch how values change.

### 6. Rubber Duck Debugging
- Explain your code line by line out loud (or in writing) to see where your assumption differs from what the code actually does.
