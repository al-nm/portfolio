<template>
  <section id="hero" class="hero-section">
    <canvas ref="canvasRef" class="hero-canvas"></canvas>

    <div class="hero-content container">
      <div class="hero-eyebrow">
        <span class="dot"></span>
        <span class="mono">Disponible para nuevas oportunidades</span>
      </div>

      <h1 class="hero-title">
        <span class="line line-1" ref="line1">Transformo</span>
        <span class="line line-2" ref="line2">
          datos en
          <em>decisiones</em>
        </span>
        <span class="line line-3" ref="line3">con matemáticas.</span>
      </h1>

      <p class="hero-sub" ref="heroPara">
        Doctora en Matemáticas · Analista de Datos · Científica de Datos<br>
        <span class="mono-small">Python · SQL · Power BI · AWS · GCP</span>
      </p>

      <div class="hero-actions" ref="heroActions">
        <a href="#proyectos"><button class="btn-primary">Ver proyectos →</button></a>
        <a href="#contacto"><button class="btn-outline">Hablemos</button></a>
      </div>

      <div class="hero-stats" ref="heroStats">
        <div class="stat" v-for="s in stats" :key="s.label">
          <span class="stat-num">{{ s.value }}</span>
          <span class="stat-label">{{ s.label }}</span>
        </div>
      </div>
    </div>

    <div class="hero-scroll-hint">
      <span class="mono" style="font-size:0.6rem; letter-spacing:0.15em; color:var(--cream2); opacity:0.5;">SCROLL</span>
      <div class="scroll-line"></div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'

const canvasRef = ref<HTMLCanvasElement | null>(null)
const line1 = ref<HTMLElement | null>(null)
const line2 = ref<HTMLElement | null>(null)
const line3 = ref<HTMLElement | null>(null)
const heroPara = ref<HTMLElement | null>(null)
const heroActions = ref<HTMLElement | null>(null)
const heroStats = ref<HTMLElement | null>(null)

const stats = [
  { value: '2+', label: 'Años de experiencia' },
  { value: 'Dr.', label: 'Ciencias Matemáticas' },
  { value: '3', label: 'Grados académicos' },
  { value: '∞', label: 'Curiosidad analítica' },
]

// Canvas particles
interface Particle {
  x: number; y: number
  vx: number; vy: number
  symbol: string
  opacity: number
  size: number
  rotation: number
  rotSpeed: number
}

const symbols = ['∑', '∂', '∫', '∇', 'σ', 'μ', 'π', 'λ', 'φ', 'Δ', '∞', 'θ', 'α', 'β', '∈', '≈', '≠', 'χ²', 'ρ']
let particles: Particle[] = []
let animFrame: number
let ctx: CanvasRenderingContext2D | null = null

const initCanvas = () => {
  const canvas = canvasRef.value
  if (!canvas) return
  ctx = canvas.getContext('2d')
  resize()
  createParticles()
  animate()
}

const resize = () => {
  const canvas = canvasRef.value
  if (!canvas) return
  canvas.width = window.innerWidth
  canvas.height = window.innerHeight
}

const createParticles = () => {
  const canvas = canvasRef.value
  if (!canvas) return
  particles = Array.from({ length: 38 }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    vx: (Math.random() - 0.5) * 0.25,
    vy: (Math.random() - 0.5) * 0.2 - 0.05,
    symbol: symbols[Math.floor(Math.random() * symbols.length)],
    opacity: Math.random() * 0.18 + 0.04,
    size: Math.random() * 14 + 10,
    rotation: Math.random() * Math.PI * 2,
    rotSpeed: (Math.random() - 0.5) * 0.008,
  }))
}

const animate = () => {
  const canvas = canvasRef.value
  if (!canvas || !ctx) return
  ctx.clearRect(0, 0, canvas.width, canvas.height)

  for (const p of particles) {
    ctx.save()
    ctx.translate(p.x, p.y)
    ctx.rotate(p.rotation)
    ctx.font = `${p.size}px 'IBM Plex Mono', monospace`
    ctx.fillStyle = `rgba(232, 69, 69, ${p.opacity})`
    ctx.fillText(p.symbol, 0, 0)
    ctx.restore()

    p.x += p.vx
    p.y += p.vy
    p.rotation += p.rotSpeed

    if (p.x < -40) p.x = canvas.width + 40
    if (p.x > canvas.width + 40) p.x = -40
    if (p.y < -40) p.y = canvas.height + 40
    if (p.y > canvas.height + 40) p.y = -40
  }

  animFrame = requestAnimationFrame(animate)
}

onMounted(() => {
  initCanvas()
  window.addEventListener('resize', () => { resize(); createParticles() })

  // GSAP entrance
  const tl = gsap.timeline({ delay: 0.2 })
  tl.from([line1.value, line2.value, line3.value], {
    y: 60, opacity: 0, duration: 0.9, stagger: 0.15, ease: 'power3.out'
  })
  .from(heroPara.value, { y: 20, opacity: 0, duration: 0.6, ease: 'power2.out' }, '-=0.4')
  .from(heroActions.value, { y: 20, opacity: 0, duration: 0.6, ease: 'power2.out' }, '-=0.3')
  .from(heroStats.value, { y: 20, opacity: 0, duration: 0.6, ease: 'power2.out' }, '-=0.2')
})

onUnmounted(() => {
  cancelAnimationFrame(animFrame)
  window.removeEventListener('resize', resize)
})
</script>

<style scoped>
.hero-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
}

.hero-canvas {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

/* Subtle radial glow */
.hero-section::before {
  content: '';
  position: absolute;
  top: -20%;
  right: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(232,69,69,0.06) 0%, transparent 70%);
  pointer-events: none;
}

.hero-content {
  position: relative;
  z-index: 2;
  padding-top: 8rem;
}

.hero-eyebrow {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  margin-bottom: 1.5rem;
  opacity: 0;
  animation: fadeIn 0.8s 0.1s forwards;
}
@keyframes fadeIn { to { opacity: 1; } }

.dot {
  width: 7px; height: 7px;
  border-radius: 50%;
  background: var(--red);
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.85); }
}

.mono { font-family: var(--font-mono); font-size: 0.72rem; color: var(--cream2); letter-spacing: 0.08em; }

.hero-title {
  font-family: var(--font-display);
  font-size: clamp(3rem, 8vw, 6.5rem);
  line-height: 1.05;
  letter-spacing: -0.02em;
  margin-bottom: 1.8rem;
  display: flex;
  flex-direction: column;
}
.line { display: block; overflow: hidden; }
.hero-title em {
  font-style: italic;
  color: var(--red);
}

.hero-sub {
  font-size: 0.95rem;
  color: var(--cream2);
  line-height: 1.9;
  margin-bottom: 2.2rem;
  max-width: 480px;
}
.mono-small {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--cream2);
  opacity: 0.7;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  margin-bottom: 4rem;
  flex-wrap: wrap;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  padding-top: 2rem;
  border-top: 1px solid var(--border);
  max-width: 600px;
}
.stat { display: flex; flex-direction: column; gap: 0.2rem; }
.stat-num {
  font-family: var(--font-display);
  font-size: 2rem;
  color: var(--cream);
  line-height: 1;
}
.stat-label {
  font-family: var(--font-mono);
  font-size: 0.58rem;
  color: var(--cream2);
  letter-spacing: 0.08em;
  opacity: 0.6;
  text-transform: uppercase;
}

.hero-scroll-hint {
  position: absolute;
  bottom: 2.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  z-index: 2;
}
.scroll-line {
  width: 1px;
  height: 40px;
  background: linear-gradient(to bottom, var(--cream2), transparent);
  animation: scrollDown 1.8s ease-in-out infinite;
}
@keyframes scrollDown {
  0% { transform: scaleY(0); transform-origin: top; }
  50% { transform: scaleY(1); transform-origin: top; }
  51% { transform: scaleY(1); transform-origin: bottom; }
  100% { transform: scaleY(0); transform-origin: bottom; }
}

@media (max-width: 768px) {
  .hero-stats { grid-template-columns: repeat(2, 1fr); max-width: 300px; }
  .hero-title { font-size: clamp(2.5rem, 12vw, 3.5rem); }
}
</style>
