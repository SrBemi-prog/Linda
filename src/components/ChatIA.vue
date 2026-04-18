<template>
  <section id="ai-chat" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">
          <span class="ai-dot"></span>
          ask ai
        </span>
        <div class="line"></div>
        <span class="tag-right">powered by Claude</span>
      </div>

      <div class="chat-layout">

        <div class="chat-info">
          <h2>Pregúntale a la IA<br /><span class="acc">sobre mí</span></h2>
          <p>Tengo una IA entrenada con mi información. Pregúntale sobre mis skills, proyectos, experiencia o disponibilidad.</p>

          <div class="suggestions">
            <p class="sug-label">Prueba preguntando:</p>
            <button v-for="s in suggestions" :key="s" class="sug-btn" @click="sendMessage(s)">{{ s }}</button>
          </div>
        </div>

        <div class="chat-box">
          <div class="chat-header">
            <div class="chat-avatar">
              <span class="avatar-dot"></span>
              <span>Kristal AI</span>
            </div>
            <div class="chat-status">
              <span class="status-dot"></span>
              <span>online</span>
            </div>
          </div>

          <div class="chat-messages" ref="messagesRef">
            <div class="msg msg-ai">
              <div class="msg-bubble">
                👋 Hola! Soy la IA de Kristal. Puedes preguntarme sobre sus skills, proyectos, experiencia o disponibilidad. ¿En qué puedo ayudarte?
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
  '¿Qué tecnologías maneja Kristal?',
  '¿Está disponible para proyectos freelance?',
  '¿Cuánta experiencia tiene?',
  '¿Qué proyectos ha hecho?',
]

function getSmartReply(msg: string): string {
  const m = msg.toLowerCase()

  if (m.includes('tecnolog') || m.includes('stack') || m.includes('skill') || m.includes('sabe') || m.includes('conoce') || m.includes('maneja')) {
    return '¡Claro! Kristal maneja un stack completo:\n\n🟢 Frontend: Vue.js 3, React, TypeScript, Tailwind CSS\n🔧 Backend: Node.js, Express, PHP, Laravel\n🗄️ Bases de datos: PostgreSQL, MongoDB, MySQL\n🚀 DevOps: Docker, Git, Linux, REST APIs\n\nSu stack principal del día a día es Vue.js + Node.js + TypeScript.'
  }
  if (m.includes('disponible') || m.includes('freelance') || m.includes('contratar') || m.includes('trabajo') || m.includes('proyecto')) {
    return '¡Sí! Kristal está disponible para proyectos freelance y colaboraciones part-time.\n\nPuedes contactarla directamente:\n📧 kfincheira@gmail.com\n💼 LinkedIn: kristal-fincheira-5570a92a8'
  }
  if (m.includes('experiencia') || m.includes('años') || m.includes('tiempo')) {
    return 'Kristal tiene más de 2 años de experiencia como desarrolladora fullstack:\n\n• Fullstack Developer en Empresa XYZ (2022 - presente)\n• Frontend Developer Jr. en Startup ABC (2021 - 2022)\n• Desarrolladora Web Freelance (2020 - 2021)'
  }
  if (m.includes('proyecto') || m.includes('portafolio') || m.includes('hecho')) {
    return 'Kristal ha desarrollado más de 10 proyectos:\n\n🛒 E-commerce App (Vue.js, Node.js, Stripe)\n📋 Task Manager API (Express, MongoDB, JWT)\n📊 Dashboard Analytics (Vue.js, Chart.js)\n🔐 Auth Microservice (Node.js, Redis, OAuth2)\n\n¡Puedes verlos en la sección de proyectos!'
  }
  if (m.includes('contact') || m.includes('email') || m.includes('correo') || m.includes('hablar') || m.includes('escribir')) {
    return 'Puedes contactar a Kristal por:\n\n📧 Email: kfincheira@gmail.com\n💼 LinkedIn: linkedin.com/in/kristal-fincheira-5570a92a8\n🐙 GitHub: github.com/Lindakrystal\n\n¡Ella responde rápido! 😊'
  }
  if (m.includes('hola') || m.includes('buenos') || m.includes('buenas') || m.includes('hey') || m.includes('hi')) {
    return '¡Hola! 👋 Soy la IA de Kristal Fincheira, desarrolladora fullstack de Santiago, Chile. ¿En qué puedo ayudarte?'
  }
  if (m.includes('donde') || m.includes('ubicac') || m.includes('pais') || m.includes('ciudad') || m.includes('chile')) {
    return 'Kristal es de Santiago, Chile 🇨🇱. Trabaja de forma remota y está disponible para proyectos internacionales. Habla español nativo e inglés.'
  }
  if (m.includes('quién') || m.includes('quien') || m.includes('eres') || m.includes('kristal') || m.includes('sobre')) {
    return 'Kristal Fincheira es una desarrolladora fullstack de Santiago, Chile. Se especializa en Vue.js y Node.js, con más de 2 años de experiencia. Le apasiona la intersección entre tecnología y arte ✨'
  }

  return 'Gracias por tu pregunta 😊 Puedo contarte sobre las habilidades de Kristal, sus proyectos, experiencia o disponibilidad. ¿Qué te gustaría saber?'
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
.section { border-bottom: 1px solid var(--brd); padding: 72px 0; }
.section-inner { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

.eyebrow { display: flex; align-items: center; gap: 14px; margin-bottom: 40px; }
.tag { font-family: var(--font-mono); font-size: 10px; color: var(--neon); letter-spacing: .14em; text-transform: uppercase; white-space: nowrap; display: flex; align-items: center; gap: 7px; }
.tag-right { font-family: var(--font-mono); font-size: 10px; color: var(--dim); white-space: nowrap; }
.ai-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--neon); box-shadow: 0 0 8px var(--neon); animation: ai-pulse 2s ease-in-out infinite; flex-shrink: 0; }
@keyframes ai-pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.3;transform:scale(.7)} }
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(0,255,157,.3), transparent); }

.chat-layout { display: grid; grid-template-columns: 320px 1fr; gap: 48px; align-items: start; }

h2 { font-family: var(--font-display); font-size: clamp(26px,3.5vw,38px); font-weight: 800; letter-spacing: -.03em; line-height: 1.1; margin-bottom: 16px; color: var(--txt); }
.acc { color: var(--neon); text-shadow: 0 0 20px rgba(0,255,157,.3); }
.chat-info p { font-size: 14px; color: var(--sub); line-height: 1.75; margin-bottom: 24px; font-weight: 300; }

.sug-label { font-family: var(--font-mono); font-size: 10px; color: var(--dim); letter-spacing: .1em; text-transform: uppercase; margin-bottom: 10px; }
.suggestions { display: flex; flex-direction: column; gap: 8px; }
.sug-btn { text-align: left; background: var(--bg3); border: 1px solid var(--brd); border-radius: 8px; padding: 10px 14px; color: var(--sub); font-size: 13px; font-family: var(--font-body); cursor: pointer; transition: all .2s; }
.sug-btn:hover { border-color: rgba(0,255,157,.25); color: var(--neon); background: rgba(0,255,157,.04); }

.chat-box { background: var(--bg3); border: 1px solid var(--brd); border-radius: 16px; overflow: hidden; display: flex; flex-direction: column; height: 440px; }
.chat-header { display: flex; align-items: center; justify-content: space-between; padding: 14px 18px; border-bottom: 1px solid var(--brd); background: rgba(255,255,255,.02); }
.chat-avatar { display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 500; color: var(--txt); }
.avatar-dot { width: 28px; height: 28px; border-radius: 50%; background: linear-gradient(135deg,var(--neon),var(--blue)); display: flex; align-items: center; justify-content: center; font-size: 14px; }
.chat-status { display: flex; align-items: center; gap: 6px; font-family: var(--font-mono); font-size: 11px; color: var(--neon); }
.status-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--neon); box-shadow: 0 0 6px var(--neon); animation: ai-pulse 2s ease-in-out infinite; }

.chat-messages { flex: 1; overflow-y: auto; padding: 16px; display: flex; flex-direction: column; gap: 12px; scroll-behavior: smooth; }
.chat-messages::-webkit-scrollbar { width: 4px; }
.chat-messages::-webkit-scrollbar-thumb { background: var(--dim); border-radius: 2px; }

.msg { display: flex; }
.msg-user { justify-content: flex-end; }
.msg-ai   { justify-content: flex-start; }

.msg-bubble { max-width: 80%; padding: 10px 14px; border-radius: 12px; font-size: 13px; line-height: 1.65; }
.msg-user .msg-bubble { background: rgba(0,255,157,.12); border: 1px solid rgba(0,255,157,.2); color: var(--txt); border-bottom-right-radius: 4px; }
.msg-ai .msg-bubble { background: rgba(255,255,255,.05); border: 1px solid var(--brd); color: var(--sub); border-bottom-left-radius: 4px; }

.typing { display: flex; align-items: center; gap: 4px; padding: 4px 0; }
.typing span { width: 6px; height: 6px; border-radius: 50%; background: var(--neon); animation: typing-dot 1.2s ease-in-out infinite; }
.typing span:nth-child(2) { animation-delay: .2s; }
.typing span:nth-child(3) { animation-delay: .4s; }
@keyframes typing-dot { 0%,80%,100%{opacity:.3;transform:scale(.8)} 40%{opacity:1;transform:scale(1)} }

.chat-input-wrap { display: flex; align-items: center; gap: 10px; padding: 12px 16px; border-top: 1px solid var(--brd); background: rgba(255,255,255,.02); }
.chat-input { flex: 1; background: rgba(255,255,255,.04); border: 1px solid var(--brd); border-radius: 8px; padding: 9px 14px; color: var(--txt); font-size: 13px; font-family: var(--font-body); outline: none; transition: border-color .15s; }
.chat-input:focus { border-color: rgba(0,255,157,.35); }
.chat-input::placeholder { color: var(--dim); }
.chat-input:disabled { opacity: .6; cursor: not-allowed; }

.send-btn { width: 36px; height: 36px; border-radius: 8px; background: var(--neon); border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; color: var(--bg); transition: all .2s; flex-shrink: 0; }
.send-btn:hover:not(:disabled) { background: var(--acc2); transform: scale(1.05); }
.send-btn:disabled { opacity: .5; cursor: not-allowed; }

.spin { width: 14px; height: 14px; border-radius: 50%; border: 2px solid rgba(4,4,13,.3); border-top-color: var(--bg); animation: spin .7s linear infinite; display: inline-block; }
@keyframes spin { to { transform: rotate(360deg); } }

@media(max-width:768px) {
  .chat-layout { grid-template-columns: 1fr; }
  .chat-info { order: 2; }
  .chat-box { order: 1; height: 380px; }
  .section-inner { padding: 0 24px; }
}
</style>