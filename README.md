# Portfolio Website (HTML and CSS)

A fast, dependency-free personal portfolio written in **semantic HTML5 and vanilla CSS**. No framework, no build step and no JavaScript: one HTML file, one stylesheet, and a page that loads instantly on any device.

**Live site:** [osamaayub.github.io/Portfolio-Website](https://osamaayub.github.io/Portfolio-Website/)

![HTML5](https://img.shields.io/badge/HTML5-semantic-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-vanilla-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?style=flat-square&logo=github)

> **Main portfolio:** my full portfolio, with a CMS and admin dashboard, is at **[osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)**. This repo is the lightweight static version.

---

## Why plain HTML and CSS

The goal was to show that a polished, modern-looking page does not need a framework. Everything here is done with platform features:

- **Design tokens with CSS custom properties.** Colours, borders and surfaces are defined once in `:root` and reused across the page, so the whole theme can be changed in one place.
- **Layout with CSS Grid and Flexbox.** The about section uses a two-column grid, and the projects use `repeat(auto-fit, minmax(300px, 1fr))`, which adapts to any screen width without extra breakpoints.
- **Responsive by default.** A single `@media (max-width: 768px)` breakpoint collapses the two-column sections into one.
- **Motion without JavaScript.** The hero content fades up with staggered CSS `@keyframes`, and the fixed nav uses `backdrop-filter` for a frosted-glass effect.
- **Semantic, accessible markup.** `<nav>`, `<section>` and `<footer>` landmarks, real headings in order, and in-page anchor navigation.
- **Zero runtime cost.** No scripts to download or execute; the only external request is Google Fonts (Syne and DM Sans).

## Sections

| Section | Content |
| --- | --- |
| Hero | Headline, short intro and calls to action |
| About | Bio, tech stack pills and a work history timeline |
| Projects | Cards for Equigenix, BrightSpyre Portal, a full-stack job application and a lead management system |
| Contact | Email and phone links |

## Project structure

```
index.html    All markup and content
style.css     Design tokens, layout, components, animation and the responsive breakpoint
claude.md     Project notes and conventions used while building
```

## Running locally

No install needed. Clone the repo and open the file:

```bash
git clone https://github.com/osamaayub/Portfolio-Website.git
cd Portfolio-Website
open index.html        # macOS. On Windows use: start index.html
```

Or serve it so relative paths behave exactly like production:

```bash
npx serve .            # or: python3 -m http.server 8000
```

## Customizing

- **Content:** edit the text directly in `index.html`. Each section is marked with a comment (`<!-- HERO -->`, `<!-- ABOUT -->`, and so on).
- **Theme:** change the variables at the top of `style.css`, for example `--accent` and `--bg`.
- **Fonts:** swap the Google Fonts link in the `<head>` and the `font-family` rules in `style.css`.

## Deployment

The site is deployed with **GitHub Pages** from the `main` branch root. Any push to `main` republishes it automatically. Because it is fully static, it also works on Netlify, Vercel or any web server without changes.

## Possible improvements

- Add Open Graph and Twitter meta tags so shared links show a preview card
- Add a favicon and a meta description for search results
- Link each project card to its repository or live demo
- Add a `prefers-reduced-motion` rule to turn off the fade-in animation for users who ask for less motion

## Author

**Osama Ayub**, Full-Stack Software Engineer

- Portfolio: [osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)
- GitHub: [@osamaayub](https://github.com/osamaayub)
- LinkedIn: [osama-ayub](https://www.linkedin.com/in/osama-ayub/)
- Email: [osama.ayubwebdev@gmail.com](mailto:osama.ayubwebdev@gmail.com)
