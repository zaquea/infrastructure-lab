<script setup lang="ts">
import HeroSection from './sections/HeroSection.vue'
import AboutSection from './sections/AboutSection.vue'
import FeaturesSection from './sections/FeaturesSection.vue'
import CallToActionSection from './sections/CallToActionSection.vue'
import FooterSection from './sections/FooterSection.vue'

defineOptions({ name: 'HomePage' })

const props = defineProps<{
  appName: string
  release: string
}>()
</script>

<template>
  <main>
    <HeroSection :app-name="props.appName" :release="props.release" />
    <AboutSection />
    <FeaturesSection />
    <CallToActionSection />
    <FooterSection />
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #17221d;
  background: #f8f8f4;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  scroll-behavior: smooth;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  margin: 0;
}

button,
a {
  font: inherit;
}

a {
  color: inherit;
}

.section-shell {
  width: min(1120px, calc(100% - 48px));
  margin-inline: auto;
}

.eyebrow {
  color: #50715e;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.section-title {
  margin: 14px 0 16px;
  font-family: 'Manrope', sans-serif;
  font-size: clamp(2rem, 4vw, 3.25rem);
  line-height: 1.12;
  letter-spacing: -0.045em;
}

.section-copy {
  max-width: 620px;
  color: #647069;
  font-size: 1.05rem;
  line-height: 1.75;
}

@media (max-width: 600px) {
  .section-shell {
    width: min(100% - 36px, 1120px);
  }
}
</style>
