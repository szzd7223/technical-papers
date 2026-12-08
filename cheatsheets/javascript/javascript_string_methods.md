# String Utility Methods in Javascript

- Strings in JavaScript are **primitive** and **immutable**.
- **Important:** Because strings are immutable, **every string method is immutable** — none of them modify the original string; they always return a new string or value.

---

## 1. `String.length` (Property)
- Returns the number of characters in a string.
- **Immutable.**

```javascript
const text = "JavaScript";
console.log(text.length); // 10
```

## 2. `toUpperCase()` and `toLowerCase()`
- Converts a string to uppercase or lowercase letters.
- **Immutable:** Returns a new string.

```javascript
const greeting = "Hello World";

console.log(greeting.toUpperCase()); // "HELLO WORLD"
console.log(greeting.toLowerCase()); // "hello world"
console.log(greeting);               // "Hello World" (unchanged)
```

## 3. `trim()`, `trimStart()`, `trimEnd()`
- Removes whitespace from both ends (or start/end) of a string.
- **Immutable:** Returns a new string.

```javascript
const input = "   alice@example.com   ";

console.log(input.trim());      // "alice@example.com"
console.log(input.trimStart()); // "alice@example.com   "
console.log(input.trimEnd());   // "   alice@example.com"
```

## 4. `includes()`, `startsWith()`, `endsWith()`
- Checks if a string contains, starts with, or ends with a specified substring. Returns `true` or `false` (case-sensitive).
- **Immutable.**

```javascript
const filename = "report_2026.pdf";

console.log(filename.includes("2026"));     // true
console.log(filename.startsWith("report")); // true
console.log(filename.endsWith(".pdf"));     // true
```

## 5. `indexOf()`
- Returns the index of the first occurrence of a substring, or `-1` if not found.
- **Immutable.**

```javascript
const phrase = "Learn JavaScript today";

console.log(phrase.indexOf("JavaScript")); // 6
console.log(phrase.indexOf("Python"));     // -1
```

## 6. `slice()` and `substring()`
- Extracts a section of a string and returns it as a new string.
- `slice(start, end)` supports negative indices (counting from the end); `substring(start, end)` treats negative indices as `0`.
- **Immutable:** Returns a new string.

```javascript
const str = "JavaScript";

console.log(str.slice(0, 4));     // "Java"
console.log(str.slice(-6));       // "Script"
console.log(str.substring(4, 10)); // "Script"
```

## 7. `replace()` and `replaceAll()`
- `replace()` replaces the **first** match; `replaceAll()` replaces **all** matches.
- **Immutable:** Returns a new string.

```javascript
const text = "cats and cats";

console.log(text.replace("cats", "dogs"));    // "dogs and cats"
console.log(text.replaceAll("cats", "dogs")); // "dogs and dogs"
console.log(text);                            // "cats and cats"
```

## 8. `split()`
- Splits a string into an **array** of substrings using a specified separator.
- **Immutable:** Does not modify the original string.

```javascript
const csv = "apple,banana,cherry";
const items = csv.split(",");

console.log(items); // ["apple", "banana", "cherry"]
console.log("JS".split("")); // ["J", "S"]
```

## 9. `padStart()` and `padEnd()`
- Pads the current string with another string until it reaches the target length.
- **Immutable:** Returns a new string.

```javascript
const id = "42";

console.log(id.padStart(5, "0")); // "00042"
console.log(id.padEnd(5, "*"));   // "42***"
```

## 10. `repeat()`
- Returns a new string with a specified number of copies concatenated together.
- **Immutable:** Returns a new string.

```javascript
console.log("Ha".repeat(3)); // "HaHaHa"
```
