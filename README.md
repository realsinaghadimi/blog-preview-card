# Frontend Mentor - Blog Preview Card

A responsive blog preview card built as part of the [Frontend Mentor Blog Preview Card challenge](https://www.frontendmentor.io/challenges/blog-preview-card-aoyA2M612M).

## Overview

### The Challenge

The goal was to recreate the provided Blog Preview Card design as closely as possible while building a clean, responsive layout.

The card displays:
- A blog article illustration.
- A category badge and publication date.
- An article title and description.
- Author information and profile image.

### Screenshot

<!-- Add your own project screenshot here -->
![Blog Preview Card Screenshot](./docs/assets/blog-preview-card.png)

### Links

- **Live Site:** [View Live Site](https://blog-preview-card-main-94aj1055t-codingwithsinas-projects.vercel.app/)
- **Solution Repository:** [View on GitHub](https://github.com/realsinaghadimi/blog-preview-card)
- **Challenge:** [Frontend Mentor - Blog Preview Card](https://www.frontendmentor.io/challenges/blog-preview-card-aoyA2M612M)

## My Process

### Built With

- Semantic HTML5 markup
- CSS3
- CSS custom properties (variables)
- CSS Grid
- Flexbox
- CSS cascade layers (`@layer`)
- CSS nesting
- Modern CSS functions (`min()`)
- Mobile-friendly layout
- Google Fonts - Figtree

### What I Learned

This project helped me strengthen my understanding of modern CSS techniques and improve the way I organize stylesheets.

Some of the concepts I practiced include:

**1. CSS Cascade Layers**

I used `@layer` to organize my stylesheet into separate sections, making the CSS structure easier to understand and maintain.

```css
@layer reset {
  /* Reset styles */
}

@layer layout {
  /* Layout and component styles */
}
```

**2. CSS Nesting**

I practiced native CSS nesting to keep related styles together and improve stylesheet readability.

```css
.card__title {
  font-size: 1.5rem;

  &:hover {
    color: var(--yellow);
  }
}
```

**3. Modern CSS Sizing Functions**

I used `min()` to create a flexible card width that adapts to smaller screens while maintaining a maximum width.

```css
main {
  width: min(21rem, calc(100% - 2rem));
}
```

**4. CSS Custom Properties**

I used custom properties to define reusable colors, typography settings, and font weights, making the design easier to maintain.

```css
:root {
  --yellow: hsl(47, 88%, 63%);
  --white: hsl(0, 0%, 100%);
  --gray-500: hsl(0, 0%, 42%);
  --gray-950: hsl(0, 0%, 7%);
}
```

## Project Structure

```text
blog-preview-card/
├── assets/
│   └── images/
├── design/
├── docs/
│   └── assets/
├── index.html
├── style.css
└── README.md
```

## Author

- **GitHub:** [@realsinaghadimi](https://github.com/realsinaghadimi)
- **Frontend Mentor:** [@realsinaghadimi](https://www.frontendmentor.io/profile/realsinaghadimi)

---

If you have any suggestions or feedback, feel free to share them. I'm always looking for ways to improve my frontend development skills!
