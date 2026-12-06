# BrainBox

BrainBox is a responsive, static landing page for an online learning platform. It introduces available courses, shows sample learning plans, highlights course certificates, and collects learner feedback.

## Features

- Responsive landing page with navigation links to each section.
- Eight course cards covering programming, app development, web development, digital marketing, and AI/ML.
- Animated, translucent glass-style course cards with course ratings and displayed prices.
- Three learning plans: Basic, Standard, and Pro.
- A custom certificate preview built with HTML and CSS.
- Feedback form with fields for a learner's name, email, course, rating, and comments.
- Rotating learner photos in the feedback section.
- Green, dark coffee, and white visual palette, with responsive layouts and reduced-motion support.

## Project files

```text
.
├── index.html   # Page content and sections
├── index.css    # Layout, color palette, responsive styles, and animations
├── Readme.md    # Project documentation
└── img/         # Local images used in the feedback slideshow
```

The page also loads some images and the DM Sans and Manrope fonts from external websites. The certificate preview is drawn in the page itself and does not rely on an image.

## Run locally

No package installation or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a web browser.

For live reload while editing, open the project folder in Visual Studio Code and use a local static-server extension such as Live Server.

## Notes

- This is a front-end-only demo. The course and plan links navigate within the page; no enrollment or payment service is connected.
- The feedback form has no server-side handler, so submitted feedback is not stored.
- Externally hosted images and fonts require an internet connection. The locally stored slideshow images remain available offline.