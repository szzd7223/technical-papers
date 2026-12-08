# Modules in Javascript (`require` and `module.exports`)

- **Modules** let you split your code across multiple files so it stays organized, reusable, and maintainable.
- Node.js uses the **CommonJS** module system by default (`module.exports` to export, `require()` to import).

---

## 1. Exporting a Single Value / Function

```javascript
// math.js
function add(a, b) {
  return a + b;
}

module.exports = add;
```

```javascript
// app.js
const add = require("./math"); // "./" means local file
console.log(add(2, 3)); // 5
```

---

## 2. Exporting Multiple Values (Object Export)

```javascript
// calculator.js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

const PI = 3.14159;

module.exports = {
  add,
  subtract,
  PI
};
```

```javascript
// app.js
// Option A: Import the whole object
const calculator = require("./calculator");
console.log(calculator.add(5, 2)); // 7

// Option B: Destructure only what you need (Recommended)
const { add, PI } = require("./calculator");
console.log(add(5, 2), PI); // 7 3.14159
```

---

## 3. Types of `require()` Imports
- **Local file:** Must start with `./` or `../` (e.g., `require("./utils/helper")`).
- **Built-in Node.js module:** No `./` needed (e.g., `require("fs")`, `require("path")`).
- **Installed npm package:** No `./` needed (e.g., `require("express")`).
