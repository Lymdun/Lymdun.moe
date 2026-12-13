<script setup>
const props = defineProps({
  product: { type: String, default: 'AstolfoBot' },
  title: { type: String, required: true },
  updated: { type: String, required: true },
  sections: { type: Array, required: true },
})
const number = (id) => String(props.sections.findIndex((s) => s.id === id) + 1).padStart(2, '0')
</script>

<template>
  <main id="main" class="legal page-width">
    <header class="legal-head">
      <p class="mono legal-eyebrow"><span class="legal-mark" aria-hidden="true"></span> {{ product }} / Legal</p>
      <h1>{{ title }}</h1>
      <p class="mono legal-updated">Last updated: {{ updated }}</p>
    </header>

    <div class="legal-layout">
      <nav class="legal-contents" :aria-label="`${title} sections`">
        <p class="mono">Contents</p>
        <ol>
          <li v-for="s in sections" :key="s.id"><a :href="`#${s.id}`"><span class="mono">{{ number(s.id) }}</span> {{ s.title }}</a></li>
        </ol>
      </nav>

      <article class="legal-body">
        <slot :number="number" />
      </article>
    </div>
  </main>
</template>

<style>
.legal { padding-block: 72px 120px; }
.legal-head { padding-bottom: 36px; border-bottom: 1px solid var(--line); }
.legal-eyebrow { display: flex; align-items: center; gap: 10px; color: var(--accent); }
.legal-mark { width: 9px; height: 9px; background: var(--accent); }
.legal h1 { font-family: var(--display); font-weight: 400; font-size: clamp(36px, 6vw, 76px); line-height: 1.15; letter-spacing: -.05em; margin: 18px 0 22px; }
.legal-updated { color: var(--muted); }

.legal-layout { display: grid; grid-template-columns: minmax(200px, 260px) minmax(0, 760px); gap: clamp(40px, 7vw, 120px); padding-top: 48px; }
.legal-contents { position: sticky; top: 30px; align-self: start; }
.legal-contents > .mono { color: var(--muted); padding-bottom: 14px; border-bottom: 1px solid var(--line); }
.legal-contents ol { list-style: none; margin: 0; padding: 0; }
.legal-contents li { border-bottom: 1px solid var(--line); }
.legal-contents a { display: flex; align-items: baseline; gap: 14px; min-height: 44px; padding: 12px 0; font-size: 14px; font-weight: 500; transition: color .2s; }
.legal-contents a .mono { color: var(--muted); font-size: 9px; }
.legal-contents a:hover { color: var(--accent); }

.legal-body { font-size: 17px; line-height: 1.7; }
.legal-body p + p, .legal-body ul + p, .legal-body p + ul { margin-top: 16px; }
.legal-body .lead { font-size: 20px; line-height: 1.6; }
.legal-body section { margin-top: 56px; padding-top: 28px; border-top: 1px solid var(--line); }
.legal-body h2 { display: flex; align-items: baseline; gap: 16px; font-family: var(--display); font-weight: 400; font-size: clamp(20px, 2.2vw, 26px); line-height: 1.35; letter-spacing: -.04em; margin-bottom: 20px; }
.legal-body h2 .mono { color: var(--accent); font-size: 11px; letter-spacing: .09em; }
.legal-body h3 { font-size: 18px; font-weight: 600; margin: 30px 0 10px; }
.legal-body h2 + h3 { margin-top: 0; }
.legal-body ul { margin: 0; padding-left: 22px; }
.legal-body li + li { margin-top: 8px; }
.legal-body li::marker { color: var(--accent); }
.legal-body strong { font-weight: 600; }
.legal-body code { font-family: var(--mono); font-size: .82em; padding: 1px 5px; background: #dfddd2; }
.legal-body a { text-decoration: underline; text-decoration-color: var(--accent); text-underline-offset: 3px; transition: color .2s; }
.legal-body a:hover { color: var(--accent); }

@media (max-width: 900px) {
  .legal { padding-block: 48px 90px; }
  .legal-layout { grid-template-columns: minmax(0, 1fr); gap: 40px; padding-top: 36px; }
  .legal-contents { position: static; }
}
@media (max-width: 560px) {
  .legal-body { font-size: 16px; }
  .legal-body .lead { font-size: 18px; }
  .legal-body section { margin-top: 44px; }
}
</style>
