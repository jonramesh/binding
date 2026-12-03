<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

Demo/template for our [third projects](https://typography-interaction-2627.github.io/project/3/).

> **Students will now create a “book,” assembling a collection of texts from their previous work into a cohesive whole—responding via their curation/selections, in writing, and with their design itself.**
>
> The goal of this project is to apply the skills you have now developed across *multiple* web pages—creating your first *website*. This “book” will include a homepage (its cover), navigation (table of contents), individual pages for each text (chapters), and your introduction (a colophon). It will house your texts and allow a reader to move between them all. The final website will be responsive for screen ~~and print~~ layouts across all its pages.

## About the readings

All three readings ask how power works when it no longer has to force anyone. They look at how it works through brands, logos, and the networks we choose to join.

- **Brand States: Postmodern Power, Democratic Pluralism, and Design** (Metahaven, 2008) looks at how nations brand themselves like companies. Metahaven argues that behind soft power is network power, which comes from setting standards that everyone ends up having to follow.
- **Honeywell, I'm Home! The Internet of Things and the New Domestic Landscape** (Justin McGuirk, 2015) looks at the smart home and how products that promise to make life more efficient also collect data and quietly shape how we live.
- **Brand New Worlds: Corporate Makeovers and Dead Logos** (Andrew Blauvelt, 2011) looks at logo redesigns, online backlash, and what happens when logos are retired. Blauvelt asks why we feel like we own the brands we live with.

## My design

### Readings as windows

I designed the site to look like an old CRT desktop, with scanlines on every page. I scattered the windows on the landing page so the desktop would look like someone had been using it. I took some visual cues from *Severance*, which touches on some of the same ideas as the readings. I also borrowed the mix of typefaces from old computer ads because I wanted to connect the design to branding in the early days of the internet, when networks were starting to change who held power.

Each reading has its own page. The title sits in a window at the top, and the text is split into folder-like cards with lettered tabs that stick to the top as you scroll. Quotes open in small windows of their own. At the end of each reading, the windows for the other two are stacked so you can choose which one to open next.

### One color and one voice for each reading

I gave each reading its own color, title typeface, and background pattern.

| Reading | Color | Title and pattern |
| --- | --- | --- |
| 1. Brand States | Blue | Bold Guyana and rings that ripple up from the bottom |
| 2. Honeywell, I'm Home! | Orange | Blazium and a grid of dots |
| 3. Brand New Worlds | Green | GYS Pixels and diagonal lines |

### Emphasis

I used `<mark>` to highlight the people, organizations, and ideas that each argument relies on. The highlights match the reading's color. Each quote sits in a `<figure>`, with a `<figcaption>` above the `<blockquote>` to name the speaker and source. I used `<cite>` for source titles. In the second reading, I used `<b>` for the names of HAL and Dave Bowman in their conversation from *2001: A Space Odyssey*.

### Fonts

I used Geist Mono for body text, headings, navigation, and labels, and Alte Haas Grotesk for the titles on the landing page. On the reading pages, I used Guyana, Blazium, and GYS Pixels for the titles.

### Layout

- **Mobile** windows are nearly full width and still offset to the left and right. The text is smaller.
- **Tablet and desktop** layouts start at 35em and 60em. The base text size goes from 20px on mobile to 22px and then 25px. The margins get wider, and the windows get narrower so more of the stack shows.
- **On the reading pages**, the title window and cards sit in one column. Each card's tab sticks to the top of the screen as you scroll through it.

### Built with

- I used `header`, `article`, `section`, `nav`, and `footer` to structure the pages, and `figure`, `figcaption`, and `blockquote` for the quotes.
- I wrote the CSS mobile-first, with nesting and `>` child selectors. The larger layouts use `@media (width >= 35em)` and `@media (width >= 60em)`.
- All the windows share a grid cell. I used custom properties (`--i`, `--x`, `--y`, `--w`, `--h`) to arrange them and `:focus-within` to bring a window to the front when you click it.
- I used `repeating-linear-gradient()` and `repeating-radial-gradient()` for the CRT scanlines and background patterns, with `mask-image` to fade them out.
- For sizing and spacing, I used `rem`, `cap`, and `rcap` units, `clamp()` and `calc()`, and logical properties like `padding-inline` and `margin-block`.
- I published the site on GitHub Pages.

## Credits

Website designed and coded by Jonathan Ramesh for a class project in Typography & Interaction 2627.

The readings are reproduced for study. All rights remain with the authors. See the original articles for attribution and reuse terms.

- Metahaven, e-flux journal #1, December 2008. [Brand States: Postmodern Power, Democratic Pluralism, and Design](https://www.e-flux.com/journal/01/68478/brand-states-postmodern-power-democratic-pluralism-and-design/)
- Justin McGuirk, e-flux journal #64, April 2015. [Honeywell, I'm Home! The Internet of Things and the New Domestic Landscape](https://www.e-flux.com/journal/64/60855/honeywell-i-m-home-the-internet-of-things-and-the-new-domestic-landscape/)
- Andrew Blauvelt, Walker Art Center, December 2011. [Brand New Worlds: Corporate Makeovers and Dead Logos](https://walkerart.org/reader/brand-new-worlds-corporate-makeovers-and-dead/)

- [a CRT screen effect](https://codepen.io/lbebber/pen/XJRdrV) by lbebber
- [a polka-dot pattern](https://codepen.io/haiiiiiyun/pen/KKJvraL) by haiiiiiyun
- [a fade with mask-image](https://codepen.io/brianmtreese/pen/RwEVZRY) by brianmtreese
