<template>
  <div id="app-root">
    <NavBar />
    <main>
      <HeroSection />
      <SobreSection />
      <HabilidadesSection />
      <ProyectosSection />
      <CVSection />
      <ContactoSection />
    </main>
  </div>
</template>

<script setup lang="ts">
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import SobreSection from './components/SobreSection.vue'
import HabilidadesSection from './components/HabilidadesSection.vue'
import ProyectosSection from './components/ProyectosSection.vue'
import CVSection from './components/CVSection.vue'
import ContactoSection from './components/ContactoSection.vue'
</script>

<style>
#app-root { min-height: 100vh; }
</style>
