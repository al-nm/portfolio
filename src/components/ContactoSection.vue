<template>
  <section id="contacto" class="section">
    <div class="container">
      <p class="section-label">05 — Contacto</p>

      <div class="contact-grid" ref="contactGrid">
        <div class="contact-left">
          <h2 class="contact-heading">
            ¿Tienes una oportunidad<br>o proyecto en mente?
          </h2>
          <p class="contact-sub">
            Estoy disponible para roles en análisis de datos, business intelligence
            o ciencia de datos. También abierta a colaboraciones y proyectos freelance.
          </p>

          <div class="contact-links">
            <a href="mailto:ana-luisa-n@outlook.com" class="contact-link">
              <span class="link-icon">✉</span>
              <div>
                <div class="link-label">Email</div>
                <div class="link-value">ana-luisa-n@outlook.com</div>
              </div>
            </a>
            <a href="https://github.com/al-nm" target="_blank" class="contact-link">
              <span class="link-icon">⌘</span>
              <div>
                <div class="link-label">GitHub</div>
                <div class="link-value">github.com/al-nm</div>
              </div>
            </a>
            <a href="https://www.linkedin.com/in/ana-nieto-8b57b3248/" target="_blank" class="contact-link">
              <span class="link-icon">in</span>
              <div>
                <div class="link-label">LinkedIn</div>
                <div class="link-value">Ana Luisa Nieto Méndez</div>
              </div>
            </a>
            <div class="contact-link non-link">
              <span class="link-icon">◍</span>
              <div>
                <div class="link-label">Ubicación</div>
                <div class="link-value">San Pablo del Monte, Tlaxcala · México</div>
              </div>
            </div>
          </div>

          <div class="availability-badge">
            <span class="avail-dot"></span>
            <span class="avail-text">Disponible · Remoto o Presencial · Tiempo completo</span>
          </div>
        </div>

        <!-- Form -->
        <div class="contact-right">
          <form class="contact-form" @submit.prevent="handleSubmit">
            <div class="form-group">
              <label class="form-label">Nombre</label>
              <input
                v-model="form.name"
                type="text"
                class="form-input"
                placeholder="Tu nombre"
                required
              />
            </div>
            <div class="form-group">
              <label class="form-label">Email</label>
              <input
                v-model="form.email"
                type="email"
                class="form-input"
                placeholder="tu@email.com"
                required
              />
            </div>
            <div class="form-group">
              <label class="form-label">Asunto</label>
              <select v-model="form.subject" class="form-input">
                <option>Oportunidad laboral</option>
                <option>Colaboración en proyecto</option>
                <option>Consultoría de datos</option>
                <option>Otro</option>
              </select>
            </div>
            <div class="form-group">
              <label class="form-label">Mensaje</label>
              <textarea
                v-model="form.message"
                class="form-input form-textarea"
                placeholder="Cuéntame sobre la oportunidad o proyecto..."
                required
              ></textarea>
            </div>
            <button type="submit" class="btn-primary submit-btn" :disabled="submitted">
              {{ submitted ? '✓ Mensaje enviado' : 'Enviar mensaje →' }}
            </button>
            <p class="form-note" v-if="submitted">
              ¡Gracias! Para activar el envío real conecta EmailJS o un backend propio.
            </p>
          </form>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <div class="container footer-inner">
        <span class="footer-name">Ana Luisa Nieto Méndez</span>
        <span class="footer-copy">© 2026 · Construido con Vue 3 + TypeScript + Vite</span>
        <span class="footer-stack">
          <span class="tag" style="font-size:0.55rem;">Vue 3</span>
          <span class="tag" style="font-size:0.55rem;">TypeScript</span>
          <span class="tag" style="font-size:0.55rem;">Vite</span>
          <span class="tag" style="font-size:0.55rem;">GSAP</span>
        </span>
      </div>
    </footer>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

const contactGrid = ref<HTMLElement | null>(null)
const submitted = ref(false)

const form = reactive({
  name: '',
  email: '',
  subject: 'Oportunidad laboral',
  message: '',
})

const handleSubmit = () => {
  // TODO: Connect to EmailJS, Formspree, or your own backend
  // Example with EmailJS:
  // emailjs.send('service_id', 'template_id', form, 'public_key')
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
    form.name = ''
    form.email = ''
    form.message = ''
  }, 5000)
}

onMounted(() => {
  gsap.from(contactGrid.value, {
    y: 30, opacity: 0, duration: 0.9,
    scrollTrigger: { trigger: contactGrid.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: start;
  margin-bottom: 4rem;
}

.contact-heading {
  font-family: var(--font-display);
  font-size: clamp(1.8rem, 3vw, 2.4rem);
  line-height: 1.2;
  margin-bottom: 1.2rem;
  letter-spacing: -0.02em;
}

.contact-sub {
  color: var(--cream2);
  font-size: 0.9rem;
  line-height: 1.75;
  margin-bottom: 2rem;
}

.contact-links { display: flex; flex-direction: column; gap: 0.7rem; margin-bottom: 2rem; }

.contact-link {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.9rem 1rem;
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 8px;
  transition: border-color 0.2s;
}
.contact-link:hover { border-color: var(--border2); }
.non-link { cursor: default; }

.link-icon {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--red);
  width: 24px;
  text-align: center;
  flex-shrink: 0;
}
.link-label {
  font-family: var(--font-mono);
  font-size: 0.58rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--cream2);
  opacity: 0.5;
  margin-bottom: 0.1rem;
}
.link-value {
  font-size: 0.82rem;
  color: var(--cream);
}

.availability-badge {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 0.7rem 1rem;
  border: 1px solid rgba(40,200,100,0.2);
  border-radius: 6px;
  background: rgba(40,200,100,0.05);
}
.avail-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: #40c870;
  flex-shrink: 0;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(64,200,112,0.4); }
  50% { box-shadow: 0 0 0 6px rgba(64,200,112,0); }
}
.avail-text {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: #40c870;
  letter-spacing: 0.05em;
}

/* Form */
.contact-form { display: flex; flex-direction: column; gap: 1.2rem; }
.form-group { display: flex; flex-direction: column; gap: 0.4rem; }
.form-label {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--cream2);
  opacity: 0.6;
}
.form-input {
  background: var(--bg2);
  border: 1px solid var(--border2);
  border-radius: 6px;
  padding: 0.75rem 1rem;
  color: var(--cream);
  font-family: var(--font-body);
  font-size: 0.88rem;
  outline: none;
  transition: border-color 0.2s;
  width: 100%;
  -webkit-appearance: none;
}
.form-input:focus { border-color: var(--red); }
.form-input::placeholder { color: var(--cream2); opacity: 0.3; }
.form-textarea { min-height: 120px; resize: vertical; }
select.form-input { cursor: pointer; }
option { background: var(--bg2); }

.submit-btn { font-size: 0.8rem; padding: 0.85rem; width: 100%; }
.submit-btn:disabled { background: var(--bg3); color: #40c870; cursor: default; transform: none; }

.form-note {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  color: var(--cream2);
  opacity: 0.5;
  line-height: 1.5;
}

/* Footer */
.footer {
  border-top: 1px solid var(--border);
  padding: 2rem 0;
}
.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}
.footer-name {
  font-family: var(--font-display);
  font-size: 0.95rem;
}
.footer-copy {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  color: var(--cream2);
  opacity: 0.4;
  letter-spacing: 0.05em;
}

@media (max-width: 768px) {
  .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
  .footer-inner { flex-direction: column; text-align: center; }
}
</style>
