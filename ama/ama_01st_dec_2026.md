
# AMAS – Questions and Answers

## 1. What is the CSS property used to control transparency of content?
The CSS `opacity` property controls the transparency of an element.

Example:
```css
div {
    opacity: 0.5;
}
```
Value ranges from `0` (fully transparent) to `1` (fully visible).

## 2. What is Exception Handling?
Exception handling is a way to handle runtime errors without stopping the entire program unexpectedly.

In Python, we use `try`, `except`, `else`, and `finally`.

Example:
```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

## 3. How many data types are there in Python and what are they?
Python has several built-in data types, commonly grouped into the following categories:

- **Numeric:** int, float, complex
- **Text:** str
- **Sequence:** list, tuple, range
- **Mapping:** dict
- **Set:** set, frozenset
- **Boolean:** bool
- **Binary:** bytes, bytearray, memoryview
- **None:** NoneType

## 4. What is the full form of JSON?
JSON stands for **JavaScript Object Notation**.

It is a lightweight data format used to store and exchange data between applications.

Example:
```json
{
    "name": "Saad",
    "age": 25
}
```

## 5. How can we concatenate a string in JavaScript?
String concatenation means joining two or more strings.

We can use the `+` operator or template literals.

Example:
```javascript
let firstName = "Hello";
let lastName = "World";

console.log(firstName + " " + lastName);

// Using template literals
console.log(`${firstName} ${lastName}`);
```

## 6. What is the difference between div and span?
- **div:** A block-level element that starts on a new line and takes the available width by default.
- **span:** An inline element that takes only the space required by its content.

Both are commonly used as containers for styling and grouping HTML content.

## 7. What is the difference between let and const?
Both are used to declare variables in JavaScript.

- **let:** Allows reassignment of the variable.
- **const:** Does not allow reassignment after initialization.

Example:
```javascript
let age = 25;
age = 26; // Allowed

const name = "Saad";
name = "John"; // Error
```

Note: Objects and arrays declared with `const` can still have their contents modified.

## 8. What is a subquery in SQL?
A subquery is a query written inside another SQL query.

It is used to retrieve data that will be used by the outer query.

Example:
```sql
SELECT name
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```
This query finds employees whose salary is greater than the average salary.

## 9. Why do we need JavaScript in web design?
JavaScript makes web pages interactive and dynamic.

It is used for:
- Handling button clicks.
- Form validation.
- Updating webpage content dynamically.
- Creating animations.
- Communicating with servers without reloading the page.

## 10. What is inline-block?
`inline-block` is a CSS display property that allows an element to behave like an inline element while supporting width, height, margin, and padding.

Example:
```css
div {
    display: inline-block;
    width: 100px;
    height: 100px;
}
```

## 11. What are string literals?
String literals are fixed sequences of characters written directly in the source code and enclosed in quotation marks.

Example:
```python
name = "Saad"
message = 'Hello World'
```

In JavaScript, strings can also use backticks:
```javascript
let message = `Hello World`;
```

## 12. What is the difference between colspan and rowspan?
Both are HTML table attributes.

- **colspan:** Makes a table cell span across multiple columns.
- **rowspan:** Makes a table cell span across multiple rows.

Example:
```html
<td colspan="2">Two Columns</td>
<td rowspan="2">Two Rows</td>
```

## 13. Name some types of exceptions.
Some common Python exceptions are:

- `ZeroDivisionError` – Occurs when dividing by zero.
- `TypeError` – Occurs when an operation is performed on an inappropriate data type.
- `ValueError` – Occurs when a function receives an invalid value.
- `IndexError` – Occurs when accessing an invalid sequence index.
- `KeyError` – Occurs when a dictionary key is not found.
- `NameError` – Occurs when an undefined variable is used.
- `FileNotFoundError` – Occurs when a requested file does not exist.

## 14. What is the difference between a framework and a package?
- **Package:** A collection of reusable code that provides specific functionality.
- **Framework:** A structured platform that provides a foundation for building applications and defines how the application is organized.

Examples:
- Packages: NumPy, Requests.
- Frameworks: Django, Flask, React.

## 15. What is the difference between inline and block elements?
**Block elements:**
- Start on a new line.
- Usually take the full available width.
- Support width and height properties.

Examples: `div`, `p`, `h1`.

**Inline elements:**
- Do not start on a new line.
- Take only the width required by their content.
- Width and height generally do not apply in the normal inline layout.

Examples: `span`, `a`, `strong`.
