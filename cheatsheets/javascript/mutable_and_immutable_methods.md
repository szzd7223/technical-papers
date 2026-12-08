# Mutable and Immutable Methods in Javascript

- **Mutable** means the original value (array or object) is **modified in place**.
- **Immutable** means the original value is **never changed**; instead, a new array, object, or value is returned.

---

## Mutable vs Immutable at a Glance

### Arrays
- **Mutable (modify original array):**
  - `push()`, `pop()`, `shift()`, `unshift()`
  - `splice()`
  - `sort()`, `reverse()`
  - `fill()`
- **Immutable (return a new array/value):**
  - `map()`, `filter()`, `reduce()`
  - `slice()`, `concat()`, `flat()`, `join()`
  - `find()`, `findIndex()`, `includes()`, `indexOf()`
  - Modern ES2023 alternatives: `toSorted()`, `toReversed()`, `toSpliced()`, `with()`

### Strings
- **All string methods are immutable** because strings are primitive values in JavaScript.
- Methods like `toUpperCase()`, `trim()`, `slice()`, `replace()`, and `split()` always return a new string or array.

### Objects
- **Mutable:** Direct property assignment (`obj.a = 1`), `delete obj.a`, `Object.assign(target, source)`.
- **Immutable patterns:** Spread syntax (`{ ...obj }`), `Object.assign({}, obj, updates)`, `structuredClone(obj)`, `Object.keys()`, `Object.values()`, `Object.entries()`.

---

## Code Examples

### Mutable vs Immutable Array Sorting
```javascript
// Mutable: sort() changes the original array
const nums1 = [3, 1, 2];
nums1.sort((a, b) => a - b);
console.log(nums1); // [1, 2, 3] (original changed!)

// Immutable: toSorted() or [...arr].sort() keeps the original intact
const nums2 = [3, 1, 2];
const sorted = nums2.toSorted((a, b) => a - b);
console.log(nums2);  // [3, 1, 2] (original unchanged)
console.log(sorted); // [1, 2, 3]
```

### Mutable vs Immutable Array Additions
```javascript
// Mutable: push() modifies the original
const list1 = ["a", "b"];
list1.push("c");
console.log(list1); // ["a", "b", "c"]

// Immutable: spread or concat() creates a new array
const list2 = ["a", "b"];
const updatedList = [...list2, "c"];
console.log(list2);       // ["a", "b"] (unchanged)
console.log(updatedList); // ["a", "b", "c"]
```

### Mutable vs Immutable Object Updates
```javascript
// Mutable: direct modification
const user1 = { name: "Alice", age: 25 };
user1.age = 26;
console.log(user1); // { name: "Alice", age: 26 }

// Immutable: create a new object with spread
const user2 = { name: "Alice", age: 25 };
const updatedUser = { ...user2, age: 26 };
console.log(user2);       // { name: "Alice", age: 25 } (unchanged)
console.log(updatedUser); // { name: "Alice", age: 26 }
```

---

## Why Immutability Matters
- **Prevents accidental bugs:** Other parts of your code holding a reference to the same array/object won't unexpectedly break.
- **Predictable state:** Makes it clear where and when data changes (essential in frameworks like React).
- **Easier debugging:** Original data stays intact for comparison and testing.

**Best Practice:** Prefer immutable methods (`map`, `filter`, `slice`, spread `...`) by default, especially when working with shared data or function parameters.
