<script setup>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import AppHero from './components/AppHero.vue'
import SimpleWordsSection from './components/SimpleWordsSection.vue'
</script>

<template>
  <div class="flex min-h-screen flex-col bg-white text-slate-950">
    <AppHeader />
    <main class="flex-1">
      <AppHero />
      <SimpleWordsSection />
    </main>
    <AppFooter />
  </div>
</template>
