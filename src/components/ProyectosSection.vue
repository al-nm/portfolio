<template>
  <section id="proyectos" class="section">
    <div class="container">
      <p class="section-label">03 — Proyectos</p>
      <h2 class="proj-heading" ref="heading">
        Análisis que cuentan<br><em>historias con números.</em>
      </h2>

      <!-- Filter tabs -->
      <div class="filter-tabs" ref="filters">
        <button
          v-for="f in filters"
          :key="f"
          :class="['filter-btn', { active: activeFilter === f }]"
          @click="activeFilter = f"
        >{{ f }}</button>
      </div>

      <div class="projects-grid" ref="grid">
        <div
          class="proj-card"
          v-for="(p, i) in filteredProjects"
          :key="p.title"
          :class="{ featured: p.featured }"
        >
          <div class="proj-num">{{ String(i + 1).padStart(2, '0') }}</div>
          <div class="proj-body">
            <div class="proj-top">
              <span class="proj-category">{{ p.category }}</span>
              <span v-if="p.featured" class="proj-badge">★ Destacado</span>
            </div>
            <h3 class="proj-title">{{ p.title }}</h3>
            <p class="proj-desc">{{ p.desc }}</p>
            <div class="proj-tags">
              <span class="tag" v-for="t in p.tags" :key="t">{{ t }}</span>
            </div>
          </div>
          <div class="proj-footer">
            <a v-if="p.link" :href="p.link" target="_blank" class="proj-link">
              Ver en GitHub →
            </a>
            <span v-else class="proj-internal">Proyecto interno</span>
          </div>
        </div>
      </div>

      <div class="add-project-hint" ref="hint">
        <div class="hint-inner">
          <span class="mono" style="color:var(--cream2); font-size:0.75rem;">
            ¿Tienes más proyectos? Edita <code>ProyectosSection.vue</code> y añade los tuyos.
          </span>
          <a href="https://github.com/al-nm" target="_blank">
            <button class="btn-outline" style="font-size:0.65rem; padding:0.5rem 1.2rem;">Ver GitHub →</button>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

const heading = ref<HTMLElement | null>(null)
const grid = ref<HTMLElement | null>(null)

const activeFilter = ref('Todos')
const filters = ['Todos', 'Académico', 'Profesional', 'Personal']

const projects = [
  {
    title: 'Control de Epidemias — Tesis Doctoral',
    desc: 'Modelado matemático de propagación de enfermedades con retroalimentación de estado óptimo y restricciones. Simulaciones numéricas en Python aplicadas a datos reales.',
    tags: ['Python', 'Control Óptimo', 'SciPy', 'Matplotlib', 'Modelado'],
    category: 'Académico',
    featured: true,
    link: 'https://github.com/al-nm',
  },
  {
    title: 'Pipeline ETL Automatizado',
    desc: 'Diseño y optimización de procesos ETL desde múltiples fuentes (Excel, CSV, MySQL) con validación de integridad, reduciendo procesamiento manual ~40%.',
    tags: ['Python', 'Pandas', 'MySQL', 'ETL', 'GCP'],
    category: 'Profesional',
    featured: false,
    link: null,
  },
  {
    title: 'Dashboard de KPIs de Cobranza',
    desc: 'Dashboards interactivos en Power BI para seguimiento de indicadores de mora y cobranza. Drill-through y alertas automáticas para dirección.',
    tags: ['Power BI', 'SQL Server', 'DAX', 'Excel'],
    category: 'Profesional',
    featured: false,
    link: null,
  },
  {
    title: 'Predicción de Egreso Universitario',
    desc: 'Estimación de probabilidad de egreso en estudiantes de la BUAP mediante regresión logística. Análisis con SPSS y R sobre dataset institucional real.',
    tags: ['R', 'SPSS', 'Regresión Logística', 'Estadística'],
    category: 'Académico',
    featured: false,
    link: 'https://github.com/al-nm',
  },
  {
    title: 'Infraestructura de Datos en AWS',
    desc: 'Administración de datos en AWS (Athena, S3, DynamoDB) en entorno productivo. Optimización de consultas ~35% con particionamiento y ajuste de esquemas.',
    tags: ['AWS', 'Athena', 'S3', 'DynamoDB', 'SQL'],
    category: 'Profesional',
    featured: false,
    link: null,
  },
  {
    title: 'Formas Matriciales de Operadores Lineales',
    desc: 'Investigación de maestría sobre representación matricial de operadores lineales acotados en espacios de Hilbert. Análisis formal y demostraciones originales.',
    tags: ['Álgebra Lineal', 'Análisis Funcional', 'LaTeX'],
    category: 'Académico',
    featured: false,
    link: null,
  },
]

const filteredProjects = computed(() =>
  activeFilter.value === 'Todos'
    ? projects
    : projects.filter(p => p.category === activeFilter.value)
)

onMounted(() => {
  gsap.from(heading.value, {
    y: 30, opacity: 0, duration: 0.8,
    scrollTrigger: { trigger: heading.value, start: 'top 80%' }
  })
  gsap.from('.proj-card', {
    y: 40, opacity: 0, duration: 0.7, stagger: 0.1,
    scrollTrigger: { trigger: grid.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.proj-heading {
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 3vw, 2.4rem);
  line-height: 1.2;
  margin-bottom: 2rem;
  letter-spacing: -0.02em;
}
.proj-heading em { color: var(--red); font-style: italic; }

.filter-tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2.5rem;
  flex-wrap: wrap;
}
.filter-btn {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 0.45rem 1rem;
  background: transparent;
  border: 1px solid var(--border);
  color: var(--cream2);
  border-radius: 4px;
  cursor: pointer;
  transition: 0.2s;
}
.filter-btn:hover { border-color: var(--border2); color: var(--cream); }
.filter-btn.active { background: var(--red); border-color: var(--red); color: var(--bg); font-weight: 700; }

.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.2rem;
  margin-bottom: 2rem;
}

.proj-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  transition: border-color 0.3s, transform 0.3s;
  position: relative;
  overflow: hidden;
}
.proj-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: transparent;
  transition: background 0.3s;
}
.proj-card:hover { border-color: rgba(232,69,69,0.3); transform: translateY(-4px); }
.proj-card:hover::before { background: var(--red); }
.proj-card.featured { border-color: rgba(232,69,69,0.25); }
.proj-card.featured::before { background: var(--red); }

.proj-num {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  color: var(--red);
  opacity: 0.5;
}

.proj-body { flex: 1; }

.proj-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.6rem;
}
.proj-category {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--cream2);
  opacity: 0.6;
}
.proj-badge {
  font-family: var(--font-mono);
  font-size: 0.58rem;
  color: var(--red);
  letter-spacing: 0.05em;
}

.proj-title {
  font-family: var(--font-display);
  font-size: 1rem;
  line-height: 1.3;
  margin-bottom: 0.6rem;
  color: var(--cream);
}

.proj-desc {
  font-size: 0.82rem;
  color: var(--cream2);
  line-height: 1.65;
  margin-bottom: 0.9rem;
}

.proj-tags { display: flex; flex-wrap: wrap; }

.proj-footer {
  padding-top: 0.8rem;
  border-top: 1px solid var(--border);
}
.proj-link {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--red);
  letter-spacing: 0.05em;
  transition: opacity 0.2s;
}
.proj-link:hover { opacity: 0.7; }
.proj-internal {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: var(--cream2);
  opacity: 0.35;
}

.add-project-hint {
  border: 1px dashed var(--border2);
  border-radius: 8px;
  padding: 1.2rem 1.8rem;
}
.hint-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

@media (max-width: 900px) {
  .projects-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 600px) {
  .projects-grid { grid-template-columns: 1fr; }
}
</style>
