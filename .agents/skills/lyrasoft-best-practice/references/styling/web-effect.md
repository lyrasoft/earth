# Visual Effects and Dynamic Features Guide

## Scope and cautions

- This guide focuses on TypeScript effects in Windwalker MVC SSR. It does not apply to pure Vue / Nuxt applications.
- If a package is available or a specific package has been requested, do not implement effects using raw code unless the requirement cannot be met with an existing package or you know of a more suitable package.
- Effects do not need to account for the `prefers-reduced-motion` setting unless the user explicitly requests it.
- Trigger entrance effects and animations every time they enter the viewport by default, unless the user specifies that they should run only once.
- Do not add extra toggle or test buttons for interactive effects, including mouse-triggered or hover effects, unless requested.
- For mouse-triggered effects, if mobile behavior is unspecified, pause to ask the user and offer recommendations.
- If an effect is requested from Figma, first check whether it is implemented on the canvas or indicated by annotations, descriptions, demos, or a prototype. Ask the user if anything is unclear. If there are many effects, present a plan before implementing them.

## Common Packages

- For styled alert dialogs, prefer sweetalert: <https://sweetalert.js.org/>
  - Internal documentation: <https://lyrasoft.atlassian.net/wiki/x/voBqZ>
- For scroll-triggered entrance animations, prefer AOS: <https://raw.githubusercontent.com/michalsnik/aos/refs/heads/v2/README.md>
  - Luna includes AOS. Initialize it with `usAOS()` and configure effects with `data-aos`.
- For banner carousels, prefer Swiper: <https://swiperjs.com/>
- For toast notifications, prefer Toastify: <https://apvarun.github.io/toastify-js/>
  - Internal documentation: <https://lyrasoft.atlassian.net/wiki/x/AQDJWQ>
- A package is available for favorite buttons: <https://github.com/lyrasoft/luna-favorite>
- Password strength functionality: <https://lyrasoft.atlassian.net/wiki/x/AQDcew>
- Taiwan county and city dropdown selector: <https://lyrasoft.atlassian.net/wiki/x/AgBihw>

## Guidelines by Effect

- Page transitions for SSR websites: <https://lyrasoft.atlassian.net/wiki/x/AgAnbg>
- Trigger functionality when an element first enters the viewport: <https://lyrasoft.atlassian.net/wiki/x/BYC7Yg>
