# Contractor & Home-Project Starter (SvelteKit 2 + Svelte 5 + TypeScript)

An MIT open-source **SvelteKit 2 + Svelte 5 + TypeScript** starter for residential contractors and homeowner project portals, pre-wired with:

- **Keyless Sizing Calculators** via `<CalculatorEmbed>` (`https://instabids.ai/us/embed/calculators/*?credit=off`, zero cookies, zero API keys, attribution off by default).
- **47 Bilingual OHQS v1 Scope Forms** via [`@ohqs/schema`](https://github.com/instabids/open-home-quote-standard) (English + Spanish conditional branching, printable `@media print` scope sheet, local JSON export).
- **Static Deployment Ready** via `@sveltejs/adapter-static` (live demo on GitHub Pages).

- **Live Demo:** [instabids.github.io/contractor-starter-sveltekit](https://instabids.github.io/contractor-starter-sveltekit/)
- **Pure-Math JS/TS Library:** [instabids/home-project-calculators-js](https://github.com/instabids/home-project-calculators-js)

Maintained by **InstaBids Labs, Inc.** ([instabids.ai](https://instabids.ai)).

> **Product boundary:** All calculators compute physical dimensions, engineering sizing, and material quantities only — never invented dollar prices.

## Quick Start

```bash
npm install
npm run dev
```

Type-check and build static output to `build/`:

```bash
npm run check
npm run build
```

## Customization

- Swap calculator slugs in `src/routes/+page.svelte` using any live slug from `https://instabids.ai/us/calculators/index.json`.
- Attribution stays off by default (`credit="off"`). If you explicitly enable `credit="on"`, `<CalculatorEmbed>` renders neutral text (`"Powered by InstaBids"`) with `rel="nofollow noopener noreferrer"`.

## License

Starter code: [MIT License](LICENSE). Bundled OHQS question wording: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) via `@ohqs/schema`.
