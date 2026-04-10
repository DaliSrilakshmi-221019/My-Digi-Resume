# Bootstrap 5 Carousel Components & Classes

This document outlines every class and property used in the `carousel.html` file and provides a clear description of its purpose.

## 1. Layout & Spacing Classes
- **`container`**: A core Bootstrap class that provides a responsive, fixed-width or fluid container for wrapping site contents. It horizontally centers your content and adds padding.
- **`mt-5`**: A utility class that adds `margin-top` to the element. The `5` represents the maximum standard spacing value in Bootstrap (giving the carousel space below the top of the browser window).

## 2. Main Carousel Wrapper
- **`carousel`**: This class designates the main wrapper for the component, initializing the Bootstrap JavaScript to treat the inner content as a carousel.
- **`slide`**: Adds a smooth CSS transition and animation effect when switching from one carousel item to the next. Without it, images will just instantly snap and replace one another.
- **`data-bs-ride="carousel"`**: Note: This is a data attribute, not a class. This tells Bootstrap to begin animating the carousel immediately upon page load.

## 3. Carousel Indicators (The bottom slide dots)
- **`carousel-indicators`**: A wrapper class that positions and styles the small clickable buttons (indicators) usually found at the bottom-center of the slides.
- **`active`**: Applies the highlighted/selected visual state to the indicator representing the currently active slide. You only put this on one indicator.

## 4. Carousel Inner Content
- **`carousel-inner`**: A wrapper for all the individual slides. It handles the overflowing content so that images not currently active are hidden off-screen.
- **`carousel-item`**: Wraps each individual slide. Items inside are grouped together and move together when the slide changes.
- **`active`**: When applied to a `carousel-item`, it denotes which item should be visible by default on page load. Only ONE item must have this class.

## 5. Image Display & Sizing Utilities
- **`d-block`**: Stands for `display: block`. It prevents the browser from placing images inline, forcing it onto its own block level.
- **`w-100`**: Stands for `width: 100%`. It forces the image to stretch horizontally to match the full width of the `carousel-inner` container, regardless of the image's original dimensions.

## 6. Carousel Captions
- **`carousel-caption`**: Positions the text content over the image, typically anchoring it near the bottom and centering it within the carousel view.
- **`d-none`**: A responsive utility that completely hides the caption by default (`display: none`).
- **`d-md-block`**: A responsive utility that restores the caption to `display: block` on medium screens (`md`) and larger. Together with `d-none`, this correctly hides the bulky text on very small mobile screens to keep the image visible.
- **`text-bg-dark`**: Applies a dark background color to the text block, while automatically flipping the text itself to white so that it maintains high contrast.
- **`rounded`**: Adds visually pleasing rounded corners to the dark background outline box around the text.
- **`px-2`**: Adds horizontal padding (`padding-left` and `padding-right`) to the inside of the background box so text is not pressed aggressively against the edges.
- **`opacity-75`**: Reduces the background opacity (transparency) to 75%, allowing the user to slightly see the image behind the caption block.

## 7. Controls (Left/Right Navigation Arrows)
- **`carousel-control-prev`** / **`carousel-control-next`**: Handles the positioning, hitbox area, hover effects, and opacity for the left and right invisible clickable zones overriding the edges of the image.
- **`carousel-control-prev-icon`** / **`carousel-control-next-icon`**: Inserts the actual SVG arrow graphic seen in the center of the control hitbox.
- **`visually-hidden`**: Hides the literal "Previous" and "Next" fallback text from the screen visually, but keeps the text readable by screen readers (for improving website accessibility).
