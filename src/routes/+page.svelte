<script lang="ts">
  import CalculatorEmbed from "$lib/components/CalculatorEmbed.svelte";
  import ScopeSheetBuilder from "$lib/components/ScopeSheetBuilder.svelte";

  const CALCULATORS = [
    { slug: "concrete", label: "Concrete" },
    { slug: "roof-squares", label: "Roof Squares" },
    { slug: "btu-hvac-sizing", label: "HVAC BTU" },
    { slug: "deck-boards", label: "Deck Boards" },
    { slug: "fence-materials", label: "Fence Materials" },
    { slug: "paint", label: "Paint" },
    { slug: "drywall", label: "Drywall" },
    { slug: "gravel", label: "Gravel" },
  ] as const;

  let calcSlug = $state<string>(CALCULATORS[0].slug);
</script>

<main class="page">
  <header>
    <h1 style="margin:0 0 0.35rem;">Home Project Sizing &amp; Scope Starter (SvelteKit)</h1>
    <p class="muted" style="margin:0;">
      MIT SvelteKit 2 + Svelte 5 + TypeScript starter combining keyless zero-cookie
      material calculators and 47 offline bilingual Open Home Quote Standard (OHQS v1)
      scope forms. Strictly physical quantities and structured scopes — zero invented prices.
    </p>
  </header>

  <section class="card no-print">
    <h2 style="margin:0 0 0.2rem;">Material &amp; Sizing Calculator</h2>
    <p class="muted" style="margin:0;">
      Keyless, cookie-free calculators with attribution off by default (<code>credit="off"</code>).
    </p>
    <div class="row">
      {#each CALCULATORS as item (item.slug)}
        <button
          type="button"
          class={`btn ${calcSlug === item.slug ? "active" : ""}`}
          onclick={() => (calcSlug = item.slug)}
        >
          {item.label}
        </button>
      {/each}
    </div>
    <div style="margin-top:1rem;">
      <CalculatorEmbed slug={calcSlug} credit="off" />
    </div>
  </section>

  <ScopeSheetBuilder />

  <footer class="footer no-print">
    MIT open-source starter maintained by <strong>InstaBids Labs, Inc.</strong>
    (<a href="https://instabids.ai" target="_blank" rel="nofollow noopener noreferrer">instabids.ai</a>).
    Discover live calculator slugs at
    <a
      href="https://instabids.ai/us/calculators/index.json"
      target="_blank"
      rel="nofollow noopener noreferrer"
    >
      instabids.ai/us/calculators/index.json
    </a>
    and explore the
    <a
      href="https://github.com/instabids/open-home-quote-standard"
      target="_blank"
      rel="noopener noreferrer"
    >
      Open Home Quote Standard (OHQS v1)
    </a>.
  </footer>
</main>
