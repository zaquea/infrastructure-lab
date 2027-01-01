<template>
  <footer class="footer section-shell">
    <a class="brand" href="#inicio">sua<span>marca</span></a>
    <p>© {{ new Date().getFullYear() }} Sua Marca. Feito com cuidado.</p>
    <a href="#inicio" class="back-to-top">Voltar ao topo ↑</a>
  </footer>
</template>

<style scoped>
.footer { display: flex; align-items: center; justify-content: space-between; gap: 20px; padding-block: 25px 35px; border-top: 1px solid #e2e6df; }
.brand { font-family: 'Manrope', sans-serif; font-size: 1.1rem; font-weight: 800; letter-spacing: -0.06em; text-decoration: none; }
.brand span { color: #718c5c; }
.footer p, .back-to-top { margin: 0; color: #758078; font-size: 0.78rem; text-decoration: none; }
@media (max-width: 650px) { .footer { flex-wrap: wrap; } .footer p { order: 3; width: 100%; } }
</style>
