<template>
  <section id="cv" class="section" style="background: var(--bg2);">
    <div class="container">
      <p class="section-label">04 — Currículum</p>
      <div class="cv-grid" ref="cvGrid">

        <!-- Left: download + info -->
        <div class="cv-left">
          <h2 class="cv-heading">
            Todo lo que necesitas<br>saber, en <em>una página.</em>
          </h2>
          <p class="cv-desc">
            Mi CV condensa más de 2 años de experiencia en datos, 3 grados académicos
            y un stack técnico completo en formato ATS-optimizado.
          </p>

          <a href="/assets/CV_AnaLuisa_Mejorado.pdf" download="CV_AnaLuisa_Nieto_2026.pdf">
            <button class="btn-primary cv-download-btn">↓ Descargar CV (PDF)</button>
          </a>
          <p class="cv-hint">Última actualización: Junio 2026</p>
        </div>

        <!-- Right: CV preview card -->
        <div class="cv-preview">
          <div class="cv-card">
            <div class="cv-card-header">
              <div class="cv-dots">
                <span></span><span></span><span></span>
              </div>
              <span class="cv-filename">CV_AnaLuisa_Nieto_2026.pdf</span>
            </div>
            <div class="cv-card-body">
              <div class="cv-preview-name">Ana Luisa Nieto Méndez</div>
              <div class="cv-preview-role">Analista de Datos · Data Scientist · BI</div>
              <hr class="cv-divider"/>
              <div class="cv-section-preview" v-for="s in cvSections" :key="s.title">
                <div class="csv-section-title">{{ s.title }}</div>
                <div class="csv-section-lines">
                  <div class="cv-line" v-for="(line, i) in s.lines" :key="i"
                       :style="{ width: line + '%' }"></div>
                </div>
              </div>
            </div>
          </div>
        </div>

      </div>

      <!-- Experience highlights -->
      <div class="exp-highlights" ref="highlights">
        <p class="section-label" style="padding-top:3rem; border-top:1px solid var(--border); margin-bottom:1.5rem;">
          Experiencia relevante
        </p>
        <div class="exp-grid">
          <div class="exp-card card" v-for="exp in experience" :key="exp.title">
            <div class="exp-period">{{ exp.period }}</div>
            <div class="exp-title">{{ exp.title }}</div>
            <div class="exp-company">{{ exp.company }}</div>
            <ul class="exp-bullets">
              <li v-for="b in exp.bullets" :key="b">{{ b }}</li>
            </ul>
            <div class="exp-tags">
              <span class="tag" v-for="t in exp.tags" :key="t">{{ t }}</span>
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

const cvGrid = ref<HTMLElement | null>(null)
const highlights = ref<HTMLElement | null>(null)

const cvSections = [
  { title: 'PERFIL PROFESIONAL', lines: [90, 75, 85] },
  { title: 'EXPERIENCIA', lines: [95, 80, 70, 85, 65] },
  { title: 'EDUCACIÓN', lines: [85, 75, 70] },
  { title: 'HABILIDADES', lines: [80, 65, 70, 60] },
]

const experience = [
  {
    period: 'Jul 2025 – Feb 2026',
    title: 'Analista de Datos',
    company: 'Bautista Abogados · Cobranza',
    bullets: [
      'ETL desde Excel, CSV y MySQL con Python (~40% menos tiempo manual)',
      'Dashboards interactivos en Excel para KPIs directivos',
      'Migración de datos hacia GCP y AWS',
    ],
    tags: ['Python', 'ETL', 'GCP', 'AWS', 'Excel'],
  },
  {
    period: 'Jul 2024 – Jun 2025',
    title: 'Programador TI / Analista de Datos',
    company: 'Tamariz',
    bullets: [
      'AWS (Athena, S3, DynamoDB): consultas optimizadas ~35%',
      'Automatización ETL en SQL Server: ~6 hrs semanales ahorradas',
      'Reportes estratégicos en Power BI con análisis de tendencias',
    ],
    tags: ['AWS', 'Power BI', 'SQL Server', 'ETL'],
  },
]

onMounted(() => {
  gsap.from(cvGrid.value, {
    y: 30, opacity: 0, duration: 0.9,
    scrollTrigger: { trigger: cvGrid.value, start: 'top 80%' }
  })
  gsap.from('.exp-card', {
    y: 30, opacity: 0, duration: 0.7, stagger: 0.15,
    scrollTrigger: { trigger: highlights.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.cv-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
  margin-bottom: 2rem;
}

.cv-heading {
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 3vw, 2.4rem);
  line-height: 1.2;
  margin-bottom: 1.2rem;
  letter-spacing: -0.02em;
}
.cv-heading em { color: var(--red); font-style: italic; }

.cv-desc {
  color: var(--cream2);
  font-size: 0.9rem;
  line-height: 1.75;
  margin-bottom: 1.8rem;
}

.cv-download-btn { display: block; width: fit-content; font-size: 0.8rem; padding: 0.85rem 2rem; }

.cv-hint {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--cream2);
  opacity: 0.4;
  margin-top: 0.8rem;
  letter-spacing: 0.06em;
}

/* CV Card preview */
.cv-card {
  background: var(--bg);
  border: 1px solid var(--border2);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0,0,0,0.4);
}
.cv-card-header {
  background: var(--bg3);
  padding: 0.7rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  border-bottom: 1px solid var(--border);
}
.cv-dots { display: flex; gap: 5px; }
.cv-dots span {
  width: 9px; height: 9px;
  border-radius: 50%;
  background: var(--border2);
}
.cv-dots span:first-child { background: #e84545; }
.cv-dots span:nth-child(2) { background: #f0c040; }
.cv-dots span:last-child { background: #40c040; }

.cv-filename {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: var(--cream2);
  opacity: 0.5;
}

.cv-card-body { padding: 1.5rem; }

.cv-preview-name {
  font-family: var(--font-display);
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}
.cv-preview-role {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  color: var(--cream2);
  opacity: 0.6;
  margin-bottom: 0.8rem;
}
.cv-divider {
  border: none;
  border-top: 1px solid var(--border);
  margin: 0.8rem 0;
}

.cv-section-preview { margin-bottom: 0.9rem; }
.csv-section-title {
  font-family: var(--font-mono);
  font-size: 0.55rem;
  letter-spacing: 0.15em;
  color: var(--red);
  margin-bottom: 0.4rem;
  opacity: 0.8;
}
.csv-section-lines { display: flex; flex-direction: column; gap: 5px; }
.cv-line {
  height: 5px;
  background: var(--border2);
  border-radius: 2px;
}

/* Experience */
.exp-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.2rem;
}
.exp-period {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--red);
  margin-bottom: 0.4rem;
}
.exp-title {
  font-family: var(--font-display);
  font-size: 1.05rem;
  margin-bottom: 0.2rem;
}
.exp-company {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: var(--cream2);
  opacity: 0.6;
  margin-bottom: 0.8rem;
}
.exp-bullets {
  padding-left: 1.1rem;
  margin-bottom: 0.9rem;
}
.exp-bullets li {
  font-size: 0.82rem;
  color: var(--cream2);
  line-height: 1.65;
  margin-bottom: 0.3rem;
}

@media (max-width: 900px) {
  .cv-grid { grid-template-columns: 1fr; gap: 3rem; }
  .exp-grid { grid-template-columns: 1fr; }
}
</style>
