![MK-GeoScope — project banner](assets/banner.svg)

# MK GeoScope

**Country explorer & geographic comparison**

Explore 250+ countries with population, languages and currencies — and compare nations side by side.

**Live:** https://09-web-geographic-explorer.vercel.app

## What it does

- Browse 250+ countries from the REST Countries API
- Country detail: population, languages, currencies, region
- Side-by-side country comparison
- Client-side search and filtering
- React Router for deep-linkable country pages

## Stack

React 19 · TypeScript · Vite 6 · Axios · React Router · Framer Motion · Tailwind 4

## Getting started

```bash
npm install
npm run dev        # Vite dev server
npm run build
npm run preview
```

## Scripts

| Script | Runs |
|---|---|
| `production` | npm run build && npm start |
| `lint` | eslint . |
| `dev` | vite |
| `build` | tsc && vite build |
| `preview` | vite preview |
| `type-check` | tsc --noEmit |
| `test` | vitest run |
| `test:ui` | vitest --ui |
| `test:coverage` | vitest run --coverage |
| `lint:fix` | eslint . --fix |
| `format` | prettier --write . |
| `format:check` | prettier --check . |
| `test:watch` | vitest |

## Testing

```bash
npm test
npm run test:coverage
```

## Why this is here

A clean example of external API integration: typed responses, loading and error states, and routing that stays shareable.

## License

MIT — see [LICENSE](LICENSE).

---

Built by **Kazi Musharraf** — [mkazi.live](https://mkazi.live) · [AI engineering portfolio](https://devtools.mkazi.live) · [GitHub](https://github.com/mk-knight23)
