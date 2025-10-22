# CSS Styles (Public Styling API)

All styles are defined in `styles.css` and apply globally.

## Global reset
- **Selector**: `*`
- **Rules**:
  - `margin: 0`
  - `padding: 0`
- **Effect**: Removes default spacing from all elements.

## Octocat image
- **Selector**: `#octocat`
- **Rules**:
  - `display: block`
  - `width: 384px` — fixed image width
  - `margin: 50px auto` — centers image with vertical spacing
- **Effect**: Centers and sizes the image.

## Paragraph text
- **Selector**: `p`
- **Rules**:
  - `display: block`
  - `width: 400px`
  - `margin: 50px auto`
  - `font: 30px Monaco, "Courier New", "DejaVu Sans Mono", "Bitstream Vera Sans Mono", monospace`
- **Effect**: Centers the paragraph, constrains width, and sets monospace typography.

## Customization
- To change image width, override `#octocat { width: ... }`.
- To center other images similarly, assign them `display: block` and `margin: 50px auto` or reuse the `#octocat` styles with a new class.
- Adjust paragraph font size or family by overriding `p { font: ... }`.

### Example override
```html
<style>
#octocat { width: 256px; }
p { font: 20px "Courier New", monospace; }
</style>
```
