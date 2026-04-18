<template>
  <section id="contacto" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">contacto</span>
        <div class="line"></div>
      </div>

      <div class="contact-grid">

        <div class="contact-left">
          <h2 class="heading">
            Construyamos algo
            <span class="glow">increíble</span>
          </h2>
          <p class="subtext">
            Disponible para proyectos freelance, colaboraciones
            o simplemente conversar sobre tech y diseño.
          </p>

          <div class="links">
            <a href="mailto:kfincheira@gmail.com" class="clink">
              <div class="clink-icon">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                  <polyline points="22,6 12,13 2,6"/>
                </svg>
              </div>
              kfincheira@gmail.com
            </a>
            <a href="https://github.com/Lindakrystal" target="_blank" rel="noopener" class="clink">
              <div class="clink-icon">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/>
                </svg>
              </div>
              github.com/Lindakrystal
            </a>
            <a href="https://www.linkedin.com/in/kristal-fincheira-5570a92a8" target="_blank" rel="noopener" class="clink">
              <div class="clink-icon">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452z"/>
                </svg>
              </div>
              linkedin.com/in/kristal-fincheira
            </a>
          </div>
        </div>

        <form class="cform" @submit.prevent="handleSubmit">
          <div class="field">
            <label>nombre</label>
            <input v-model="form.name" type="text" placeholder="Tu nombre" required />
          </div>
          <div class="field">
            <label>email</label>
            <input v-model="form.email" type="email" placeholder="tu@email.com" required />
          </div>
          <div class="field">
            <label>mensaje</label>
            <textarea v-model="form.message" rows="4" placeholder="Cuéntame sobre tu proyecto..." required></textarea>
          </div>
          <button type="submit" :disabled="sent">
            <span v-if="!sent">Enviar mensaje</span>
            <span v-else class="ok">✓ ¡Mensaje enviado!</span>
          </button>
        </form>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'

interface ContactForm { name: string; email: string; message: string }

const sent = ref(false)
const form = reactive<ContactForm>({ name: '', email: '', message: '' })

async function handleSubmit(): Promise<void> {
  const res = await fetch('https://formspree.io/f/mlgoqgjd', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form),
  })
  if (res.ok) {
    sent.value = true
    form.name = form.email = form.message = ''
    setTimeout(() => { sent.value = false }, 4000)
  }
}
</script>

<style scoped>
.section {
  padding: 64px 0 80px;
}

.section-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.eyebrow {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 48px;
}

.tag {
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--neon);
  letter-spacing: 0.14em;
  text-transform: uppercase;
  white-space: nowrap;
}

.line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, rgba(0,255,157,0.3), transparent);
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 52px;
  align-items: start;
}

.heading {
  font-family: var(--font-display);
  font-size: clamp(28px, 4vw, 44px);
  font-weight: 800;
  letter-spacing: -0.04em;
  line-height: 1.1;
  margin-bottom: 16px;
  color: var(--txt);
}

.glow {
  color: var(--neon);
  text-shadow: 0 0 30px rgba(0,255,157,0.4);
}

.subtext {
  font-size: 14px;
  color: var(--sub);
  line-height: 1.75;
  margin-bottom: 28px;
  font-weight: 300;
}

.links { display: flex; flex-direction: column; gap: 8px; }

.clink {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: var(--sub);
  font-family: var(--font-mono);
  font-size: 12px;
  padding: 10px 14px;
  border: 1px solid var(--brd);
  border-radius: 8px;
  transition: all 0.15s;
}

.clink:hover {
  border-color: rgba(0,255,157,0.2);
  color: var(--neon);
}

.clink-icon {
  width: 24px;
  height: 24px;
  border-radius: 5px;
  background: var(--bg3);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: var(--sub);
}

.cform {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.field { display: flex; flex-direction: column; gap: 6px; }

label {
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--dim);
  letter-spacing: 0.08em;
  text-transform: lowercase;
}

input, textarea {
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--brd);
  border-radius: 7px;
  padding: 10px 14px;
  color: var(--txt);
  font-size: 13px;
  font-family: var(--font-body);
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
  resize: vertical;
}

input::placeholder, textarea::placeholder { color: var(--dim); }

input:focus, textarea:focus {
  border-color: rgba(0,255,157,0.35);
  box-shadow: 0 0 0 3px rgba(0,255,157,0.05);
}

button {
  background: transparent;
  border: 1px solid var(--neon);
  color: var(--neon);
  border-radius: 7px;
  padding: 12px;
  font-size: 13px;
  font-weight: 500;
  font-family: var(--font-body);
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 0 20px rgba(0,255,157,0.08);
  letter-spacing: 0.02em;
}

button:hover:not(:disabled) {
  background: rgba(0,255,157,0.08);
  box-shadow: 0 0 30px rgba(0,255,157,0.15);
}

button:disabled { opacity: 0.6; cursor: default; }
.ok { color: var(--neon); }

@media (max-width: 640px) {
  .contact-grid { grid-template-columns: 1fr; gap: 32px; }
  .section-inner { padding: 0 24px; }
}
</style>