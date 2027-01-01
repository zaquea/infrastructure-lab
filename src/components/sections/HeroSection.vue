<script setup lang="ts">
const { appName, release } = defineProps<{
  appName: string
  release: string
}>()
</script>

<template>
  <section id="inicio" class="hero">
    <header class="topbar section-shell">
      <a class="brand" href="#inicio" aria-label="Página inicial">sua<span>marca</span></a>
      <nav aria-label="Navegação principal">
        <a href="#sobre">Sobre</a>
        <a href="#beneficios">Benefícios</a>
        <a class="nav-cta" href="#contato">Vamos conversar <span aria-hidden="true">↗</span></a>
      </nav>
    </header>

    <div class="hero-content section-shell">
      <div class="hero-copy">
        <p class="eyebrow">Laboratório de infraestrutura</p>
        <h1>{{ appName }}</h1>
        <p class="build-info">Build: {{ release }}</p>
        <p class="lead">
          Apresente aqui o que sua marca faz e por que isso importa. Uma mensagem clara ajuda as
          pessoas certas a dar o próximo passo.
        </p>
        <a class="primary-button" href="#contato">Conheça nosso trabalho <span aria-hidden="true">→</span></a>
      </div>
      <div class="hero-art" aria-label="Ilustração abstrata em tons naturais" role="img">
        <div class="art-sun"></div>
        <div class="art-shape art-shape-one"></div>
        <div class="art-shape art-shape-two"></div>
        <div class="art-card"><span>✳</span><p>Ideias simples.<br />Impacto real.</p></div>
      </div>
    </div>
    <a class="scroll-link section-shell" href="#sobre">Role para conhecer <span aria-hidden="true">↓</span></a>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  min-height: 720px;
  background: #eff2e9;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 88px;
}

.brand {
  font-family: 'Manrope', sans-serif;
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: -0.06em;
  text-decoration: none;
}

.brand span { color: #718c5c; }

nav { display: flex; align-items: center; gap: 34px; }
nav a { color: #4d5b51; font-size: 0.9rem; text-decoration: none; }
nav .nav-cta { padding: 11px 16px; border: 1px solid #bdc9b6; border-radius: 999px; color: #26382c; }
nav .nav-cta span { padding-left: 8px; }

.hero-content { display: grid; grid-template-columns: 1fr 0.9fr; align-items: center; gap: 50px; padding-block: 74px 70px; }
.hero-copy { position: relative; z-index: 1; }
h1 { margin: 18px 0 22px; font-family: 'Manrope', sans-serif; font-size: clamp(3.4rem, 7vw, 6.25rem); line-height: 0.99; letter-spacing: -0.075em; }
h1 span { color: #718c5c; }
.build-info { margin: -10px 0 22px; color: #78847b; font-size: 0.82rem; }
.lead { max-width: 470px; margin: 0 0 30px; color: #647069; font-size: 1.08rem; line-height: 1.75; }
.primary-button { display: inline-flex; align-items: center; gap: 22px; padding: 15px 20px; border-radius: 999px; background: #263d30; color: white; font-size: 0.92rem; font-weight: 600; text-decoration: none; }
.hero-art { position: relative; min-height: 450px; overflow: hidden; border-radius: 48% 48% 32px 32px; background: #dbe4d2; }
.art-sun { position: absolute; top: 48px; right: 54px; width: 132px; aspect-ratio: 1; border-radius: 50%; background: #f2cb82; }
.art-shape { position: absolute; bottom: -60px; width: 75%; height: 78%; border-radius: 50% 50% 0 0; }
.art-shape-one { left: -10%; transform: rotate(-18deg); background: #78936e; }
.art-shape-two { right: -14%; bottom: -100px; transform: rotate(18deg); background: #a9b99a; }
.art-card { position: absolute; right: 24px; bottom: 24px; display: flex; align-items: center; gap: 12px; padding: 15px 20px; border: 1px solid #ffffff9c; border-radius: 18px; background: #f8f8f4dd; backdrop-filter: blur(8px); }
.art-card span { color: #718c5c; font-size: 1.7rem; }
.art-card p { margin: 0; font-size: 0.86rem; font-weight: 600; line-height: 1.4; }
.scroll-link { display: flex; align-items: center; justify-content: space-between; padding-bottom: 25px; color: #78847b; font-size: 0.8rem; text-decoration: none; }
.scroll-link span { font-size: 1.15rem; }

@media (max-width: 760px) {
  .hero { min-height: auto; }
  nav { gap: 14px; }
  nav a { font-size: 0.8rem; }
  nav a:first-child, nav a:nth-child(2) { display: none; }
  .hero-content { grid-template-columns: 1fr; gap: 40px; padding-block: 55px 36px; }
  h1 { font-size: clamp(3.5rem, 17vw, 5rem); }
  .hero-art { min-height: 330px; }
}
</style>
