# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

### Screenshot

![](./screenshot.jpeg)

### Links

- Solution URL: https://github.com/RogerToyoyoshi/recipe-page
- Live Site URL: https://recipe-page-chi-two.vercel.app/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

For this project, i have set the display of the body to flex and separated the main section of the page from the footer. After that, i have set the flex-grow property of the main to 1, which makes it take up all the space in the screen that has not been taken by the footer.

I have also introduced the CSS Next-sibling combinators to create a separator between each section.

```css
article > section + section {
    padding-top: 2em;
    border-top: 1px var(--border) solid;
}
```

### Continued development

I want to apply studied flexbox properties and gridbox.

### Useful resources

- [Next-sibling combinator](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Next-sibling_combinator) - This allowed me repeat a separator for every time there is more than one article.

## Author

- Frontend Mentor - [@RogerToyoyoshi](https://www.frontendmentor.io/profile/RogerToyoyoshi)
- Github - [RogerToyoyoshi](https://github.com/RogerToyoyoshi)
