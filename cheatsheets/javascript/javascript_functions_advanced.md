# Advanced Function Concepts in Javascript

## 1. Closures
- A **closure** is a function that remembers and can access variables from its outer (lexical) scope, **even after the outer function has finished executing**.
- Useful for creating **private state** and function factories.

```javascript
function createCounter() {
  let count = 0; // Private variable

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

---

## 2. Arrow Functions vs Regular Functions

| Feature | Regular Function (`function`) | Arrow Function (`=>`) |
| :--- | :--- | :--- |
| **Syntax** | Longer (`function` keyword) | Shorter; supports implicit return |
| **`this` binding** | Dynamic (depends on *how* it is called) | Lexical (inherits `this` from surrounding scope) |
| **`arguments` object** | Has its own `arguments` object | No `arguments` object (use rest `...args` instead) |
| **Hoisting** | Function declarations are hoisted | Not hoisted |
| **Constructor (`new`)** | Can be used with `new` | Cannot be used as a constructor |

```javascript
const person = {
  name: "Alice",
  regularMethod: function () {
    console.log("Regular:", this.name); // "Alice"
  },
  arrowMethod: () => {
    console.log("Arrow:", this.name);   // undefined (inherits outer `this`)
  }
};

person.regularMethod();
person.arrowMethod();
```

---

## 3. Passing Functions to Other Functions (Callbacks)
- In JavaScript, functions are **first-class citizens** — they can be stored in variables, passed as arguments, and returned from other functions.
- A function passed into another function to be **invoked on demand** (later or conditionally) is called a **callback function**.
- A function that accepts or returns another function is called a **higher-order function**.

```javascript
function processUserInput(name, callback) {
  const formattedName = name.trim().toUpperCase();
  callback(formattedName); // Invoked on demand
}

function greetUser(name) {
  console.log(`Welcome, ${name}!`);
}

processUserInput("  alice  ", greetUser); // "Welcome, ALICE!"

// Or with an inline arrow function:
processUserInput("  bob  ", (name) => {
  console.log(`Goodbye, ${name}!`);
});
```

---

## 4. Named Functions vs Anonymous Functions

### Named Function
- Has an explicit identifier name.
- **Pros:** Easier to debug (the function name appears in **stack traces**), can call itself (recursion), and improves readability.

```javascript
function calculateTotal(price, tax) {
  return price + tax;
}
```

### Anonymous Function
- Has no name of its own (often used as inline callbacks or assigned to a variable).
- **Pros:** Concise for short, one-off callbacks.
- **Cons:** Harder to trace in stack traces (shows as `<anonymous>`) and cannot reference itself by name.

```javascript
// Anonymous function as a callback
setTimeout(function () {
  console.log("Runs after 1 second");
}, 1000);

// Anonymous arrow function
const double = (n) => n * 2;
```

---

## 5. Variable Number of Arguments Passed to Functions

### Rest Parameters (`...args`) — Modern & Recommended
- Collects any number of remaining arguments into a **real Array**, so you can use `.map()`, `.reduce()`, `.filter()`, etc.
- Must be the **last** parameter in the function definition.

```javascript
function sumAll(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}

console.log(sumAll(1, 2));          // 3
console.log(sumAll(1, 2, 3, 4, 5)); // 15
```

### `arguments` Object — Legacy
- Available inside regular functions (not arrow functions).
- It is **array-like**, not a true array (does not have `.map()` or `.reduce()` directly).

```javascript
function logArgs() {
  console.log(arguments.length);
  console.log(arguments[0]);
}

logArgs("a", "b", "c"); // 3, "a"
```
