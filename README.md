# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Navigation and unfinished sections

The fixed header has separate desktop and mobile menus. Both use the same [navigation entries](src/constants/index.js), so edit the label or fragment there once and verify it in both layouts.

| What you see | What to check |
| --- | --- |
| The header changes color on scroll | [Navbar](src/components/Navbar.jsx) switches from transparent to the primary background after 100 pixels. |
| A menu item changes the URL but doesn't jump | Check that its target section renders a matching `id`. The menu's `#contact` and `#work` links currently point to sections whose [contact](src/components/Contact.jsx) and [work](src/components/Works.jsx) components are still plain placeholders. |
| The page says “Contact” without a form | That's the current component output; the EmailJS dependency in the manifest doesn't mean the form is wired. |
