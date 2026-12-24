# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Mobile navigation trigger semantics

[Navbar.jsx](src/components/Navbar.jsx) renders the mobile toggle as an image with `alt='menu'` and an `onClick` handler, switching between the menu and close artwork according to `toggle`. In a future reusable component, use a keyboard-focusable button and expose the expanded state as well as the current action name. Check that the panel closes after selecting a menu item.
