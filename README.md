# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Mobile viewport sizing prerequisite

[index.html](index.html) supplies a character encoding and favicon but no viewport meta element. The [Tailwind configuration](tailwind.config.js) defines an `xs` screen at 450px, so a mobile browser using its default wide layout viewport may not exercise the intended breakpoint. Add the appropriate viewport declaration in a future source change and check breakpoints at actual CSS-pixel widths before modifying responsive classes.
