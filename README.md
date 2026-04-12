# Line House CSS

A charming, pure CSS illustration of a cartoon house nestled among trees, created using only HTML and CSS. This project showcases creative use of CSS properties like clip-path, pseudo-elements, and gradients to build a detailed scene without any images or JavaScript.

## Demo

🌐 [View Live Demo](https://binaryvortex.github.io/Line-House-CSS/)

![Screenshot of Line House CSS](Screenshot%202026-04-13%20023249.png)

## Features

- **Pure CSS Artwork**: Entirely built with CSS, no images or external dependencies
- **Responsive Design**: Uses `vmin` units for scalable, responsive layout
- **Customizable Colors**: CSS custom properties (variables) for easy color theming
- **Lightweight**: Minimal HTML structure with detailed styling

## Usage

1. Download or clone the repository.
2. Include `style.css` in your HTML file.
3. Add the HTML structure with the appropriate classes as shown in `index.html`.

Example:
```html
<div class="cartoon hb">
  <div class="bg"></div>
  <!-- Add other elements as needed -->
</div>
```

## How It Works

The illustration is composed of multiple positioned `div` elements, each styled to represent parts of the house, trees, and background. Techniques include:
- Borders for outlines
- `clip-path` for complex shapes
- Pseudo-elements (`::before` and `::after`) for additional details
- Gradients and shadows for depth and lighting effects

## Customization

Modify the CSS custom properties in the `.cartoon` selector to change colors:
```css
.cartoon {
  --bg: #fef4e5;
  --main: #ffaf50;
  --line: #411432;
  /* etc. */
}
```

## License

This project is open source. Feel free to use, modify, and distribute.