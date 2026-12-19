# Frontend Mentor - Testimonials Grid Section solution

This is my solution to the [Testimonials Grid Section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help improve front-end development skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive testimonials section featuring five cards with different background colors and profile images. The layout adapts to mobile, tablet and desktop screen sizes using CSS Grid.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size.

### Screenshot

![Testimonials Grid Section](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](https://github.com/UmutYuca/testimonials-grid-section)
- Live Site URL: [Live Demo](https://testimonials-grid-section-mu-ten.vercel.app/)

## My process

I started by building the semantic HTML structure for the testimonials and then moved on to styling the cards with CSS. I followed a mobile-first approach and used CSS Grid and media queries to create different layouts for mobile, tablet and desktop screens.

### Built with

- Semantic HTML5 markup
- CSS custom properties for the color palette
- Flexbox for profile and author alignment
- CSS Grid for responsive card layouts
- Mobile-first workflow
- CSS media queries
- Relative units (`rem` and `em`) for sizing and spacing
- `clip-path` for visually hiding the screen-reader-only heading
- Barlow Semi Condensed font

### What I learned

**Creating responsive layouts with CSS Grid**

I learned how to use `grid-template-areas` to arrange testimonial cards differently across tablet and desktop layouts. This helped me understand how to reorganize elements without changing the HTML structure.

**Choosing responsive breakpoints**

I practiced using separate breakpoints for tablet and desktop layouts. I tested different viewport widths and adjusted the breakpoints to make sure the cards had enough space and the layouts looked balanced.

**Improving accessibility with visually hidden content**

I learned how to use a `.sr-only` utility class and `clip-path: inset(50%)` to visually hide a heading while keeping it available to screen readers.

### What tripped me up

**Choosing responsive breakpoints and card dimensions.**

One of the challenges was finding the right breakpoint for the desktop layout. The initial breakpoint made the cards feel too narrow, so I tested different viewport widths and settled on a wider breakpoint.

I also spent time adjusting the card spacing, typography and box shadows to get closer to the reference design.

### Continued development

- Improve my understanding of CSS Grid and responsive layouts.
- Become more confident with choosing breakpoints and sizing values.
- Practice creating accessible and semantic HTML structures.
- Improve my understanding of CSS effects such as box shadows and background images.

### AI collaboration

I used ChatGPT as a learning and review partner during this project.

- I discussed HTML semantics, CSS concepts and responsive layout decisions.
- I used feedback to understand problems and make adjustments rather than simply copying a complete solution.

## Author

- Frontend Mentor - [@UmutYuca](https://www.frontendmentor.io/profile/UmutYuca)
- GitHub - [@UmutYuca](https://github.com/UmutYuca)
