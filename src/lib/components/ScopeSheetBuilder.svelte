<script lang="ts">
  import { getForm, listForms, visibleQuestions } from "@ohqs/schema";

  const NOT_SURE = { en: "Not sure", es: "No estoy seguro" } as const;
  const catalog = listForms();

  let packId = $state("roof.replacement");
  let lang = $state<"en" | "es">("en");
  let answers = $state<Record<string, string>>({});

  let form = $derived(getForm(packId));
  let questions = $derived(visibleQuestions(packId, answers));

  function selectPack(nextPack: string) {
    packId = nextPack;
    answers = {};
  }

  function setAnswer(questionId: string, value: string) {
    answers = { ...answers, [questionId]: value };
  }

  function exportJson() {
    const clean: Record<string, string> = {};
    for (const q of questions) {
      if (answers[q.id]) {
        clean[q.id] = answers[q.id];
      }
    }
    const payload = {
      schema_version: form.schema_version,
      pack_id: form.pack_id,
      pack_version: form.pack_version,
      language: lang,
      answers: clean,
    };
    const blob = new Blob([JSON.stringify(payload, null, 2)], {
      type: "application/json",
    });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `${form.pack_id}-scope.json`;
    a.click();
    URL.revokeObjectURL(url);
  }
</script>

<section class="card">
  <div
    style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:0.75rem;"
  >
    <div>
      <h2 style="margin:0 0 0.2rem;">Structured Project Scope Sheet (OHQS v1)</h2>
      <p class="muted" style="margin:0;">
        {lang === "en"
          ? "Answers stay local in your browser until you print or download JSON."
          : "Sus respuestas permanecen en su navegador hasta imprimir o descargar JSON."}
      </p>
    </div>
    <div class="row no-print" style="margin-top:0;">
      <button
        type="button"
        class={`btn ${lang === "en" ? "active" : ""}`}
        onclick={() => (lang = "en")}
      >
        English
      </button>
      <button
        type="button"
        class={`btn ${lang === "es" ? "active" : ""}`}
        onclick={() => (lang = "es")}
      >
        Español
      </button>
    </div>
  </div>

  <div class="no-print" style="margin-top:0.9rem;">
    <select
      aria-label="Project scope pack"
      class="select"
      value={packId}
      onchange={(e) => selectPack((e.currentTarget as HTMLSelectElement).value)}
    >
      {#each catalog as item (item.pack_id)}
        <option value={item.pack_id}>
          {item.pack_id} ({item.job_mode})
        </option>
      {/each}
    </select>
  </div>

  <div style="margin-top:0.75rem;">
    {#each questions as q (q.id)}
      <div class="q-box">
        <div class="muted">{q.label[lang]}</div>
        <p style="font-weight:600;margin:0.3rem 0;">{q.ask[lang]}</p>

        {#if q.answer.type === "choice"}
          <div class="row">
            {#each q.answer.options as opt (opt.en)}
              <button
                type="button"
                class={`btn ${(answers[q.id] ?? "") === opt[lang] ? "active" : ""}`}
                onclick={() => setAnswer(q.id, opt[lang])}
              >
                {opt[lang]}
              </button>
            {/each}
            <button
              type="button"
              class={`btn ${(answers[q.id] ?? "") === NOT_SURE[lang] ? "active" : ""}`}
              onclick={() => setAnswer(q.id, NOT_SURE[lang])}
            >
              {NOT_SURE[lang]}
            </button>
          </div>
        {:else}
          <div class="row">
            <input
              class="input"
              type="text"
              value={answers[q.id] ?? ""}
              oninput={(e) =>
                setAnswer(q.id, (e.currentTarget as HTMLInputElement).value)}
              placeholder={lang === "en" ? "Enter details" : "Ingrese detalles"}
            />
            <button
              type="button"
              class={`btn ${(answers[q.id] ?? "") === NOT_SURE[lang] ? "active" : ""}`}
              onclick={() => setAnswer(q.id, NOT_SURE[lang])}
            >
              {NOT_SURE[lang]}
            </button>
          </div>
        {/if}
      </div>
    {/each}
  </div>

  <div class="row no-print" style="margin-top:1.2rem;">
    <button type="button" class="btn active" onclick={() => window.print()}>
      {lang === "en" ? "Print Scope Sheet" : "Imprimir Hoja"}
    </button>
    <button type="button" class="btn" onclick={exportJson}>
      {lang === "en" ? "Download JSON" : "Descargar JSON"}
    </button>
  </div>
</section>
