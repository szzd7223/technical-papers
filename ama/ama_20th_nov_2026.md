
## 1. What is the difference between `href` and `src`?
- `href` specifies the URL of another page or resource (e.g., links).
- `src` specifies the location of an external resource that should be embedded (e.g., images, scripts).
- Example: `<a href="page.html">Click</a>` and `<img src="photo.jpg">`.

## 2. What does `EXISTS` check in SQL?
- `EXISTS` checks whether a subquery returns at least one row.
- It returns `TRUE` if rows exist and `FALSE` if no rows exist.
- Example:
  ```sql
  SELECT * FROM employees
  WHERE EXISTS (
      SELECT 1 FROM departments
      WHERE departments.id = employees.department_id
  );
  ```

## 3. What do HTML and CSS stand for?
- HTML: HyperText Markup Language.
- CSS: Cascading Style Sheets.

## 4. How do you create a text box in HTML?
- Use the `<input>` element with `type="text"`.
- Example: `<input type="text" placeholder="Enter your name">`.

## 5. Why do companies use HTML on a large scale?
- HTML provides the structure of web pages.
- It works across different browsers and devices.
- It integrates with CSS and JavaScript.
- It is used to build websites, web applications, and online services.

## 6. What are the two queries called inside a recursive query?
A recursive CTE contains two parts:
- **Anchor Member:** The initial query that provides the starting result.
- **Recursive Member:** The query that refers to the CTE itself and generates subsequent results.

## 7. What is a raw string in Python?
- A raw string treats backslashes (`\`) as literal characters instead of escape sequences.
- It is created by adding `r` before a string.
- Example: `path = r"C:\Users\Saad\Documents"`.

## 8. What is the difference between `LIKE` and `ILIKE` in PostgreSQL?
- `LIKE` performs case-sensitive pattern matching.
- `ILIKE` performs case-insensitive pattern matching.
- Example: `'John' LIKE 'john'` returns `FALSE`, while `'John' ILIKE 'john'` returns `TRUE`.

## 9. List some string methods in Python.
- `upper()` – Converts a string to uppercase.
- `lower()` – Converts a string to lowercase.
- `strip()` – Removes leading and trailing whitespace.
- `replace()` – Replaces part of a string.
- `split()` – Splits a string into a list.
- `find()` – Finds the position of a substring.
- `capitalize()` – Capitalizes the first character.
- `startswith()` – Checks whether a string starts with a given value.

## 10. What is responsive web design?
- Responsive web design is an approach to designing websites that automatically adjust their layout and appearance to different screen sizes and devices.
- It uses CSS media queries, flexible layouts, and responsive images.

## 11. What is the difference between `WHERE` and `HAVING` in SQL?
- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after `GROUP BY`.
- Example:
  ```sql
  SELECT department, COUNT(*)
  FROM employees
  WHERE salary > 20000
  GROUP BY department
  HAVING COUNT(*) > 5;
  ```

## 12. What is the `flex-flow` property in CSS?
- `flex-flow` is a shorthand property that combines `flex-direction` and `flex-wrap`.
- Example:
  ```css
  .container {
      display: flex;
      flex-flow: row wrap;
  }
  ```
- Here, items are arranged in a row and can wrap onto multiple lines.

## 13. What is exception handling in Python?
- Exception handling is a way to handle runtime errors without abruptly stopping the program.
- Python uses `try`, `except`, `else`, and `finally`.
- Example:
  ```python
  try:
      result = 10 / 0
  except ZeroDivisionError:
      print("Cannot divide by zero")
  ```

## 14. What is `\copy` in PostgreSQL?
- `\copy` is a PostgreSQL `psql` command used to import or export data between a table and a local file.
- It runs using the permissions of the current user.

Example (import CSV):
```sql
\copy employees FROM 'employees.csv' WITH (FORMAT csv, HEADER true);
```

Example (export CSV):
```sql
\copy employees TO 'employees.csv' WITH (FORMAT csv, HEADER true);
```

## 15. What is the difference between `RANK()` and `DENSE_RANK()` in SQL?
- Both are window functions used to rank rows.
- `RANK()` skips ranking numbers after ties.
- `DENSE_RANK()` does not skip ranking numbers after ties.

Example:

| Name | Marks | RANK | DENSE_RANK |
|---|---:|---:|---:|
| A | 95 | 1 | 1 |
| B | 90 | 2 | 2 |
| C | 90 | 2 | 2 |
| D | 85 | 4 | 3 |

## 16. What is a domain?
- A domain is the human-readable address of a website that users enter into a browser.
- Example: `google.com`.
- It is connected to an IP address through the Domain Name System (DNS).
