
# HTML Cheat Sheet

## 1. Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
</head>
<body>

    <!-- Content goes here -->

</body>
</html>
```

## 2. Text Elements

| Tag | Purpose |
|---|---|
| `<h1>` to `<h6>` | Headings |
| `<p>` | Paragraph |
| `<br>` | Line break |
| `<hr>` | Horizontal line |
| `<strong>` | Important / bold text |
| `<em>` | Emphasized / italic text |
| `<span>` | Inline container |

## 3. Links and Images

```html
<!-- Link -->
<a href="https://google.com">Google</a>

<!-- Open link in new tab -->
<a href="https://google.com" target="_blank">Google</a>

<!-- Image -->
<img src="image.jpg" alt="Description">

<!-- Image with dimensions -->
<img src="image.jpg" alt="Description" width="300">
```

## 4. Lists

```html
<!-- Unordered list (bullets) -->
<ul>
    <li>Apple</li>
    <li>Banana</li>
</ul>

<!-- Ordered list (numbers) -->
<ol>
    <li>First</li>
    <li>Second</li>
</ol>
```

## 5. Semantic HTML Elements

| Tag | Purpose |
|---|---|
| `<header>` | Header of a page or section |
| `<nav>` | Navigation links |
| `<main>` | Main page content |
| `<section>` | Related group of content |
| `<article>` | Independent content |
| `<aside>` | Side content |
| `<footer>` | Footer of a page or section |

## 6. Containers

```html
<!-- Block-level container -->
<div>
    Content
</div>

<!-- Inline container -->
<span>Content</span>
```

## 7. Forms

```html
<form action="/submit" method="POST">

    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <input type="password" placeholder="Password">

    <input type="number">
    <input type="date">
    <input type="checkbox">
    <input type="radio">

    <textarea placeholder="Message"></textarea>

    <select>
        <option>India</option>
        <option>USA</option>
    </select>

    <button type="submit">Submit</button>

</form>
```

## 8. Buttons

```html
<button type="button">Click Me</button>
<button type="submit">Submit</button>
<button type="reset">Reset</button>
```

## 9. Tables

```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>John</td>
            <td>25</td>
        </tr>
    </tbody>
</table>
```

| Tag | Purpose |
|---|---|
| `<table>` | Creates a table |
| `<thead>` | Header section |
| `<tbody>` | Body section |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |

## 10. Audio and Video

```html
<audio controls src="audio.mp3"></audio>

<video controls width="400">
    <source src="video.mp4" type="video/mp4">
</video>
```

## 11. Useful HTML Attributes

| Attribute | Purpose |
|---|---|
| `id` | Unique identifier |
| `class` | Groups elements for styling |
| `style` | Inline CSS |
| `href` | Link destination |
| `src` | Resource location |
| `alt` | Alternative image text |
| `title` | Extra information |
| `target` | Where to open a link |
| `width` | Width |
| `height` | Height |
| `placeholder` | Input hint |
| `required` | Makes input mandatory |
| `disabled` | Disables an element |
| `value` | Element's value |

## 12. HTML Comments

```html
<!-- This is a comment -->
```

## 13. Important Concepts

- HTML stands for HyperText Markup Language.
- HTML defines the structure of a webpage.
- HTML elements usually have opening and closing tags.
- Some elements are self-closing/void elements, such as `<img>`, `<br>`, `<hr>` and `<input>`.
- Attributes provide additional information about elements.
- Semantic HTML gives meaning to page structure.
- HTML is NOT a programming language.

## References
1. [htmlcheatsheet.com](https://htmlcheatsheet.com/)
2. [HTML and CSS Shay Howe](https://learn.shayhowe.com/)
