# Modern JavaScript (ES6+) Features

## 1. Spread Operator (`...`)
- Expands an iterable (like an array or string) or an object's properties into individual elements/properties.
- **Immutable:** Great for copying and merging without mutating the originals.

```javascript
// Arrays: copying and merging
const nums1 = [1, 2];
const nums2 = [3, 4];
const combined = [...nums1, ...nums2, 5];
console.log(combined); // [1, 2, 3, 4, 5]

// Objects: shallow copying and updating properties
const user = { name: "Alice", age: 25 };
const updatedUser = { ...user, age: 26, role: "Admin" };
console.log(updatedUser); // { name: "Alice", age: 26, role: "Admin" }

// Function arguments
const values = [10, 50, 20];
console.log(Math.max(...values)); // 50
```

---

## 2. Template Literals
- Enclosed by backticks (`` ` ``) instead of single or double quotes.
- Support **string interpolation** with `${expression}` and **multi-line strings** without `\n`.

```javascript
const name = "Alice";
const score = 95;

// Interpolation
console.log(`Hello, ${name}! Your score is ${score + 5}%.`);

// Multi-line string
const message = `Line 1
Line 2
Line 3`;
console.log(message);
```

---

## 3. Default Parameters
- Allow function parameters to have a fallback value if `undefined` is passed (or if the argument is omitted).

```javascript
function greet(name = "Guest", greeting = "Hello") {
  return `${greeting}, ${name}!`;
}

console.log(greet());                 // "Hello, Guest!"
console.log(greet("Bob"));            // "Hello, Bob!"
console.log(greet("Bob", "Welcome")); // "Welcome, Bob!"
console.log(greet(undefined, "Hi"));  // "Hi, Guest!"
```

---

## 4. Destructuring
- Unpacks values from arrays or properties from objects into distinct variables.

### Array Destructuring (Position-based)
```javascript
const colors = ["red", "green", "blue"];
const [first, second, third] = colors;

console.log(first); // "red"
console.log(third); // "blue"

// Skipping items and using rest (...)
const [primary, , ...others] = ["red", "green", "blue", "yellow"];
console.log(primary); // "red"
console.log(others);  // ["blue", "yellow"]
```

### Object Destructuring (Property-name-based)
```javascript
const user = { name: "Alice", age: 25, city: "NYC" };

// Basic destructuring
const { name, age } = user;
console.log(name, age); // "Alice" 25

// Renaming and default values
const { name: userName, role = "Viewer" } = user;
console.log(userName); // "Alice"
console.log(role);     // "Viewer"
```
