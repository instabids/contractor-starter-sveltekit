<script lang="ts">
  interface Props {
    slug: string;
    credit?: "off" | "on";
    height?: number;
    title?: string;
  }

  let {
    slug,
    credit = "off",
    height = 520,
    title = "Home project sizing calculator",
  }: Props = $props();

  const SLUG_RE = /^[a-z0-9-]+$/;
  let validSlug = $derived(SLUG_RE.test(slug) ? slug : "concrete");
  let iframeSrc = $derived(
    `https://instabids.ai/us/embed/calculators/${validSlug}?credit=${credit === "on" ? "on" : "off"}`
  );
</script>

<div class="embed-shell">
  <iframe
    src={iframeSrc}
    {title}
    width="100%"
    height={height}
    loading="lazy"
    referrerpolicy="no-referrer"
    sandbox="allow-scripts allow-forms allow-same-origin"
    style="border: 1px solid #e2e8f0; border-radius: 10px; background: #fff;"
  ></iframe>
  {#if credit === "on"}
    <p class="credit-line">
      Powered by
      <a
        href="https://instabids.ai/us/calculators"
        target="_blank"
        rel="nofollow noopener noreferrer"
      >
        InstaBids
      </a>
    </p>
  {/if}
</div>

<style>
  .embed-shell {
    width: 100%;
  }
  .credit-line {
    margin: 0.45rem 0 0;
    font-size: 0.78rem;
    color: #64748b;
  }
  .credit-line a {
    color: #0f766e;
  }
</style>
