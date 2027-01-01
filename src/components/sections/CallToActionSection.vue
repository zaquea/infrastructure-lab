<template>
  <section id="contato" class="cta section-shell">
    <div class="cta-mark" aria-hidden="true">✳</div>
    <p class="eyebrow">Vamos conversar</p>
    <h2>Seu próximo capítulo<br />começa com uma conversa.</h2>
    <p class="cta-copy">Conte o que você está planejando. Vai ser um prazer conhecer sua ideia.</p>
    <a href="mailto:ola@suaempresa.com" class="cta-button">Entre em contato <span aria-hidden="true">↗</span></a>
  </section>
</template>

<style scoped>
.cta { position: relative; overflow: hidden; margin-block: 100px; padding: 76px 30px; border-radius: 28px; background: #294332; color: #f8f8f4; text-align: center; }
.cta-mark { position: absolute; top: 10px; right: 8%; color: #ffffff0b; font-size: 17rem; line-height: 1; }
.cta .eyebrow { color: #b9c9ad; }
h2 { position: relative; margin: 17px 0; font-family: 'Manrope', sans-serif; font-size: clamp(2rem, 5vw, 3.6rem); line-height: 1.12; letter-spacing: -0.055em; }
.cta-copy { position: relative; max-width: 470px; margin: 0 auto 26px; color: #c7d1c5; line-height: 1.7; }
.cta-button { position: relative; display: inline-flex; gap: 18px; align-items: center; padding: 14px 19px; border-radius: 999px; background: #e7eddf; color: #263d30; font-size: 0.9rem; font-weight: 700; text-decoration: none; }
@media (max-width: 600px) { .cta { margin-block: 65px; padding: 58px 22px; } }
</style>
