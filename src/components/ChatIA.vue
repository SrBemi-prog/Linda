<template>
  <section id="ai-chat" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">
          <span class="ai-dot"></span>
          Asistente
        </span>
        <div class="line"></div>
        <span class="tag-right">Responde preguntas frecuentes</span>
      </div>

      <div class="chat-layout">

        <div class="chat-info">
          <h2>Resuelve tus dudas<br /><span class="acc">al instante<em>.</em></span></h2>
          <p>Un asistente con el resumen de mi perfil: stack, proyectos, experiencia y disponibilidad. Úsalo para validar rápido si encajo con lo que necesitas.</p>

          <div class="suggestions">
            <p class="sug-label">Sugerencias</p>
            <button v-for="s in suggestions" :key="s" class="sug-btn" @click="sendMessage(s)">{{ s }}</button>
          </div>
        </div>

        <div class="chat-box">
          <div class="chat-header">
            <div class="chat-avatar">
              <span class="avatar-dot">K</span>
              <span>Asistente de Kristal</span>
            </div>
            <div class="chat-status">
              <span class="status-dot"></span>
              <span>en línea</span>
            </div>
          </div>

          <div class="chat-messages" ref="messagesRef">
            <div class="msg msg-ai">
              <div class="msg-bubble">
                Hola 👋 Soy el asistente de Kristal. Puedo contarte sobre su stack, proyectos, experiencia o disponibilidad. ¿Qué te gustaría saber?
              </div>
            </div>

            <div v-for="(msg, i) in messages" :key="i" class="msg" :class="msg.role === 'user' ? 'msg-user' : 'msg-ai'">
              <div class="msg-bubble">
                <span v-if="msg.role === 'assistant' && msg.loading" class="typing">
                  <span></span><span></span><span></span>
                </span>
                <span v-else style="white-space: pre-line">{{ msg.content }}</span>
              </div>
            </div>
          </div>

          <div class="chat-input-wrap">
            <input
              v-model="inputText"
              type="text"
              class="chat-input"
              placeholder="Pregunta algo sobre Kristal..."
              @keydown.enter="sendMessage()"
              :disabled="isLoading"
            />
            <button class="send-btn" @click="sendMessage()" :disabled="isLoading || !inputText.trim()">
              <svg v-if="!isLoading" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                <path d="M22 2L11 13M22 2L15 22l-4-9-9-4 20-7z"/>
              </svg>
              <span v-else class="spin"></span>
            </button>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, nextTick } from 'vue'

interface Message {
  role: 'user' | 'assistant'
  content: string
  loading?: boolean
}

const messages    = ref<Message[]>([])
const inputText   = ref('')
const isLoading   = ref(false)
const messagesRef = ref<HTMLElement | null>(null)

const suggestions = [
  '¿Qué stack usa Kristal?',
  '¿Está disponible para freelance?',
  '¿Cuánta experiencia tiene?',
  '¿Qué proyectos ha entregado?',
]

function getSmartReply(msg: string): string {
  const m = msg.toLowerCase()

  if (m.includes('tecnolog') || m.includes('stack') || m.includes('skill') || m.includes('sabe') || m.includes('conoce') || m.includes('maneja')) {
    return 'El stack principal de Kristal:\n\n• Frontend — Vue 3, TypeScript, Tailwind, React\n• Backend — Node.js, Express, PHP, Laravel\n• Bases de datos — PostgreSQL, MongoDB, MySQL\n• DevOps — Docker, Git, Linux, REST APIs\n\nDía a día trabaja con Vue 3 + Node.js + TypeScript.'
  }
  if (m.includes('disponible') || m.includes('freelance') || m.includes('contratar') || m.includes('trabajo') || m.includes('proyecto')) {
    return 'Sí, Kristal está disponible para proyectos freelance y colaboraciones part-time.\n\nLa mejor forma de contactarla:\n• Email — kfincheira@gmail.com\n• LinkedIn — in/kristal-fincheira'
  }
  if (m.includes('experiencia') || m.includes('años') || m.includes('tiempo')) {
    return 'Más de 2 años desarrollando productos digitales:\n\n• Fullstack Developer en Empresa XYZ (2022 — hoy)\n• Frontend Developer Jr. en Startup ABC (2021 — 2022)\n• Desarrolladora Web Freelance (2020 — 2021)'
  }
  if (m.includes('proyecto') || m.includes('portafolio') || m.includes('hecho')) {
    return 'Más de 10 proyectos entregados. Algunos destacados:\n\n• E-commerce con pagos online (Vue, Node, Stripe)\n• API de gestión de tareas (Express, MongoDB, JWT)\n• Dashboard de analítica (Vue, Chart.js)\n• Microservicio de autenticación (Node, Redis, OAuth2)\n\nPuedes ver más detalles arriba, en la sección Proyectos.'
  }
  if (m.includes('contact') || m.includes('email') || m.includes('correo') || m.includes('hablar') || m.includes('escribir')) {
    return 'Puedes escribirle por:\n\n• Email — kfincheira@gmail.com\n• LinkedIn — in/kristal-fincheira\n• GitHub — github.com/Lindakrystal\n\nResponde en menos de 24 horas.'
  }
  if (m.includes('hola') || m.includes('buenos') || m.includes('buenas') || m.includes('hey') || m.includes('hi')) {
    return 'Hola 👋 Soy el asistente de Kristal Fincheira, Fullstack Developer en Santiago, Chile. ¿En qué puedo ayudarte?'
  }
  if (m.includes('donde') || m.includes('ubicac') || m.includes('pais') || m.includes('ciudad') || m.includes('chile')) {
    return 'Kristal está basada en Santiago, Chile. Trabaja de forma remota para clientes locales e internacionales. Habla español (nativo) e inglés.'
  }
  if (m.includes('quién') || m.includes('quien') || m.includes('eres') || m.includes('kristal') || m.includes('sobre')) {
    return 'Kristal Fincheira es Fullstack Developer en Santiago, Chile. Especializada en Vue 3 y Node.js, con más de 2 años construyendo productos digitales — desde landings hasta APIs y dashboards internos.'
  }

  return 'Puedo contarte sobre el stack de Kristal, sus proyectos, experiencia o disponibilidad. ¿Qué te gustaría saber?'
}

async function sendMessage(text?: string): Promise<void> {
  const msg = text ?? inputText.value.trim()
  if (!msg || isLoading.value) return

  inputText.value = ''
  messages.value.push({ role: 'user', content: msg })
  messages.value.push({ role: 'assistant', content: '', loading: true })
  isLoading.value = true

  await nextTick()
  scrollToBottom()

  // Simular delay natural
  await new Promise(r => setTimeout(r, 800 + Math.random() * 500))

  const reply = getSmartReply(msg)

  // Reemplazar loading con respuesta
  let idx = -1
  for (let i = messages.value.length - 1; i >= 0; i--) {
    if (messages.value[i]?.loading) { idx = i; break }
  }
  if (idx !== -1) {
    messages.value[idx] = { role: 'assistant', content: reply }
  }

  isLoading.value = false
  await nextTick()
  scrollToBottom()
}

function scrollToBottom(): void {
  const el = messagesRef.value
  if (el) el.scrollTop = el.scrollHeight
}
</script>

<style scoped>
.section { border-bottom: 1px solid var(--brd); padding: 120px 0; }
.section-inner { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

.eyebrow { display: flex; align-items: center; gap: 16px; margin-bottom: 48px; }
.tag {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 600;
  color: var(--neon-soft);
  letter-spacing: 0.16em;
  text-transform: uppercase;
  white-space: nowrap;
  display: flex; align-items: center; gap: 8px;
}
.tag-right {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.02em;
  white-space: nowrap;
}
.ai-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--neon); box-shadow: 0 0 8px rgba(74, 222, 155, 0.7); animation: ai-pulse 2s ease-in-out infinite; flex-shrink: 0; }
@keyframes ai-pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.3;transform:scale(.7)} }
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(74, 222, 155, 0.25), transparent); }

.chat-layout { display: grid; grid-template-columns: 340px 1fr; gap: 56px; align-items: start; }

h2 {
  font-family: var(--font-display);
  font-size: clamp(28px, 3.2vw, 40px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.15;
  margin-bottom: 16px;
  color: var(--txt);
}
.acc { color: var(--neon-soft); }
.acc em { font-style: normal; color: var(--neon); text-shadow: 0 0 14px rgba(74, 222, 155, 0.5); }
.chat-info p { font-size: 14.5px; color: var(--sub); line-height: 1.7; margin-bottom: 28px; font-weight: 400; }

.sug-label {
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 600;
  color: var(--dim);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 12px;
}
.suggestions { display: flex; flex-direction: column; gap: 8px; }
.sug-btn {
  text-align: left;
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 10px;
  padding: 11px 14px;
  color: var(--txt-soft);
  font-size: 13px;
  font-family: var(--font-body);
  font-weight: 500;
  cursor: pointer;
  transition: all .22s var(--ease-out);
}
.sug-btn:hover {
  border-color: rgba(74, 222, 155, 0.3);
  color: var(--neon-soft);
  background: rgba(74, 222, 155, 0.04);
  transform: translateX(3px);
}

.chat-box {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 16px;
  overflow: hidden;
  display: flex; flex-direction: column;
  height: 460px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
}
.chat-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 14px 18px;
  border-bottom: 1px solid var(--brd);
  background: rgba(255, 255, 255, 0.02);
}
.chat-avatar {
  display: flex; align-items: center; gap: 10px;
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 600;
  color: var(--txt);
  letter-spacing: -0.005em;
}
.avatar-dot {
  width: 30px; height: 30px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--neon), var(--blue));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 14px;
  color: var(--bg);
  letter-spacing: -0.02em;
}
.chat-status {
  display: flex; align-items: center; gap: 6px;
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--neon-soft);
  letter-spacing: 0.04em;
}
.status-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--neon); box-shadow: 0 0 6px rgba(74,222,155,0.7); animation: ai-pulse 2s ease-in-out infinite; }

.chat-messages { flex: 1; overflow-y: auto; padding: 16px; display: flex; flex-direction: column; gap: 12px; scroll-behavior: smooth; }
.chat-messages::-webkit-scrollbar { width: 4px; }
.chat-messages::-webkit-scrollbar-thumb { background: var(--dim); border-radius: 2px; }

.msg { display: flex; }
.msg-user { justify-content: flex-end; }
.msg-ai   { justify-content: flex-start; }

.msg-bubble {
  max-width: 82%;
  padding: 11px 15px;
  border-radius: 14px;
  font-size: 13.5px;
  line-height: 1.65;
  font-weight: 400;
}
.msg-user .msg-bubble {
  background: rgba(74, 222, 155, 0.12);
  border: 1px solid rgba(74, 222, 155, 0.22);
  color: var(--txt);
  border-bottom-right-radius: 5px;
}
.msg-ai .msg-bubble {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--brd);
  color: var(--txt-soft);
  border-bottom-left-radius: 5px;
}

.typing { display: flex; align-items: center; gap: 4px; padding: 4px 0; }
.typing span { width: 6px; height: 6px; border-radius: 50%; background: var(--neon); animation: typing-dot 1.2s ease-in-out infinite; }
.typing span:nth-child(2) { animation-delay: .2s; }
.typing span:nth-child(3) { animation-delay: .4s; }
@keyframes typing-dot { 0%,80%,100%{opacity:.3;transform:scale(.8)} 40%{opacity:1;transform:scale(1)} }

.chat-input-wrap { display: flex; align-items: center; gap: 10px; padding: 12px 16px; border-top: 1px solid var(--brd); background: rgba(255,255,255,0.02); }
.chat-input {
  flex: 1;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--brd);
  border-radius: 9px;
  padding: 10px 14px;
  color: var(--txt);
  font-size: 13.5px;
  font-family: var(--font-body);
  outline: none;
  transition: border-color .2s, background .2s, box-shadow .2s;
}
.chat-input:focus {
  border-color: rgba(74, 222, 155, 0.35);
  background: rgba(74, 222, 155, 0.03);
  box-shadow: 0 0 0 3px rgba(74, 222, 155, 0.06);
}
.chat-input::placeholder { color: var(--faint); }
.chat-input:disabled { opacity: 0.6; cursor: not-allowed; }

.send-btn {
  width: 38px; height: 38px;
  border-radius: 9px;
  background: var(--neon);
  border: none;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  color: var(--bg);
  transition: all .22s var(--ease-out);
  flex-shrink: 0;
  box-shadow: 0 6px 16px rgba(74, 222, 155, 0.25);
}
.send-btn:hover:not(:disabled) {
  background: var(--neon-soft);
  transform: translateY(-1px);
  box-shadow: 0 10px 22px rgba(74, 222, 155, 0.32);
}
.send-btn:disabled { opacity: 0.5; cursor: not-allowed; box-shadow: none; }

.spin { width: 14px; height: 14px; border-radius: 50%; border: 2px solid rgba(4,4,13,.3); border-top-color: var(--bg); animation: spin .7s linear infinite; display: inline-block; }
@keyframes spin { to { transform: rotate(360deg); } }

@media (max-width: 768px) {
  .section { padding: 80px 0; }
  .chat-layout { grid-template-columns: 1fr; gap: 32px; }
  .chat-info { order: 2; }
  .chat-box { order: 1; height: 400px; }
  .section-inner { padding: 0 24px; }
}
</style>