# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Preserve a useful fallback for gradient backgrounds

In [src/index.css](src/index.css), `.green-pink-gradient` starts with `background: "#00cea8";`, a quoted string rather than a valid CSS color. Subsequent gradient declarations supply the intended styling in supporting browsers. If preserving a solid-color fallback, use an unquoted color and inspect the computed background while disabling the gradient declarations.
