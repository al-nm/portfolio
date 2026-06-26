<template>
  <section id="sobre" class="section">
    <div class="container">
      <div class="sobre-grid">
        <!-- Left: text -->
        <div class="sobre-text" ref="sobreText">
          <p class="section-label">01 — Sobre mí</p>
          <h2 class="sobre-heading">
            Matemática de formación.<br>
            <em>Científica de datos</em> por vocación.
          </h2>
          <p class="sobre-para">
            Soy Ana Luisa Nieto Méndez — analista y científica de datos con Doctorado en Ciencias Matemáticas
            por la BUAP. Mi tesis doctoral aplicó <strong>control óptimo</strong> a modelos epidemiológicos
            reales en Python, lo que me formó con un rigor analítico poco común en el mundo de los datos.
          </p>
          <p class="sobre-para">
            Con más de 2 años de experiencia en entornos productivos, he diseñado pipelines ETL,
            construido dashboards estratégicos y participado en migraciones cloud en AWS y GCP.
            Combino pensamiento matemático formal con herramientas modernas de data science.
          </p>
          <p class="sobre-para">
            Busco roles donde los datos sean el idioma y los resultados, el objetivo.
          </p>

          <div class="sobre-tags">
            <span class="tag accent">Python</span>
            <span class="tag accent">SQL</span>
            <span class="tag accent">Power BI</span>
            <span class="tag">AWS</span>
            <span class="tag">GCP</span>
            <span class="tag">ETL</span>
            <span class="tag">Looker Studio</span>
            <span class="tag">Control Óptimo</span>
            <span class="tag">Estadística</span>
          </div>
        </div>

        <!-- Right: timeline + photo placeholder -->
        <div class="sobre-right" ref="sobreRight">
          <div class="photo-card">
            <div class="photo-placeholder">
              <span class="photo-initials">ALN</span>
              <p class="photo-hint">Reemplaza con<br>tu foto de perfil</p>
            </div>
            <div class="photo-accent"></div>
          </div>

          <div class="mini-timeline">
            <div class="mt-item" v-for="item in timeline" :key="item.year">
              <div class="mt-year">{{ item.year }}</div>
              <div class="mt-content">
                <div class="mt-title">{{ item.title }}</div>
                <div class="mt-org">{{ item.org }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

const sobreText = ref<HTMLElement | null>(null)
const sobreRight = ref<HTMLElement | null>(null)

const timeline = [
  { year: '2025–26', title: 'Analista de Datos', org: 'Bautista Abogados' },
  { year: '2024–25', title: 'Programador TI / Analista', org: 'Tamariz' },
  { year: '2021–23', title: 'Doctorado · Matemáticas', org: 'FCFM-BUAP' },
  { year: '2019–21', title: 'Maestría · Matemáticas', org: 'FCFM-BUAP' },
  { year: '2015–19', title: 'Licenciatura · Mat. Aplicadas', org: 'FCFM-BUAP' },
]

onMounted(() => {
  gsap.from(sobreText.value, {
    x: -40, opacity: 0, duration: 0.9, ease: 'power3.out',
    scrollTrigger: { trigger: sobreText.value, start: 'top 80%' }
  })
  gsap.from(sobreRight.value, {
    x: 40, opacity: 0, duration: 0.9, ease: 'power3.out', delay: 0.1,
    scrollTrigger: { trigger: sobreRight.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.sobre-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: start;
}

.sobre-heading {
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 3vw, 2.6rem);
  line-height: 1.2;
  margin-bottom: 1.5rem;
  letter-spacing: -0.02em;
}
.sobre-heading em { color: var(--red); font-style: italic; }

.sobre-para {
  color: var(--cream2);
  font-size: 0.92rem;
  line-height: 1.85;
  margin-bottom: 1rem;
}
.sobre-para strong { color: var(--cream); }

.sobre-tags { margin-top: 1.5rem; }

/* Photo card */
.sobre-right { display: flex; flex-direction: column; gap: 2rem; }

.photo-card {
  position: relative;
  align-self: flex-start;
}
.photo-placeholder {
  width: 100%;
  aspect-ratio: 3/4;
  max-width: 280px;
  background: var(--bg3);
  border: 1px solid var(--border2);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  position: relative;
  overflow: hidden;
}
.photo-placeholder::before {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    45deg,
    transparent,
    transparent 20px,
    rgba(240,230,211,0.015) 20px,
    rgba(240,230,211,0.015) 21px
  );
}
.photo-initials {
  font-family: var(--font-display);
  font-size: 3.5rem;
  color: var(--red);
  opacity: 0.3;
}
.photo-hint {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--cream2);
  opacity: 0.35;
  text-align: center;
  line-height: 1.6;
  letter-spacing: 0.05em;
}
.photo-accent {
  position: absolute;
  bottom: -8px;
  right: -8px;
  width: 60px;
  height: 60px;
  border-right: 2px solid var(--red);
  border-bottom: 2px solid var(--red);
  pointer-events: none;
}

/* Mini timeline */
.mini-timeline { display: flex; flex-direction: column; gap: 0.2rem; }
.mt-item {
  display: flex;
  gap: 1rem;
  padding: 0.7rem 0;
  border-bottom: 1px solid var(--border);
  align-items: flex-start;
}
.mt-item:last-child { border-bottom: none; }
.mt-year {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--red);
  white-space: nowrap;
  padding-top: 2px;
  min-width: 64px;
}
.mt-title {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--cream);
  margin-bottom: 0.1rem;
}
.mt-org {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--cream2);
  opacity: 0.6;
}

@media (max-width: 900px) {
  .sobre-grid { grid-template-columns: 1fr; gap: 3rem; }
  .photo-placeholder { max-width: 200px; }
}
</style>
