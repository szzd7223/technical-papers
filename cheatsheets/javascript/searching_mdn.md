# Searching MDN (Mozilla Developer Network)

- **MDN Web Docs** ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript)) is the most reliable, up-to-date reference for JavaScript, HTML, CSS, and Web APIs.

## How to Search Effectively

### 1. Google / Search Engine Shortcut
- Prefix your query with `mdn` or `site:developer.mozilla.org` to get straight to the official documentation.

```text
mdn array map
mdn for of
site:developer.mozilla.org/en-US/docs/Web/JavaScript promise
```

### 2. Using MDN's Built-in Search
- Press `/` on any MDN page to jump directly to the search bar.
- Type the exact method, keyword, or global object name (e.g., `Array.prototype.filter`, `String.prototype.slice`, `Object.keys`).

## How to Read an MDN Page

When you open an MDN JavaScript page, focus on these sections:

1. **Try it (Interactive Editor)**
   - At the top of most pages, you can edit and run the example right in the browser.
2. **Syntax**
   - Shows the exact signature, required parameters, and optional parameters (shown in `[square brackets]`).
   - Example: `arr.slice([start[, end]])`
3. **Parameters & Return Value**
   - Explains what inputs are expected and **what the method returns** (e.g., whether it returns a new array or mutates the original, or returns `undefined`).
4. **Description**
   - Covers edge cases, exceptions, and important behaviors (e.g., how `forEach` handles `break` or sparse arrays).
5. **Examples**
   - Practical code snippets showing common use cases.
6. **Specifications & Browser Compatibility**
   - At the bottom of the page; tells you if a feature is modern ES6+ or supported across all browsers/Node.js.

## Tips for Beginners
- **Check if a method mutates or not:** MDN explicitly states whether an array method changes the original array (like `.push()`, `.sort()`) or returns a new one (like `.map()`, `.filter()`, `.slice()`).
- **Use the "See also" section:** Great for discovering related or modern alternatives (e.g., `toSorted()` instead of `sort()`).
- **Switch language/URL quickly:** Direct URLs follow a predictable pattern:
  - `https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array`
  - `https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of`
