# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Keep the fixed header height and anchor offset coordinated

[src/components/Navbar.jsx](src/components/Navbar.jsx) uses a fixed header with vertical padding, while `.hash-span` in [src/index.css](src/index.css) reserves a hard-coded 100px offset using a negative margin and bottom padding. When real section anchors are implemented, compare the offset with the rendered header at both breakpoints so a targeted heading is not covered by the fixed bar.
