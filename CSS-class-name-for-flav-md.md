# flav-md CSS Class Reference

flav-md automatically adds specific CSS classes to HTML elements when converting Markdown to HTML. This allows for easy styling of the generated HTML.

## Base Classes

### `flav-md-text`
A base class applied to all text elements (headings, paragraphs, list items, blockquotes, etc.).

### `flav-md-h`
A common class applied to all heading elements (h1-h6).

## Element-Specific Classes

### Headings
- `flav-md-h1` - `# Heading 1` → `<h1>`
- `flav-md-h2` - `## Heading 2` → `<h2>`
- `flav-md-h3` - `### Heading 3` → `<h3>`
- `flav-md-h4` - `#### Heading 4` → `<h4>`
- `flav-md-h5` - `##### Heading 5` → `<h5>`
- `flav-md-h6` - `###### Heading 6` → `<h6>`

**Generated HTML:**
```html
<h1 class="flav-md-text flav-md-h1 flav-md-h">Heading</h1>
```

### Paragraph
- `flav-md-p` - Regular paragraph text

**Generated HTML:**
```html
<p class="flav-md-text flav-md-p">Paragraph text</p>
```

### Lists
- `flav-md-ul` - Unordered list (`<ul>`)
- `flav-md-ol` - Ordered list (`<ol>`)
- `flav-md-li` - List item (`<li>`)

**Generated HTML:**
```html
<ul class="flav-md-ul">
  <li class="flav-md-text flav-md-li">List item</li>
</ul>
```

### Blockquote
- `flav-md-blockquote` - Quote block

**Generated HTML:**
```html
<blockquote class="flav-md-text flav-md-blockquote">
  <p class="flav-md-text flav-md-p">Quote text</p>
</blockquote>
```

### Code
- `flav-md-code` - Code block (enclosed with ```)
- `flav-md-code-inline` - Inline code (enclosed with `)

**Generated HTML:**
```html
<!-- Code block -->
<code class="flav-md-code">
  console.log("Hello, World!");
</code>

<!-- Inline code -->
<code class="flav-md-code-inline">console.log</code>
```

### Inline Elements

#### Links
- `flav-md-a` - Link element

**Generated HTML:**
```html
<a class="flav-md-a" href="https://example.com" alt="Link text">Link text</a>
```

#### Images
- `flav-md-img` - Image element

**Generated HTML:**
```html
<img class="flav-md-img" src="image.png" alt="Image description">
```

#### Emphasis
- `flav-md-strong` - Bold text (`**text**`)
- `flav-md-em` - Italic text (`*text*`)

**Generated HTML:**
```html
<strong class="flav-md-strong">Bold text</strong>
<em class="flav-md-em">Italic text</em>
```

## Styling Examples

### Basic Styling
```css
/* Base text styles */
.flav-md-text {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  line-height: 1.6;
}

/* Common heading styles */
.flav-md-h {
  margin-top: 2em;
  margin-bottom: 0.5em;
  font-weight: bold;
}

/* Individual heading styles */
.flav-md-h1 {
  font-size: 2.5em;
  color: #2c3e50;
  border-bottom: 3px solid #3498db;
  padding-bottom: 0.3em;
}

.flav-md-h2 {
  font-size: 2em;
  color: #34495e;
}

/* Paragraph */
.flav-md-p {
  margin-bottom: 1em;
  color: #555;
}

/* Lists */
.flav-md-ul {
  margin-left: 1.5em;
  margin-bottom: 1em;
}

.flav-md-li {
  margin-bottom: 0.3em;
}

/* Blockquote */
.flav-md-blockquote {
  border-left: 4px solid #ddd;
  margin: 1em 0;
  padding-left: 1em;
  color: #666;
  font-style: italic;
}

/* Code */
.flav-md-code {
  background-color: #f8f8f8;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 1em;
  font-family: 'Courier New', monospace;
  white-space: pre-wrap;
}

.flav-md-code-inline {
  background-color: #f0f0f0;
  padding: 0.2em 0.4em;
  border-radius: 3px;
  font-family: 'Courier New', monospace;
  font-size: 0.9em;
}

/* Links */
.flav-md-a {
  color: #3498db;
  text-decoration: none;
}

.flav-md-a:hover {
  text-decoration: underline;
}

/* Emphasis */
.flav-md-strong {
  font-weight: bold;
  color: #2c3e50;
}

.flav-md-em {
  font-style: italic;
  color: #7f8c8d;
}

/* Images */
.flav-md-img {
  max-width: 100%;
  height: auto;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

## Usage

1. Prepare Markdown file and stylesheet
2. Convert Markdown to HTML using flav-md
3. CSS classes are automatically added to the generated HTML
4. Apply styling using CSS

For detailed usage instructions, see [README.md](https://github.com/jiko21/flav-md/blob/master/README.md).
