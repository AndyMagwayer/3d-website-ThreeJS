# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Initialize the scroll-dependent header on mount

[Navbar.jsx](src/components/Navbar.jsx) initializes `scrolled` to false and updates it only when a subsequent scroll event runs. On a browser-restored scroll position, inspect the header immediately after loading, before scrolling again. If the transparent state appears over lower content, invoke the same scroll-state calculation once during the effect, while keeping the existing event listener cleanup.
