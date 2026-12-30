# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Keep smooth anchor scrolling optional

[src/index.css](src/index.css) sets `scroll-behavior: smooth` in the universal selector. For a future accessible portfolio, honor `prefers-reduced-motion: reduce` by disabling smooth scrolling on the scroll container; verify the same section and header offset are reached with and without animated scrolling, independently of the 3D loader.
