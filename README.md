# Frontend Mentor - Meet landing page solution

This is a solution to the [Meet landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/meet-landing-page-rbTDS6OUR).

## Table of contents

- [Frontend Mentor - Meet landing page solution](#frontend-mentor---meet-landing-page-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

| Mobile                                 | Tablet                                  | Desktop                                 | Desktop 2                                 |
| :------------------------------------- | :-------------------------------------- | :-------------------------------------- | :---------------------------------------- |
| <img src="./screenshots/mobile.png" /> | <img src="./screenshots/tablet.png"  /> | <img src="./screenshots/desktop.png" /> | <img src="./screenshots/desktop-2.png" /> |


### Links

- Solution URL: [here](https://github.com/JNedelinov/meet-landing-page)
- Live Site URL: [here](https://jnedelinov-meet.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

In this project, I learned how to intentionally allow an image to overflow its parent container to achieve a specific "bleeding" design effect. By setting a fixed height on the .img-cont while allowing the image's intrinsic aspect ratio to dictate the width, the image naturally expands beyond the container's horizontal bounds.

Key Techniques used:

overflow: hidden on the header: This ensures that even though the image is "larger" than its immediate container, it doesn't create a horizontal scrollbar for the whole page. It clips the image at the edge of the layout.

flex-direction: column & align-items: center: These properties kept the overflowing image centered, so the "overflow" happened equally on both the left and right sides.

Aspect Ratio Preservation: By only restricting the max-height: 100%, I allowed the browser to calculate the width automatically, which is what creates that intentional "cropped" look from the design.

```html
<header>
  <div class="img-cont tablet mobile">...</div>

  <div class="img-cont left dsktp">...</div>

  <div class="hero">...</div>

  <div class="img-cont right dsktp">...</div>
</header>
```
```css
header {
  padding: 4rem 2rem 2rem 2rem;

  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  gap: 2.5rem;

  text-align: center;

  overflow: hidden;
}

header .img-cont {
  height: 10rem;
}

header .img-cont img {
  max-height: 100%;
}

header .dsktp {
  display: none;
}
```

### Useful resources

* MDN
* Kevin Powell's videos and other YouTubers
* CSS-Tricks
* etc.

## Author

- GitHub - [@JNedelinov](https://github.com/JNedelinov)
- Frontend Mentor - [@JNedelinov](https://www.frontendmentor.io/profile/JNedelinov)
- LinkedIn - [@Zhulien Zhivkov](https://www.linkedin.com/in/zhulien-zhivkov-493889119/)