# React + Vite

## Portfolio components and 3D assets

[App.jsx](src/App.jsx) composes the page in this order: navigation and hero, about, experience, tech, works, feedback, then contact. The star canvas shares the contact section. Start with the corresponding component if you want to change one section instead of the whole page.

The [canvas exports](src/components/canvas/index.js) list the 3D entry points. [Computers.jsx](src/components/canvas/Computers.jsx) currently renders a text placeholder, even though a desktop scene is bundled under [public/desktop_pc](public/desktop_pc/). Do not assume the bundled model appears in the hero.

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh
