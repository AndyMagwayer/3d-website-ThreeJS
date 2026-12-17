# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Where to add a portfolio section

[`src/App.jsx`](src/App.jsx) composes the page inside one BrowserRouter. For the section order, edit that composition; for the decorative stars behind the contact section, look for `StarsCanvas` in the contact wrapper. The React entry point in [`src/main.jsx`](src/main.jsx) simply mounts `App`.
