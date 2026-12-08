# Loops in Javascript

- Loops allow you to execute a block of code repeatedly based on a condition or over a collection of items.

## 1. `for` Loop (with Numbers)
- Best when you know how many times you want to loop or need index-based control.
- Consists of three parts: initialization, condition, and increment/decrement.

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}
```

- Can also loop backwards or step by a custom amount:

```javascript
for (let i = 10; i > 0; i -= 2) {
  console.log(i); // 10, 8, 6, 4, 2
}
```

## 2. `for...in` Loop
- Iterates over the **enumerable property names (keys)** of an object.
- Best used for **objects**, not arrays (since it loops over keys/indices as strings and can include inherited properties).

```javascript
const user = {
  name: "Alice",
  age: 25,
  role: "Developer"
};

for (let key in user) {
  console.log(`${key}: ${user[key]}`);
}
// Output:
// name: Alice
// age: 25
// role: Developer
```

## 3. `for...of` Loop
- Iterates over the **values** of iterable objects (such as `Array`, `String`, `Map`, `Set`).
- Cleaner than a standard `for` loop when you don't need the index.
- Supports `break` and `continue`.

```javascript
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
  console.log(fruit);
}
// Output:
// apple
// banana
// cherry
```

```javascript
// Works on strings too
for (const char of "JS") {
  console.log(char); // "J", "S"
}
```

## 4. `forEach()` Method
- An **Array method** that executes a callback function once for each array element.
- Gives easy access to `(element, index, array)`.
- **Limitation:** You **cannot** use `break`, `continue`, or `return` to stop or exit the loop early.

```javascript
const colors = ["red", "green", "blue"];

colors.forEach((color, index) => {
  console.log(`${index}: ${color}`);
});
// Output:
// 0: red
// 1: green
// 2: blue
```

## 5. `while` Loop
- Repeats a block of code **as long as** a condition evaluates to `true`.
- Best when you don't know ahead of time how many iterations will be needed.
- **Warning:** Always update the condition inside the loop to avoid an infinite loop.

```javascript
let count = 0;

while (count < 3) {
  console.log("Count is:", count);
  count++;
}
// Output:
// Count is: 0
// Count is: 1
// Count is: 2
```

- **`do...while` variant:** Runs the block at least once before checking the condition.

```javascript
let num = 5;

do {
  console.log("Runs once even though condition is false:", num);
  num++;
} while (num < 5);
```

## Quick Comparison
- **`for`**: Best when you need a counter, custom step, or index control.
- **`for...in`**: Best for looping over **object keys**.
- **`for...of`**: Best for looping over **values** of arrays, strings, or other iterables (supports `break`/`continue`).
- **`forEach`**: Best for simple array iteration with a callback when you don't need to break early.
- **`while`**: Best when the number of iterations depends on a dynamic condition.
