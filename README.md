# Simple Hosting Landing Page

This project is a small, fast, and responsive hosting-landing page built with plain HTML5, CSS3, and vanilla JavaScript. It demonstrates a clear folder structure, a hero section with CTA, a three-column pricing table, and an FAQ accordion implemented in JavaScript.

**Features**

- Hero section: prominent heading + CTA button
- Pricing table: 3 plans (Basic / Pro / Business)
- FAQ: accessible accordion with expand/collapse behavior using vanilla JS
- Fully mobile responsive with a clean, minimal CSS approach

**Technical requirements satisfied**

- Uses only HTML5, CSS3, and vanilla JavaScript (no frameworks)
- Lightweight CSS and DOM-only JS for speed
- Semantic markup and simple ARIA attributes for accessibility

**Folder structure**

- [index.html](index.html) — main page
- [src/style.css](src/style.css) — styling (responsive + theme)
- [js/script.js](js/script.js) — accordion and small UI behaviors

Getting started

1. Open the project folder in your browser by double-clicking [index.html](index.html) or serve it with a tiny HTTP server for correct module/mime behavior.

Design notes

- The layout focuses on clarity: a centered hero, horizontally arranged pricing cards on wide screens that collapse to a vertical stack on mobile.
- The FAQ accordion uses progressive enhancement: content is readable with JS disabled (answers present but hidden via CSS), and JS adds keyboard/toggle interactions.
- Colors and spacing prioritize contrast and quick scanning.

Performance & accessibility

- Minimal DOM, no large images or external fonts by default to keep load fast.
- Buttons and accordion controls are keyboard-accessible and use aria-expanded where appropriate.
