# Common Header Meta Tags – Session Notes

HTML `<meta>` tags live inside the `<head>` element and provide metadata about the web page. They are not visible on the page itself, but browsers, search engines, and social media platforms use them to render the page properly, index content, and generate link previews.

---

## 1. Essential Meta Tags

These should appear near the top of `<head>` in almost every HTML document.

### 1. Character Encoding (`charset`)
- Declares the character encoding for the document so text, symbols, and emojis render correctly.
- Should be the **first** element inside `<head>` (within the first 1024 bytes of the document).

```html
<meta charset="UTF-8">
```

### 2. Viewport (`viewport`)
- Controls how the page scales on mobile devices and different screen sizes.
- Essential for responsive web design.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `width=device-width`: Matches the layout width to the device's screen width.
- `initial-scale=1.0`: Sets the initial zoom level to 100%.
- **Avoid** `user-scalable=no` or `maximum-scale=1.0` unless strictly necessary, as they hurt accessibility for users who need to zoom.

---

## 2. SEO & Search Engine Meta Tags

Search engines read these tags to understand what the page is about and how to index it.

### 1. Description (`description`)
- Provides a short summary of the page's content.
- Often displayed as the snippet below the page title in search engine results.
- Recommended length: **150–160 characters**.

```html
<meta name="description" content="A practical guide to common HTML header meta tags for SEO, social sharing, and responsive design.">
```

### 2. Robots (`robots`)
- Tells search engine crawlers whether to index the page or follow links on it.

```html
<!-- Allow indexing and following links (default behavior) -->
<meta name="robots" content="index, follow">

<!-- Prevent indexing and following links (e.g., admin or staging pages) -->
<meta name="robots" content="noindex, nofollow">
```

Common directives:
- `index` / `noindex`: Whether the page should appear in search results.
- `follow` / `nofollow`: Whether crawlers should follow links on the page.
- `noarchive`: Prevents search engines from showing a cached copy.

### 3. Author (`author`)
- Specifies the name of the document's author.

```html
<meta name="author" content="Jane Doe">
```

### 4. Keywords (`keywords`) — *Legacy*
- Historically used to list comma-separated keywords for search engines.
- Modern search engines (like Google) ignore it due to keyword stuffing.

```html
<meta name="keywords" content="html, meta tags, seo">
```

> **Note:** While not a `<meta>` tag, `<link rel="canonical" href="https://example.com/page">` is commonly paired with SEO meta tags to prevent duplicate-content issues by specifying the preferred URL.

---

## 3. Social Media Meta Tags

When someone shares a URL on messaging apps or social platforms, those platforms scrape `<head>` for preview metadata.

### 1. Open Graph (`og:*`)
Originally created by Facebook, Open Graph tags are used by LinkedIn, Discord, Slack, WhatsApp, and many other platforms.

```html
<meta property="og:title" content="Common Header Meta Tags">
<meta property="og:description" content="A practical guide to common HTML header meta tags.">
<meta property="og:image" content="https://example.com/images/preview.png">
<meta property="og:url" content="https://example.com/common-meta-tags">
<meta property="og:type" content="article">
<meta property="og:site_name" content="Tech Notes">
```

- `og:title`: Title shown in the preview card.
- `og:description`: Short summary shown under the title.
- `og:image`: Absolute URL to the preview image (recommended size: `1200x630` px).
- `og:url`: Canonical URL of the page.
- `og:type`: Content type, such as `website` or `article`.

### 2. Twitter / X Cards (`twitter:*`)
Used by X (Twitter) to render rich link previews. Many fields fall back to `og:*` tags if omitted, though `twitter:card` is needed to specify the card layout.

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Common Header Meta Tags">
<meta name="twitter:description" content="A practical guide to common HTML header meta tags.">
<meta name="twitter:image" content="https://example.com/images/preview.png">
```

Common `twitter:card` values:
- `summary`: Small square thumbnail next to the title and description.
- `summary_large_image`: Large rectangular image above the title and description.

---

## 4. Browser & Mobile Appearance Tags

### 1. Theme Color (`theme-color`)
- Suggests a color for the browser's toolbar, address bar, or OS UI around the page (commonly used on mobile browsers).

```html
<meta name="theme-color" content="#1e293b">
```

You can also provide separate colors for light and dark mode:

```html
<meta name="theme-color" content="#ffffff" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0f172a" media="(prefers-color-scheme: dark)">
```

### 2. Color Scheme (`color-scheme`)
- Informs the browser which color modes the page supports so default UI elements (scrollbars, form controls, background before CSS loads) match the theme.

```html
<meta name="color-scheme" content="light dark">
```

### 3. Apple Mobile Web App Tags
- Used when a site is added to the iOS Home Screen.

```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="My App">
```

---

## 5. Security & Privacy Meta Tags

### 1. Referrer Policy (`referrer`)
- Controls how much referrer information (the originating URL) is sent when users click links or load external resources from the page.

```html
<meta name="referrer" content="strict-origin-when-cross-origin">
```

Common values:
- `no-referrer`: Never send the `Referer` header.
- `origin`: Send only the origin (e.g., `https://example.com`), not the full path.
- `strict-origin-when-cross-origin`: Send full URL for same-origin requests, only origin for cross-origin HTTPS requests, and nothing when downgrading to HTTP.

### 2. Content Security Policy (`Content-Security-Policy`)
- Restricts which scripts, styles, images, and connections the browser is allowed to load, helping mitigate XSS attacks.
- Usually set as an HTTP response header, but can be defined via `http-equiv` when server headers aren't configurable (note: `frame-ancestors` and `report-uri` do not work in `<meta>` tags).

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; img-src https://*;">
```

---

## 6. `http-equiv` Meta Tags

`http-equiv` attributes simulate HTTP response headers inside HTML.

### Redirect / Refresh (`refresh`)
- Reloads the page or redirects to another URL after a delay in seconds.
- **Note:** Server-side HTTP `301`/`302` redirects are preferred over meta refresh for SEO and user experience.

```html
<!-- Redirect to another URL after 5 seconds -->
<meta http-equiv="refresh" content="5; url=https://example.com/">
```

---

## 7. Complete `<head>` Boilerplate Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Page Title | Site Name</title>
  <meta name="description" content="Concise description of the page content (150-160 characters).">
  <meta name="robots" content="index, follow">
  <meta name="author" content="Your Name">

  <!-- Appearance -->
  <meta name="color-scheme" content="light dark">
  <meta name="theme-color" content="#0f172a">

  <!-- Security -->
  <meta name="referrer" content="strict-origin-when-cross-origin">

  <!-- Open Graph -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="Page Title">
  <meta property="og:description" content="Concise description for social link previews.">
  <meta property="og:image" content="https://example.com/preview.png">
  <meta property="og:url" content="https://example.com/page">

  <!-- Twitter / X -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Page Title">
  <meta name="twitter:description" content="Concise description for social link previews.">
  <meta name="twitter:image" content="https://example.com/preview.png">
</head>
<body>
  <!-- Page content -->
</body>
</html>
```

---

## 8. Quick Best Practices

- Place `<meta charset="UTF-8">` and `<meta name="viewport" ...>` at the very top of `<head>`.
- Always use **absolute URLs** (`https://...`) for `og:image` and `twitter:image` so social scrapers can fetch them.
- Keep `description` unique per page and concise.
- Prefer real HTTP headers over `http-equiv` meta tags for redirects and strict security policies (`CSP`) whenever you control the server.
