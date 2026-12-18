# Moles to Melanoma Client

React client for the Moles to Melanoma tool, built with [Vite](https://vite.dev). Use Node.js 24.15 or later (see `.nvmrc` at the repository root); the deploy workflow uses Node 24.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Vite dev server on http://localhost:3000. |
| `npm run build` | Format the sources with Prettier, then build the production bundle into `build/`. |
| `npm run preview` | Serve the production build locally. |
| `npm test` | Run the unit tests once with Vitest. |
| `npm run format` | Format the sources with Prettier. |

## Notes

- Files that contain JSX must use the `.jsx` extension.
- Static assets in `public/` are served from the site root, for example `/assets/images/...`.
- Environment variables exposed to the client must be prefixed with `VITE_` and read with `import.meta.env`.
