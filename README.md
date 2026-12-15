## Check the production bundle

The repository defines separate Vite development, build and preview scripts. Use `npm run build` before checking `npm run preview`; a working dev server alone does not verify the production bundle. In the preview, confirm the portfolio opens and its 3D content loads before deploying.

**Source to inspect:** [`index.html`](index.html), [`package.json`](package.json).

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh
