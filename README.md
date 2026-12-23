# 3D Portfolio Website

**A one-page portfolio with a 3D character that follows your mouse.** Built with React, Three.js and GSAP. Developers can use it as a starting point for their own site.

![Preview of the 3D portfolio](docs/screenshots/preview.jpg)

> This is my version of [akashrmalhotra/3d-portfolio](https://github.com/akashrmalhotra/3d-portfolio). The design and 3D scene come from that project. I changed the content, made the images smaller and added search engine tags. My current website is [bhavishyasingla.com](https://bhavishyasingla.com).

## Features

- A 3D character that reacts to the mouse
- Smooth scroll animations with GSAP
- Sections for about, career, skills, work and contact
- Images in WebP, so the page loads faster

## Run it on your computer

You need [Node.js](https://nodejs.org/) 18 or newer.

```bash
git clone https://github.com/bhavishyasingla1/3d-portfolio.git
cd 3d-portfolio
npm install
npm run dev
```

`npm run build` makes the final site in `dist/`.

## Make it yours

| Change this | In this file |
|---|---|
| Text and projects | `src/components/About.tsx`, `Career.tsx`, `WhatIDo.tsx`, `Work.tsx` |
| Colours and layout | `src/components/styles/` |
| 3D character | `src/components/Character/` |
| Title and share image | `index.html` |

If the page is slow on an old laptop, lower the effects in `src/components/Character/`.

## License

[MIT](LICENSE). Please keep the original copyright line.

---

Made by [Bhavishya Singla](https://bhavishyasingla.com). I build things with AI and show you how. [GitHub](https://github.com/bhavishyasingla1) · [LinkedIn](https://www.linkedin.com/in/bhavishyasingla1/)
