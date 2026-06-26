<template>
  <section id="habilidades" class="section" style="background: var(--bg2);">
    <div class="container">
      <p class="section-label">02 — Habilidades</p>
      <h2 class="skills-heading" ref="heading">
        El stack que convierte<br><em>preguntas en respuestas.</em>
      </h2>

      <div class="skills-grid" ref="grid">
        <div class="skill-category card" v-for="cat in skillCategories" :key="cat.name">
          <div class="cat-header">
            <span class="cat-icon">{{ cat.icon }}</span>
            <span class="cat-name">{{ cat.name }}</span>
          </div>
          <div class="skills-list">
            <div class="skill-item" v-for="s in cat.skills" :key="s.name">
              <div class="skill-row-top">
                <span class="skill-name">{{ s.name }}</span>
                <span class="skill-pct">{{ s.level }}%</span>
              </div>
              <div class="skill-track">
                <div class="skill-fill" :data-level="s.level" :style="{ width: animated ? s.level + '%' : '0%' }"></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="soft-skills-row" ref="softRow">
        <p class="section-label" style="margin-bottom:1.2rem; border-top:1px solid var(--border); padding-top:2rem;">Competencias blandas</p>
        <div class="soft-tags">
          <span class="soft-tag" v-for="s in softSkills" :key="s">{{ s }}</span>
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

const heading = ref<HTMLElement | null>(null)
const grid = ref<HTMLElement | null>(null)
const animated = ref(false)

const skillCategories = [
  {
    icon: '⟨/⟩',
    name: 'Lenguajes & Consultas',
    skills: [
      { name: 'Python', level: 90 },
      { name: 'SQL (SQL Server · MySQL)', level: 88 },
      { name: 'R', level: 75 },
      { name: 'SPSS', level: 65 },
    ]
  },
  {
    icon: '▦',
    name: 'Visualización & BI',
    skills: [
      { name: 'Power BI', level: 85 },
      { name: 'Excel (Dashboards)', level: 88 },
      { name: 'Looker Studio', level: 78 },
    ]
  },
  {
    icon: '☁',
    name: 'Cloud & Data Engineering',
    skills: [
      { name: 'AWS (Athena · S3 · DynamoDB)', level: 80 },
      { name: 'GCP', level: 72 },
      { name: 'ETL Pipelines', level: 85 },
    ]
  },
  {
    icon: '∑',
    name: 'Matemáticas & Modelado',
    skills: [
      { name: 'Estadística Aplicada', level: 92 },
      { name: 'Control Óptimo', level: 85 },
      { name: 'Regresión & Clasificación', level: 80 },
    ]
  },
]

const softSkills = [
  'Pensamiento analítico', 'Autodidacta', 'Trabajo bajo presión',
  'Storytelling con datos', 'Resolución de problemas', 'Atención al detalle',
  'Adaptabilidad técnica', 'Trabajo en equipo', 'Comunicación efectiva',
]

onMounted(() => {
  ScrollTrigger.create({
    trigger: grid.value,
    start: 'top 75%',
    onEnter: () => { animated.value = true }
  })

  gsap.from(heading.value, {
    y: 30, opacity: 0, duration: 0.8,
    scrollTrigger: { trigger: heading.value, start: 'top 80%' }
  })
  gsap.from('.skill-category', {
    y: 30, opacity: 0, duration: 0.7, stagger: 0.1,
    scrollTrigger: { trigger: grid.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.skills-heading {
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 3vw, 2.4rem);
  line-height: 1.2;
  margin-bottom: 3rem;
  letter-spacing: -0.02em;
}
.skills-heading em { color: var(--red); font-style: italic; }

.skills-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.2rem;
  margin-bottom: 3rem;
}

.cat-header {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  margin-bottom: 1.4rem;
  padding-bottom: 0.8rem;
  border-bottom: 1px solid var(--border);
}
.cat-icon {
  font-family: var(--font-mono);
  font-size: 0.9rem;
  color: var(--red);
  opacity: 0.8;
}
.cat-name {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--cream2);
}

.skill-item { margin-bottom: 0.9rem; }
.skill-row-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.35rem;
}
.skill-name {
  font-size: 0.82rem;
  color: var(--cream);
}
.skill-pct {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: var(--red);
}
.skill-track {
  height: 3px;
  background: rgba(240,230,211,0.08);
  border-radius: 2px;
  overflow: hidden;
}
.skill-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--red), var(--red2));
  border-radius: 2px;
  transition: width 1.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.soft-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.soft-tag {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  padding: 0.4rem 1rem;
  border: 1px solid var(--border2);
  border-radius: 100px;
  color: var(--cream2);
  transition: border-color 0.2s, color 0.2s;
}
.soft-tag:hover { border-color: var(--red); color: var(--cream); }

@media (max-width: 768px) {
  .skills-grid { grid-template-columns: 1fr; }
}
</style>
