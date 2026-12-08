# JavaScript Best Practices

## 1. Indentation and Formatting
- Use **consistent indentation** (2 or 4 spaces per level — never mix tabs and spaces).
- Keep line lengths reasonable and use blank lines to separate logical blocks.
- Use consistent semicolons and curly braces `{}` (even for single-line `if` statements) to prevent subtle bugs.

```javascript
// Good
if (isLoggedIn) {
  console.log("Welcome back!");
}
```

---

## 2. Variable Naming
- Use **`camelCase`** for variables and functions (e.g., `userName`, `calculateTotal`).
- Use **descriptive, meaningful names** — avoid single letters like `x`, `d`, or `temp` (except loop counters).
- Prefix **booleans** with `is`, `has`, `can`, or `should` (e.g., `isActive`, `hasPermission`).
- Use **`UPPER_SNAKE_CASE`** for true configuration constants (e.g., `MAX_RETRIES = 3`).

```javascript
// Bad
const d = 30;
const x = true;

// Good
const daysInMonth = 30;
const isAvailable = true;
```

---

## 3. Loop Variable Naming
- For **numeric index loops**, `i`, `j`, `k` are standard.
- For **`for...of`**, **`forEach`**, **`map`**, **`filter`**, use a **singular noun** matching the plural array name (e.g., `user` for `users`, `item` for `items`).

```javascript
const users = ["Alice", "Bob", "Charlie"];

// Standard numeric loop
for (let i = 0; i < users.length; i++) {
  console.log(users[i]);
}

// Descriptive singular variable in for...of / forEach
for (const user of users) {
  console.log(user);
}
```

---

## 4. Declarations & Scope
- Use **`const` by default**, **`let`** only when reassignment is needed, and **avoid `var`**.
- **Avoid global variables:** Keep variables inside the smallest possible scope and pass data through function parameters and return values.

---

## 5. Comparisons & Checks
- Always use **strict equality (`===` / `!==`)** instead of loose equality (`==` / `!=`).
- Use **`value === undefined`** instead of `!value` when `0`, `""`, or `false` are valid values.

---

## 6. Functions & Data
- Keep functions **small and single-purpose**; use **early returns** to avoid deep nesting.
- Prefer **immutable methods** (`map`, `filter`, `slice`, spread `...`) over mutating shared arrays/objects.
- Always **throw `new Error("...")`** instead of plain strings, and **never leave `catch` blocks silently empty**.
