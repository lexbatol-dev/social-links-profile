# Frontend Mentor - Social links profile solution

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [Source code](https://github.com/lexbatol-dev/social-links-profile)
- Live Site URL: [Preview](https://lexbatol-dev.github.io/social-links-profile/)

## My process

### Built with

- Semantic HTML5 (`main`, `h1`, `ul` / `li` / `a`, `footer`)
- CSS custom properties
- Flexbox
- Mobile-first layout with one media query
- Self-hosted Inter variable font (converted to `.woff2`)

### What I learned

- **Flexbox axes:** `justify-content` only moves items when there is free space on the main axis. I removed one that did nothing by commenting rules out one at a time.
- **Why `width: 100%` mattered on `main`:** `main` was shrinking to fit its content because its parent used `align-items: center`, so the card's percentage width was too small. Giving `main` a full width fixed it. I keep forgetting this!!
- **Styling the `a`, not the `li`:** my buttons were styled on the `li`, so only the text was clickable. I moved the background, padding and radius onto the `a` with `display: block`, so the whole button is now the tap target.
- **Focus states:** hover alone leaves out keyboard users, so I learned about and used `:focus-visible` too. The focus ring has to contrast with what is behind it, so I changed it to green after the previous dark grey I used was almost invisible on the card.
- **Reduced motion:** some people turn on "reduce motion" in their device settings. I used `@media (prefers-reduced-motion: reduce)` to turn off the `transition` on the buttons and footer links, so the colour still changes but without the fade. The block has to come after the rules it overrides, otherwise it doesn't work.
- **Empty `alt`:** the name is right under the avatar, so I used an empty `alt=""` so screen readers don't read the name twice.
- **`line-height` on headings:** my `h1` box was 36px tall for 24px text because of the inherited `1.5` line-height. Lowering it to `1.4` fixed the gap between the name and the location.
- **Checking against the design:** I used a PerfectPixel overlay in DevTools and found the desktop card needs `2.5rem` padding, but the mobile one needs `1.5rem`. That is why there is one media query at 40rem.
- **Fonts:** converting the `.ttf` to `.woff2` made the font file much smaller.

### Continued development

- I want to keep practicing CSS Flexbox more!
- I will also consider looking for a challenge that'll help me to practice CSS Grid earlier but I also don't want to rush into it as I am still trying to understand Flexbox well enough
- Practicing with `clamp()` and fluid sizing is also on my list

### Useful resources

- [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [WCAG contrast requirements](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

## Author

- Frontend Mentor - [@lexbatol-dev](https://www.frontendmentor.io/profile/lexbatol-dev)
