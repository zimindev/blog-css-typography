# CSS Typography: How to Make Text Easy to Read ✍️

![CSS Typography: How to Make Text Easy to Read](cover.png)

> Font stacks, rem units, line height, line length, fluid headings with clamp() and loading your own web font with @font-face.

📖 Read on the blog: [blog.zimin.dev/css-typography-readable-text](https://blog.zimin.dev/css-typography-readable-text/)

▶️ Live demo: [zimindev.github.io/blog-css-typography](https://zimindev.github.io/blog-css-typography/)

Hi, friends! Most of any website is text. A few CSS properties turn a tiring page into one that is pleasant to read.

## A solid base

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #24292f;
}
```

A font stack is read from left to right: the browser takes the first font it has. Always finish with a generic family such as `sans-serif`. Write `line-height` without units, so every element calculates it from its own font size.

## Why rem and not px

`1rem` equals the font size of the root element, usually 16px. If a visitor enlarges the font in the browser settings, sizes in `rem` grow with it and sizes in `px` do not.

```css
h1 { font-size: 2.5rem; }    /* 40px by default */
h2 { font-size: 1.75rem; }   /* 28px */
small { font-size: 0.875rem; } /* 14px */
```

## Line length

It is hard to read lines that stretch across the whole screen. A comfortable width is roughly 45–75 characters. The `ch` unit is based on the width of the digit 0 and fits well here:

```css
.article {
  max-width: 65ch;
  margin-inline: auto;
}
```

## Fluid headings without media queries

```css
h1 {
  /* minimum, preferred, maximum */
  font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem);
  line-height: 1.15;
  text-wrap: balance;
}
```

`clamp()` keeps the heading between two limits, and `text-wrap: balance` evens out the lines so that one lonely word is not left at the end.

## Your own web font

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-variable.woff2") format("woff2");
  font-weight: 100 900; /* a variable font */
  font-display: swap;   /* show text before the font loads */
}

body {
  font-family: "Inter", system-ui, sans-serif;
}
```

## Truncating long text

```css
/* one line */
.title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

/* three lines */
.excerpt {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

Tip: two font families on a site are enough, and each extra file slows down loading. Read more: [CSS fonts on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_fonts).

## Code examples

All snippets from the article as separate files:

- [01-a-solid-base.css](examples/01-a-solid-base.css)
- [02-why-rem-and-not-px.css](examples/02-why-rem-and-not-px.css)
- [03-line-length.css](examples/03-line-length.css)
- [04-fluid-headings-without-media-queries.css](examples/04-fluid-headings-without-media-queries.css)
- [05-your-own-web-font.css](examples/05-your-own-web-font.css)
- [06-truncating-long-text.css](examples/06-truncating-long-text.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
