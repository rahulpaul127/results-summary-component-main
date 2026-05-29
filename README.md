# Frontend Mentor - Results summary component solution

This is a solution to the [Results summary component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/results-summary-component-CE_K6s0maV). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

| ![Desktop design](./design/desktop-design.jpg) | ![Mobile design](./design/mobile-design.jpg) |
| :--: | :--: |
| Desktop | Mobile |

### Links

- Solution URL: [Frontend Mentor Solution](https://www.frontendmentor.io/solutions/results-summary-component-ximd7YfA_d)
- Live Site URL: [GitHub Pages](https://rahulpaul127.github.io/results-summary-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (design tokens)
- CSS Flexbox
- Mobile-first responsive workflow

### What I learned

During this project, I gained experience in matching precise design specifications:

- **CSS Variables and Transparency:** I set up a robust design system using CSS custom properties for colors. I utilized `hsla()` to create the transparent background tints for the summary items, perfectly matching the design.

```css
.summary-item.reaction {
  background-color: var(--light-red-bg); /* hsla(0, 100%, 67%, 0.05) */
  color: var(--light-red);
}
```

- **Complex Gradients:** I applied linear gradients to the main result section and the circular score display, transitioning between vibrant blue and violet hues.

```css
.result-section {
  background: linear-gradient(to bottom, var(--grad-bg-1), var(--grad-bg-2));
}
```

- **Responsive Layout:** I transitioned cleanly from a single-column stacked layout on mobile to a two-column card layout on desktop using CSS Flexbox.

### Continued development

- **Dynamic Data Fetching:** In future iterations, I plan to integrate JavaScript to fetch the summary data from the provided `data.json` file and dynamically render the HTML list items to make the component data-driven.

## Author

- Frontend Mentor - [@rahulpaul127](https://www.frontendmentor.io/profile/rahulpaul127)
- Twitter - [@rahulpaul127](https://x.com/rahulpaul127)
