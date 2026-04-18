<template>
  <section id="sobre-mi" class="section">
    <div class="section-inner">
      <div class="eyebrow">
        <span class="tag">sobre mí</span>
        <div class="line"></div>
      </div>

      <div class="about-grid">

        <!-- Texto izquierda -->
        <div class="about-text">
          <h2>Desarrolladora.<br />Creadora.<br /><span class="acc">Fullstack.</span></h2>
          <p>Construyo desde el primer pixel hasta el último endpoint. Me muevo con igual comodidad entre <strong>Vue.js y Node.js</strong>, entre diseño de interfaces y arquitectura de APIs.</p>
          <p>Creo que el <strong>buen código tiene estética</strong> — no solo funciona, comunica. Eso me diferencia.</p>
          <p>Soy de Santiago, Chile. Me apasiona la intersección entre tecnología y arte.</p>
        </div>

        <!-- Info card centro -->
        <div class="info-col">
          <div class="info-card">
            <div v-for="row in info" :key="row.label" class="info-row">
              <span class="info-label">{{ row.label }}</span>
              <span class="info-val" :class="{ green: row.green }">{{ row.value }}</span>
            </div>
          </div>

          <div class="stats-row">
            <div v-for="s in stats" :key="s.label" class="stat-box">
              <div class="stat-num">{{ s.num }}<sup>{{ s.sup }}</sup></div>
              <div class="stat-lbl">{{ s.label }}</div>
            </div>
          </div>
        </div>

        <!-- Cards derecha -->
        <div class="cards-col">
          <div v-for="card in cards" :key="card.title" class="acard">
            <div class="acard-icon" :style="{ background: card.bg }">{{ card.emoji }}</div>
            <div>
              <div class="acard-title">{{ card.title }}</div>
              <div class="acard-sub">{{ card.sub }}</div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const info = [
  { label:'ubicación', value:'Santiago, Chile',        green:false },
  { label:'rol',       value:'Fullstack Developer',    green:false },
  { label:'estado',    value:'disponible · freelance', green:true  },
  { label:'email',     value:'kfincheira@gmail.com',   green:false },
]
const stats = [
  { num:'+2',  sup:'yr', label:'experiencia' },
  { num:'+10', sup:'',   label:'proyectos'   },
  { num:'5',   sup:'+',  label:'tecnologías' },
]
const cards = [
  { emoji:'⚡', title:'Frontend', sub:'Vue.js · React · TypeScript · Tailwind',  bg:'rgba(0,255,157,0.07)'  },
  { emoji:'🔧', title:'Backend',  sub:'Node.js · Express · PHP · Laravel',        bg:'rgba(77,159,255,0.07)' },
  { emoji:'🗄️',title:'Database', sub:'PostgreSQL · MongoDB · MySQL',             bg:'rgba(255,45,120,0.07)' },
  { emoji:'🚀', title:'DevOps',   sub:'Docker · Git · Linux · REST APIs',         bg:'rgba(168,85,247,0.07)' },
]
</script>

<style scoped>
.section { border-bottom: 1px solid var(--brd); padding: 72px 0; }
.section-inner { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

.eyebrow { display: flex; align-items: center; gap: 14px; margin-bottom: 40px; }
.tag { font-family: var(--font-mono); font-size: 10px; color: var(--neon); letter-spacing: .14em; text-transform: uppercase; }
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(0,255,157,.3), transparent); }

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 280px;
  gap: 48px;
  align-items: start;
}

h2 { font-family: var(--font-display); font-size: clamp(28px,3.5vw,42px); font-weight: 800; letter-spacing: -.03em; line-height: 1.1; margin-bottom: 20px; color: var(--txt); }
.acc { color: var(--neon); text-shadow: 0 0 20px rgba(0,255,157,.3); }
.about-text p { font-size: 14px; color: var(--sub); line-height: 1.75; margin-bottom: 12px; font-weight: 300; }
.about-text strong { color: var(--txt); font-weight: 500; }

/* Info col */
.info-col { display: flex; flex-direction: column; gap: 16px; }

.info-card { background: var(--bg3); border: 1px solid var(--brd); border-radius: 12px; overflow: hidden; }
.info-row { display: flex; justify-content: space-between; align-items: center; padding: 12px 16px; border-bottom: 1px solid var(--brd); }
.info-row:last-child { border-bottom: none; }
.info-label { font-family: var(--font-mono); font-size: 11px; color: var(--dim); }
.info-val { font-size: 13px; color: var(--txt); text-align: right; }
.info-val.green { color: var(--neon); font-family: var(--font-mono); }

.stats-row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; }
.stat-box { background: var(--bg3); border: 1px solid var(--brd); border-radius: 10px; padding: 14px 16px; }
.stat-num { font-family: var(--font-display); font-size: 28px; font-weight: 800; letter-spacing: -.04em; color: var(--txt); line-height: 1; text-shadow: 0 0 20px rgba(0,255,157,.15); }
.stat-num sup { font-size: 13px; color: var(--neon); vertical-align: super; line-height: 0; }
.stat-lbl { font-family: var(--font-mono); font-size: 10px; color: var(--dim); margin-top: 4px; letter-spacing: .08em; }

/* Cards col */
.cards-col { display: flex; flex-direction: column; gap: 8px; }
.acard { background: var(--bg3); border: 1px solid var(--brd); border-radius: 10px; padding: 14px; display: flex; align-items: center; gap: 12px; transition: border-color .2s, transform .2s; }
.acard:hover { border-color: rgba(0,255,157,.2); transform: translateX(4px); }
.acard-icon { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
.acard-title { font-size: 13px; font-weight: 500; color: var(--txt); margin-bottom: 2px; }
.acard-sub { font-family: var(--font-mono); font-size: 10px; color: var(--sub); }

@media (max-width: 900px) { .about-grid { grid-template-columns: 1fr 1fr; } .cards-col { display: none; } }
@media (max-width: 640px) { .about-grid { grid-template-columns: 1fr; } .section-inner { padding: 0 24px; } }
</style>