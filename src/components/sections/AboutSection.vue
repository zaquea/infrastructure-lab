<template>
  <section id="sobre" class="about section-shell">
    <div>
      <p class="eyebrow">Sobre a marca</p>
      <h2 class="section-title">Um bom começo<br />muda tudo.</h2>
    </div>
    <div class="about-copy">
      <p class="section-copy">
        Conte um pouco da sua história, da sua equipe ou do propósito do seu negócio. Este espaço
        ajuda visitantes a entenderem quem está por trás da marca e o que torna seu trabalho especial.
      </p>
      <a href="#beneficios">Saiba mais <span aria-hidden="true">→</span></a>
    </div>
  </section>
</template>

<style scoped>
.about { display: grid; grid-template-columns: 0.85fr 1fr; gap: 90px; align-items: start; padding-block: 120px; }
.about-copy { padding-top: 21px; }
.about-copy .section-copy { margin: 0 0 22px; }
.about-copy a { color: #385743; font-size: 0.92rem; font-weight: 700; text-decoration: none; }
.about-copy a span { padding-left: 8px; }
@media (max-width: 700px) { .about { grid-template-columns: 1fr; gap: 8px; padding-block: 78px; } }
</style>
