<template>
  <nav :class="['navbar', { scrolled: isScrolled }]">
    <div class="nav-inner">
      <a href="#hero" class="nav-logo">
        <span class="logo-bracket">[</span>
        ALN
        <span class="logo-bracket">]</span>
      </a>
      <ul class="nav-links">
        <li v-for="item in navItems" :key="item.id">
          <a :href="`#${item.id}`" :class="{ active: activeSection === item.id }">
            <span class="nav-num">{{ item.num }}</span>
            {{ item.label }}
          </a>
        </li>
      </ul>
      <a href="/assets/CV_AnaLuisa_Mejorado.pdf" download class="nav-cv">
        <button class="btn-primary" style="padding:0.5rem 1.2rem; font-size:0.65rem;">↓ CV</button>
      </a>
      <button class="hamburger" @click="menuOpen = !menuOpen" :aria-expanded="menuOpen">
        <span></span><span></span><span></span>
      </button>
    </div>
    <!-- Mobile menu -->
    <div class="mobile-menu" :class="{ open: menuOpen }">
      <a v-for="item in navItems" :key="item.id"
         :href="`#${item.id}`" @click="menuOpen = false">
        {{ item.label }}
      </a>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const activeSection = ref('hero')
const menuOpen = ref(false)

const navItems = [
  { id: 'sobre', label: 'Sobre mí', num: '01' },
  { id: 'habilidades', label: 'Habilidades', num: '02' },
  { id: 'proyectos', label: 'Proyectos', num: '03' },
  { id: 'cv', label: 'CV', num: '04' },
  { id: 'contacto', label: 'Contacto', num: '05' },
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 60

  const sections = ['hero', 'sobre', 'habilidades', 'proyectos', 'cv', 'contacto']
  for (const id of [...sections].reverse()) {
    const el = document.getElementById(id)
    if (el && window.scrollY >= el.offsetTop - 200) {
      activeSection.value = id
      break
    }
  }
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 1.4rem 2rem;
  transition: background 0.3s, padding 0.3s, border-bottom 0.3s;
}
.navbar.scrolled {
  background: rgba(8,8,14,0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  padding: 0.9rem 2rem;
}
.nav-inner {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 2rem;
}
.nav-logo {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: 1rem;
  color: var(--cream);
  letter-spacing: 0.05em;
  white-space: nowrap;
}
.logo-bracket { color: var(--red); }
.nav-links {
  display: flex;
  list-style: none;
  gap: 0.3rem;
  margin-left: auto;
}
.nav-links a {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--cream2);
  padding: 0.4rem 0.8rem;
  border-radius: 4px;
  transition: color 0.2s, background 0.2s;
  letter-spacing: 0.04em;
}
.nav-links a:hover,
.nav-links a.active { color: var(--cream); background: var(--bg3); }
.nav-links a.active { color: var(--red); }
.nav-num { color: var(--red); font-size: 0.58rem; opacity: 0.7; }

.nav-cv { margin-left: 1rem; }

.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  margin-left: auto;
}
.hamburger span {
  display: block;
  width: 22px; height: 2px;
  background: var(--cream);
  border-radius: 1px;
  transition: 0.2s;
}

.mobile-menu {
  display: none;
  flex-direction: column;
  gap: 0.3rem;
  padding: 1rem 2rem;
  background: var(--bg2);
  border-top: 1px solid var(--border);
}
.mobile-menu.open { display: flex; }
.mobile-menu a {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--cream2);
  padding: 0.6rem 0;
  border-bottom: 1px solid var(--border);
}

@media (max-width: 768px) {
  .nav-links, .nav-cv { display: none; }
  .hamburger { display: flex; }
}
</style>
