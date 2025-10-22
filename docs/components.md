# Components

This project exposes a single HTML page defined in `index.html`.

## `<img id="octocat">`
- **Selector**: `#octocat`
- **Purpose**: Displays the Octocat image/gif centered on the page.
- **Attributes**:
  - `src` (string, required): URL of the image to display.
  - `alt` (string, recommended): Accessible text describing the image.
  - `id` (fixed): `octocat` used by CSS to style the image.
- **Behavior**: Styled to a fixed width and centered using margins.

### Example
```html
<img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" id="octocat" alt="octocat-gif" />
```

## `<p>` welcome text
- **Selector**: `p` (global paragraph element)
- **Purpose**: Shows the welcome or introduction message.
- **Attributes**:
  - Standard HTML paragraph attributes.
- **Behavior**: Styled with a monospace font, fixed width, and centered using margins.

### Example
```html
<p>Welcome to your first GitHub Pages website!</p>
```

## Accessibility notes
- Provide a meaningful `alt` attribute on the `<img>` for screen readers.
- Ensure color contrast is acceptable if you change styles in CSS.
