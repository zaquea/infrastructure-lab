<template>
  <section id="beneficios" class="features">
    <div class="section-shell">
      <div class="section-heading">
        <p class="eyebrow">O que você encontra</p>
        <h2 class="section-title">Feito para dar<br />o próximo passo.</h2>
      </div>
      <div class="feature-grid">
        <article class="feature-card">
          <span class="feature-number">01</span>
          <div class="feature-icon" aria-hidden="true">✳</div>
          <h3>Clareza</h3>
          <p>Uma experiência direta, com informação fácil de encontrar e entender.</p>
        </article>
        <article class="feature-card">
          <span class="feature-number">02</span>
          <div class="feature-icon" aria-hidden="true">↗</div>
          <h3>Cuidado</h3>
          <p>Um trabalho pensado nos detalhes e feito para atender pessoas de verdade.</p>
        </article>
        <article class="feature-card">
          <span class="feature-number">03</span>
          <div class="feature-icon" aria-hidden="true">◌</div>
          <h3>Confiança</h3>
          <p>Parceria próxima para transformar boas ideias em resultados consistentes.</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.features { padding-block: 105px 120px; background: #eef1e9; }
.section-heading { max-width: 580px; }
.feature-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; margin-top: 48px; }
.feature-card { position: relative; min-height: 260px; padding: 30px; border: 1px solid #d9e0d4; border-radius: 20px; background: #f8f8f4; }
.feature-number { position: absolute; top: 29px; right: 30px; color: #94a092; font-size: 0.76rem; }
.feature-icon { display: grid; width: 48px; height: 48px; place-items: center; border-radius: 15px; background: #e7ecdf; color: #66815e; font-size: 1.45rem; }
h3 { margin: 32px 0 9px; font-family: 'Manrope', sans-serif; font-size: 1.25rem; letter-spacing: -0.03em; }
.feature-card p { max-width: 270px; margin: 0; color: #68746b; font-size: 0.93rem; line-height: 1.65; }
@media (max-width: 760px) { .features { padding-block: 78px; } .feature-grid { grid-template-columns: 1fr; margin-top: 30px; } .feature-card { min-height: 220px; } }
</style>
