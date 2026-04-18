<template>
  <section id="contacto" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">Contacto</span>
        <div class="line"></div>
        <span class="tag-right">05 / 05</span>
      </div>

      <div class="contact-grid">

        <div class="contact-left">
          <h2 class="heading">
            ¿Tienes un proyecto en mente?<br/>
            <span class="glow">Conversemos<em>.</em></span>
          </h2>
          <p class="subtext">
            Estoy disponible para proyectos <strong>freelance</strong> y colaboraciones
            part-time. Respondo mensajes dentro de las próximas 24 horas.
          </p>

          <div class="links">
            <a href="mailto:kfincheira@gmail.com" class="clink">
              <div class="clink-icon">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                  <polyline points="22,6 12,13 2,6"/>
                </svg>
              </div>
              <div class="clink-body">
                <span class="clink-label">Email</span>
                <span class="clink-val">kfincheira@gmail.com</span>
              </div>
            </a>
            <a href="https://github.com/Lindakrystal" target="_blank" rel="noopener" class="clink">
              <div class="clink-icon">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/>
                </svg>
              </div>
              <div class="clink-body">
                <span class="clink-label">GitHub</span>
                <span class="clink-val">github.com/Lindakrystal</span>
              </div>
            </a>
            <a href="https://www.linkedin.com/in/kristal-fincheira-5570a92a8" target="_blank" rel="noopener" class="clink">
              <div class="clink-icon">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452z"/>
                </svg>
              </div>
              <div class="clink-body">
                <span class="clink-label">LinkedIn</span>
                <span class="clink-val">in/kristal-fincheira</span>
              </div>
            </a>
          </div>
        </div>

        <form class="cform" @submit.prevent="handleSubmit">
          <div class="field">
            <label>Nombre</label>
            <input v-model="form.name" type="text" placeholder="¿Cómo te llamas?" required />
          </div>
          <div class="field">
            <label>Email</label>
            <input v-model="form.email" type="email" placeholder="tu@email.com" required />
          </div>
          <div class="field">
            <label>Mensaje</label>
            <textarea v-model="form.message" rows="5" placeholder="Cuéntame brevemente sobre el proyecto, objetivos y plazos." required></textarea>
          </div>
          <button type="submit" :disabled="sent">
            <span v-if="!sent">Enviar mensaje</span>
            <span v-else class="ok">✓ Mensaje enviado — te escribo pronto</span>
            <svg v-if="!sent" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </button>
          <p class="form-note">Normalmente respondo en menos de 24h.</p>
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
    setTimeout(() => { sent.value = false }, 4500)
  }
}
</script>

<style scoped>
.section { padding: 120px 0 110px; }
.section-inner { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

.eyebrow { display: flex; align-items: center; gap: 16px; margin-bottom: 56px; }
.tag {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 600;
  color: var(--neon-soft);
  letter-spacing: 0.16em;
  text-transform: uppercase;
  white-space: nowrap;
}
.tag-right {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.12em;
}
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(74, 222, 155, 0.25), transparent); }

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 72px;
  align-items: start;
}

.heading {
  font-family: var(--font-display);
  font-size: clamp(30px, 4vw, 48px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.1;
  margin-bottom: 20px;
  color: var(--txt);
}
.glow { color: var(--neon-soft); }
.glow em { font-style: normal; color: var(--neon); text-shadow: 0 0 18px rgba(74, 222, 155, 0.55); }

.subtext {
  font-size: 15px;
  color: var(--sub);
  line-height: 1.7;
  margin-bottom: 32px;
  font-weight: 400;
}
.subtext strong { color: var(--txt); font-weight: 500; }

.links { display: flex; flex-direction: column; gap: 10px; }

.clink {
  display: flex;
  align-items: center;
  gap: 14px;
  text-decoration: none;
  color: var(--sub);
  padding: 12px 14px;
  border: 1px solid var(--brd);
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.01);
  transition: all .25s var(--ease-out);
}

.clink:hover {
  border-color: rgba(74, 222, 155, 0.3);
  background: rgba(74, 222, 155, 0.04);
  transform: translateY(-2px);
}

.clink-icon {
  width: 34px; height: 34px;
  border-radius: 8px;
  background: var(--bg3);
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  color: var(--sub);
  border: 1px solid var(--brd);
  transition: color .2s, border-color .2s;
}
.clink:hover .clink-icon { color: var(--neon-soft); border-color: rgba(74, 222, 155, 0.3); }

.clink-body { display: flex; flex-direction: column; gap: 2px; min-width: 0; }

.clink-label {
  font-family: var(--font-body);
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--dim);
}
.clink-val {
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 500;
  color: var(--txt);
  letter-spacing: 0.005em;
}

/* Form */
.cform {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 16px;
  padding: 28px;
  display: flex; flex-direction: column;
  gap: 16px;
}

.field { display: flex; flex-direction: column; gap: 8px; }

label {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 600;
  color: var(--dim);
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

input, textarea {
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid var(--brd);
  border-radius: 8px;
  padding: 12px 15px;
  color: var(--txt);
  font-size: 14px;
  font-family: var(--font-body);
  outline: none;
  transition: border-color .2s, box-shadow .2s, background .2s;
  resize: vertical;
}

input::placeholder, textarea::placeholder { color: var(--faint); }

input:focus, textarea:focus {
  border-color: rgba(74, 222, 155, 0.4);
  background: rgba(74, 222, 155, 0.03);
  box-shadow: 0 0 0 3px rgba(74, 222, 155, 0.08);
}

button {
  display: inline-flex; align-items: center; justify-content: center;
  gap: 8px;
  background: linear-gradient(180deg, rgba(74, 222, 155, 0.14), rgba(74, 222, 155, 0.08));
  border: 1px solid rgba(74, 222, 155, 0.45);
  color: var(--neon-soft);
  border-radius: 8px;
  padding: 13px;
  font-size: 14px;
  font-weight: 500;
  font-family: var(--font-body);
  cursor: pointer;
  transition: transform .25s var(--ease-out), box-shadow .25s var(--ease-out), background .25s var(--ease-out);
  box-shadow: 0 6px 18px rgba(74, 222, 155, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.06);
  letter-spacing: 0.005em;
  margin-top: 4px;
}
button svg { transition: transform .2s var(--ease-out); }
button:hover:not(:disabled) {
  transform: translateY(-2px);
  background: linear-gradient(180deg, rgba(74, 222, 155, 0.2), rgba(74, 222, 155, 0.12));
  box-shadow: 0 12px 28px rgba(74, 222, 155, 0.18), inset 0 1px 0 rgba(255, 255, 255, 0.08);
}
button:hover:not(:disabled) svg { transform: translateX(4px); }

button:disabled { opacity: 0.85; cursor: default; transform: none; }
.ok { color: var(--neon-soft); }

.form-note {
  font-family: var(--font-body);
  font-size: 11.5px;
  color: var(--dim);
  text-align: center;
  margin-top: 2px;
  letter-spacing: 0.01em;
}

@media (max-width: 860px) {
  .contact-grid { grid-template-columns: 1fr; gap: 40px; }
}
@media (max-width: 640px) {
  .section { padding: 80px 0 72px; }
  .section-inner { padding: 0 24px; }
}
</style>
