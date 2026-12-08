# Functions in Javascript

- A function is a reusable block of code designed to perform a specific task.
- Functions help keep code modular, readable, and easier to maintain.

## Different Ways of Declaring a Function

### 1. Function Declaration
- Defined using the `function` keyword followed by a name.
- Hoisted, so it can be called before it is defined in the code.

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Alice")); // Hello, Alice!
```

### 2. Function Expression
- A function is assigned to a variable.
- Can be anonymous or named.
- Not hoisted like function declarations; cannot be called before the assignment.

```javascript
const greet = function (name) {
  return `Hello, ${name}!`;
};

console.log(greet("Bob")); // Hello, Bob!
```

### 3. Arrow Function
- Introduced in ES6 for a shorter syntax.
- Uses `=>` instead of the `function` keyword.
- Does not have its own `this` or `arguments` binding.
- Supports implicit return when written as a single expression without `{}`.

```javascript
// Standard arrow function
const add = (a, b) => {
  return a + b;
};

// Implicit return (single expression)
const multiply = (a, b) => a * b;

console.log(add(2, 3));      // 5
console.log(multiply(2, 3)); // 6
```

### 4. Immediately Invoked Function Expression (IIFE)
- A function that runs as soon as it is defined.
- Useful for creating an isolated scope and avoiding polluting the global scope.

```javascript
(function () {
  console.log("Runs immediately!");
})();
```

### 5. Function Constructor
- Created dynamically using the `Function` constructor.
- Rarely used because it is harder to read, slower, and has security risks similar to `eval`.

```javascript
const subtract = new Function("a", "b", "return a - b");
console.log(subtract(10, 4)); // 6
```

---

## Function Hoisting

- **Hoisting** is JavaScript's behavior of moving declarations to the top of their scope before code execution.
- **Function declarations** are **fully hoisted** (both the name and the function body), so you can call them before they appear in the file.

```javascript
sayHello(); // "Hello!" (works because of hoisting)

function sayHello() {
  console.log("Hello!");
}
```

- **Function expressions** and **arrow functions** are **not hoisted** with their function body.
- If declared with `let` or `const`, calling them before initialization throws a `ReferenceError` (Temporal Dead Zone).
- If declared with `var`, the variable is hoisted as `undefined`, so calling it throws a `TypeError`.

```javascript
// Using const / let
// greet(); // ReferenceError: Cannot access 'greet' before initialization
const greet = () => {
  console.log("Hi!");
};

// Using var
// sayHi(); // TypeError: sayHi is not a function
var sayHi = function () {
  console.log("Hi!");
};
```

**Best Practice:** Define functions before calling them to keep code predictable and easy to read.

---

## What Happens When a Function Does Not Have a Return Statement

- If a function does not have a `return` statement, it automatically returns **`undefined`**.
- The same happens if a function has an empty `return;` statement with no value.
- Functions without a `return` value are typically used for **side effects** (like logging to the console, updating the DOM, or modifying an array/object).

```javascript
function logMessage(msg) {
  console.log(msg);
  // No return statement
}

const result = logMessage("Hello"); // Logs: Hello
console.log(result);                // undefined
```

```javascript
function checkAge(age) {
  if (age < 18) {
    return; // Early exit without a value
  }
  return "Allowed";
}

console.log(checkAge(15)); // undefined
console.log(checkAge(20)); // "Allowed"
```

### Arrow Function Gotcha
- When using curly braces `{}` in an arrow function, you must explicitly write `return`, otherwise it returns `undefined`.

```javascript
const addWrong = (a, b) => { a + b; };
console.log(addWrong(2, 3)); // undefined

const addRight = (a, b) => a + b;
console.log(addRight(2, 3)); // 5
```
