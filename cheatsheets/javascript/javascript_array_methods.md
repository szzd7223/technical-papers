# Array Utility Methods in Javascript

- Array methods are built-in functions that make working with arrays cleaner and more expressive.
- **Mutable** methods modify the original array in place.
- **Immutable** methods do not change the original array; they return a new array or value.

---

## Basics

### 1. `Array.prototype.pop()`
- Removes the **last** element from an array and returns that element.
- **Mutable:** Modifies the original array.

```javascript
const fruits = ["apple", "banana", "cherry"];
const last = fruits.pop();

console.log(last);   // "cherry"
console.log(fruits); // ["apple", "banana"]
```

### 2. `Array.prototype.push()`
- Adds one or more elements to the **end** of an array and returns the new length.
- **Mutable:** Modifies the original array.

```javascript
const fruits = ["apple", "banana"];
const newLength = fruits.push("cherry", "date");

console.log(newLength); // 4
console.log(fruits);    // ["apple", "banana", "cherry", "date"]
```

### 3. `Array.prototype.concat()`
- Merges two or more arrays (or values) into a new array.
- **Immutable:** Returns a new array; original arrays remain unchanged.

```javascript
const a = [1, 2];
const b = [3, 4];
const combined = a.concat(b, 5);

console.log(combined); // [1, 2, 3, 4, 5]
console.log(a);        // [1, 2]
```

### 4. `Array.prototype.slice()`
- Returns a shallow copy of a portion of an array from `start` up to (but not including) `end`.
- **Immutable:** Does not modify the original array.

```javascript
const nums = [10, 20, 30, 40, 50];
const part = nums.slice(1, 4);

console.log(part); // [20, 30, 40]
console.log(nums); // [10, 20, 30, 40, 50]
```

### 5. `Array.prototype.splice()`
- Adds, removes, or replaces elements at a specific index: `splice(start, deleteCount, ...itemsToAdd)`.
- Returns an array of the removed elements.
- **Mutable:** Modifies the original array.

```javascript
const colors = ["red", "green", "blue", "yellow"];
const removed = colors.splice(1, 2, "purple", "orange");

console.log(removed); // ["green", "blue"]
console.log(colors);  // ["red", "purple", "orange", "yellow"]
```

### 6. `Array.prototype.join()`
- Joins all elements of an array into a string, separated by a specified separator (default is `,`).
- **Immutable:** Returns a string; original array is unchanged.

```javascript
const words = ["Hello", "world", "JS"];
const sentence = words.join(" ");

console.log(sentence); // "Hello world JS"
console.log(words);    // ["Hello", "world", "JS"]
```

### 7. `Array.prototype.flat()`
- Creates a new array with all sub-array elements concatenated into it up to the specified depth (default depth is `1`).
- **Immutable:** Returns a new flattened array.

```javascript
const nested = [1, [2, 3], [4, [5, 6]]];

console.log(nested.flat());    // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2));   // [1, 2, 3, 4, 5, 6]
console.log(nested);           // [1, [2, 3], [4, [5, 6]]]
```

---

## Finding

### 1. `Array.prototype.find()`
- Returns the **first element** that satisfies the provided testing function, or `undefined` if none match.
- **Immutable:** Does not modify the original array.

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 3, name: "Charlie" }
];

const user = users.find((u) => u.id === 2);
console.log(user); // { id: 2, name: "Bob" }
```

### 2. `Array.prototype.indexOf()`
- Returns the **first index** at which a given element can be found, or `-1` if not present. Uses strict equality (`===`).
- **Immutable:** Does not modify the original array.

```javascript
const letters = ["a", "b", "c", "b"];

console.log(letters.indexOf("b")); // 1
console.log(letters.indexOf("z")); // -1
```

### 3. `Array.prototype.includes()`
- Determines whether an array includes a certain value, returning `true` or `false`.
- **Immutable:** Does not modify the original array.

```javascript
const roles = ["admin", "editor", "viewer"];

console.log(roles.includes("editor")); // true
console.log(roles.includes("guest"));  // false
```

### 4. `Array.prototype.findIndex()`
- Returns the **index of the first element** that satisfies the testing function, or `-1` if none match.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [5, 12, 8, 130, 44];
const index = numbers.findIndex((num) => num > 10);

console.log(index); // 1 (index of 12)
```

---

## Higher Order Functions

### 1. `Array.prototype.forEach()`
- Executes a provided function once for each array element.
- Always returns `undefined`.
- **Immutable by default** (unless your callback manually mutates elements or external state).

```javascript
const nums = [1, 2, 3];

nums.forEach((num, index) => {
  console.log(`Index ${index}: ${num * 2}`);
});
// Index 0: 2
// Index 1: 4
// Index 2: 6
```

### 2. `Array.prototype.filter()`
- Creates a new array with all elements that pass the test implemented by the callback.
- **Immutable:** Returns a new array; original array is unchanged.

```javascript
const scores = [45, 82, 91, 60, 33];
const passing = scores.filter((score) => score >= 60);

console.log(passing); // [82, 91, 60]
console.log(scores);  // [45, 82, 91, 60, 33]
```

### 3. `Array.prototype.map()`
- Creates a new array populated with the results of calling a function on every element.
- **Immutable:** Returns a new array of the same length; original array is unchanged.

```javascript
const prices = [10, 20, 30];
const withTax = prices.map((price) => price * 1.1);

console.log(withTax); // [11, 22, 33]
console.log(prices);  // [10, 20, 30]
```

### 4. `Array.prototype.reduce()`
- Executes a reducer function on each element, resulting in a **single output value** (number, object, array, etc.).
- **Immutable:** Does not modify the original array.

```javascript
const cart = [10, 25, 15];
const total = cart.reduce((acc, curr) => acc + curr, 0);

console.log(total); // 50
console.log(cart);  // [10, 25, 15]
```

### 5. `Array.prototype.sort()`
- Sorts the elements of an array **in place** and returns the reference to the same array.
- **Warning:** By default, converts elements to strings and sorts alphabetically. For numbers, always pass a compare function `(a, b) => a - b`.
- **Mutable:** Modifies the original array. (Use `toSorted()` for an immutable copy in modern JS.)

```javascript
const numbers = [40, 100, 1, 5, 25];

// Incorrect for numbers without compare function:
// [1, 100, 25, 40, 5]

// Correct numeric sort:
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 5, 25, 40, 100] (original array mutated)

// Immutable alternative (ES2023):
const original = [40, 10, 5];
const sortedCopy = original.toSorted((a, b) => a - b);
console.log(original);   // [40, 10, 5]
console.log(sortedCopy); // [5, 10, 40]
```

---

## Advanced: Array Methods Chaining

- Because immutable methods like `filter()`, `map()`, and `slice()` return a new array, you can **chain** them together in a readable pipeline.
- Avoid chaining after `forEach()` (returns `undefined`) or `reduce()` (usually returns a single non-array value).

```javascript
const products = [
  { name: "Laptop", price: 1000, inStock: true },
  { name: "Phone", price: 500, inStock: false },
  { name: "Tablet", price: 300, inStock: true },
  { name: "Monitor", price: 200, inStock: true }
];

// Get total price of in-stock items after a 10% discount
const discountedTotal = products
  .filter((item) => item.inStock)          // Keep only in-stock items
  .map((item) => item.price * 0.9)         // Apply 10% discount
  .reduce((sum, price) => sum + price, 0); // Sum them up

console.log(discountedTotal); // 1350
```

---

## When to Use `forEach` vs `map`, `filter`, `reduce`

- **`forEach()`**
  - Use when you want to perform **side effects** (e.g., logging, saving to a database, updating the DOM) and **do not need a return value**.
  - Avoid using `forEach` to build a new array by pushing into an empty array — use `map` or `filter` instead.

- **`map()`**
  - Use when you want to **transform every element** in an array into a new array of the **same length**.

- **`filter()`**
  - Use when you want to **select a subset** of elements based on a condition (result has same or fewer elements).

- **`reduce()`**
  - Use when you want to **combine all elements into a single value** (a sum, an object/grouped map, a flattened result, etc.).

```javascript
const nums = [1, 2, 3, 4];

// forEach -> Side effect only (returns undefined)
nums.forEach((n) => console.log(n));

// map -> Transform each item -> [2, 4, 6, 8]
const doubled = nums.map((n) => n * 2);

// filter -> Keep matching items -> [2, 4]
const evens = nums.filter((n) => n % 2 === 0);

// reduce -> Combine into one value -> 10
const sum = nums.reduce((acc, n) => acc + n, 0);
```

**Best Practice:** Prefer `map`, `filter`, and `reduce` for data transformations because they are **immutable**, declarative, and chainable. Reserve `forEach` for side effects.
