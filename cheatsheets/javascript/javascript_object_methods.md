# Object Utility Methods in Javascript

- Objects store key-value pairs and are **non-primitive (reference)** types.
- **Mutable** methods modify the original object in place.
- **Immutable** methods read from the object or return a new array/object without changing the original.

---

## 1. `Object.keys()`
- Returns an array of an object's own enumerable property **names (keys)**.
- **Immutable:** Does not modify the original object.

```javascript
const user = { name: "Alice", age: 25, role: "Admin" };
const keys = Object.keys(user);

console.log(keys); // ["name", "age", "role"]
```

## 2. `Object.values()`
- Returns an array of an object's own enumerable property **values**.
- **Immutable:** Does not modify the original object.

```javascript
const user = { name: "Alice", age: 25, role: "Admin" };
const values = Object.values(user);

console.log(values); // ["Alice", 25, "Admin"]
```

## 3. `Object.entries()`
- Returns an array of `[key, value]` pairs. Very useful for looping over objects with `for...of` or array methods.
- **Immutable:** Does not modify the original object.

```javascript
const scores = { math: 90, science: 85 };
const entries = Object.entries(scores);

console.log(entries); // [["math", 90], ["science", 85]]

for (const [subject, score] of entries) {
  console.log(`${subject}: ${score}`);
}
```

## 4. `Object.fromEntries()`
- Converts a list of `[key, value]` pairs (like from `Object.entries()` or a `Map`) back into an object.
- **Immutable:** Creates and returns a brand new object.

```javascript
const entries = [["name", "Bob"], ["age", 30]];
const obj = Object.fromEntries(entries);

console.log(obj); // { name: "Bob", age: 30 }
```

## 5. `Object.assign()`
- Copies all enumerable own properties from one or more source objects into a **target** object.
- **Mutable (on the target object):** Mutates the first argument (`target`). Pass `{}` as the first argument to avoid mutating existing objects.

```javascript
const target = { a: 1 };
const source = { b: 2 };

// Mutates target!
Object.assign(target, source);
console.log(target); // { a: 1, b: 2 }

// Immutable pattern (use empty object {} as target):
const merged = Object.assign({}, { a: 1 }, { b: 2 });
console.log(merged); // { a: 1, b: 2 }
```

## 6. Spread Syntax (`{ ...obj }`)
- Modern, cleaner way to shallow-copy or merge objects.
- **Immutable:** Creates a new object without modifying the originals.

```javascript
const defaults = { theme: "light", notifications: true };
const custom = { theme: "dark" };

const settings = { ...defaults, ...custom };
console.log(settings); // { theme: "dark", notifications: true }
console.log(defaults); // { theme: "light", notifications: true } (unchanged)
```

## 7. `Object.hasOwn()`
- Checks whether an object has the specified property as its **own** property (not inherited from prototype). Returns `true` or `false`.
- **Immutable:** Does not modify the object.

```javascript
const car = { brand: "Toyota" };

console.log(Object.hasOwn(car, "brand"));    // true
console.log(Object.hasOwn(car, "toString")); // false
```

## 8. `Object.freeze()`
- Freezes an object so properties **cannot be added, removed, or changed**.
- **Mutable (state change):** Permanently alters the object's writability in place (shallow freeze only).

```javascript
const config = { apiUrl: "https://api.example.com" };
Object.freeze(config);

config.apiUrl = "https://other.com"; // Ignored (or TypeError in strict mode)
console.log(config.apiUrl);          // "https://api.example.com"
```

## 9. `Object.seal()`
- Prevents adding or deleting properties, but **allows modifying values** of existing properties.
- **Mutable (state change):** Permanently seals the object in place.

```javascript
const profile = { name: "Alice" };
Object.seal(profile);

profile.name = "Alicia"; // Allowed
profile.age = 30;        // Ignored (cannot add new property)
console.log(profile);    // { name: "Alicia" }
```

## 10. `structuredClone()`
- Creates a **deep copy** of an object (including nested objects and arrays).
- **Immutable:** Original object and nested properties remain completely independent.

```javascript
const original = { user: { name: "Alice" }, tags: ["js"] };
const clone = structuredClone(original);

clone.user.name = "Bob";
clone.tags.push("web");

console.log(original.user.name); // "Alice"
console.log(original.tags);      // ["js"]
```
