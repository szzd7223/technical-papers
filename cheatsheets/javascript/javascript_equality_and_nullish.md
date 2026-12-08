# Equality, `null`, and `undefined` in Javascript

## 1. `===` (Strict Equality) vs `==` (Loose Equality)

- **`===` (Strict Equality):** Compares both **value and data type** without type coercion.
- **`==` (Loose Equality):** Converts (coerces) operands to a common type before comparing, which can lead to surprising bugs.

```javascript
console.log(5 === "5");     // false (number !== string)
console.log(5 == "5");      // true  ("5" is coerced to 5)

console.log(0 == false);    // true
console.log(0 === false);   // false

console.log("" == false);   // true
console.log("" === false);  // false

console.log(null == undefined);  // true
console.log(null === undefined); // false
```

**Best Practice:** Always use `===` and `!==` to avoid unexpected type coercion bugs.

---

## 2. `null` vs `undefined`

| Feature | `undefined` | `null` |
| :--- | :--- | :--- |
| **Meaning** | A variable is declared, but **no value has been assigned** yet | **Intentional absence** of any object/value (explicitly set by the developer) |
| **Default?** | Yes (uninitialized variables, missing function arguments, functions with no `return`) | No (must be assigned explicitly) |
| **`typeof` result** | `"undefined"` | `"object"` (a famous historical JS quirk) |

```javascript
let a;
console.log(a);        // undefined
console.log(typeof a); // "undefined"

let b = null;
console.log(b);        // null
console.log(typeof b); // "object"
```

---

## 3. Why `value === undefined` is Better Than `!value`

- Using `!value` checks if `value` is **falsy** (`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`).
- This causes bugs when **`0`**, **`""` (empty string)**, or **`false`** are **valid values**!
- Using `value === undefined` checks **specifically** whether the value is missing/`undefined`.

```javascript
function setVolume(level) {
  // BAD: !level treats 0 as missing!
  if (!level) {
    console.log("BAD: Volume missing, using default 50");
  }

  // GOOD: Only triggers when level is actually undefined
  if (level === undefined) {
    console.log("GOOD: Volume missing, using default 50");
  } else {
    console.log("GOOD: Volume set to", level);
  }
}

setVolume(0);
// BAD: Volume missing, using default 50   <-- Bug! 0 is a valid volume!
// GOOD: Volume set to 0                   <-- Correct!
```

**Best Practice:** Use `value === undefined` (or `value === null || value === undefined` / `value == null` if checking for both) instead of `!value` when `0`, `""`, or `false` might be valid inputs.
