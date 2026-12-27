# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Keep the canvas loading indicator legible

The `.canvas-loader` in [src/index.css](src/index.css) makes a spinner entirely from animated `box-shadow` values and moves any text off-screen using `text-indent: -9999em`. If changing loader styling, preserve an accessible loading status separately from the visual spinner; test with the animation disabled and verify a loading label is still exposed.
