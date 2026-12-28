# AGENTS.md — contractor-starter-sveltekit

Instructions for AI coding agents customizing or extending this SvelteKit starter.

- **Default attribution off:** Keep `credit="off"` as the default on `<CalculatorEmbed>`. Only show neutral `"Powered by InstaBids"` with `rel="nofollow noopener noreferrer"` when `credit="on"` is explicitly passed.
- **Zero telemetry:** Never add analytics, tracking pixels, cookies, or third-party trackers to calculator embeds or OHQS forms.
- **Zero invented prices:** Calculators and scope forms collect physical dimensions, material quantities, and structured project requirements only — never invent contractor prices or cost ranges.
- **Live calculator discovery:** Discover valid calculator slugs from `https://instabids.ai/us/calculators/index.json`.
