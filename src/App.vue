<script setup lang="ts">
import Home from './components/home.vue'
const appName = "Infra Lab"
const release = import.meta.env.VITE_APP_RELEASE ?? "local"
</script>

<template>
  <Home :app-name="appName" :release="release" />
</template>
