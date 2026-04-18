<template>
  <section id="sobre-mi" class="section">
    <div class="section-inner">
      <div class="eyebrow">
        <span class="tag">Sobre mí</span>
        <div class="line"></div>
        <span class="tag-right">01 / 05</span>
      </div>

      <div class="about-grid">

        <!-- Texto izquierda -->
        <div class="about-text">
          <h2>
            Construyo software <span class="acc">de principio a fin<em>.</em></span>
          </h2>
          <p class="lede">
            Soy desarrolladora fullstack con foco en <strong>productos reales</strong>: desde
            el diseño de la interfaz hasta la arquitectura de la API que la alimenta.
          </p>
          <p>
            Trabajo con <strong>Vue 3, TypeScript y Node.js</strong> como stack principal. Me involucro
            en todo el ciclo: modelado de datos, diseño de endpoints, componentes reutilizables,
            accesibilidad y performance en el navegador.
          </p>
          <p>
            Me interesan los detalles que hacen que un producto se sienta confiable:
            <strong>tiempos de carga</strong>, <strong>estados de error claros</strong> y una
            <strong>experiencia de uso</strong> coherente en todas las pantallas.
          </p>
          <p class="location">
            <span class="loc-dot"></span>
            Basada en Santiago, Chile — disponible para proyectos remotos.
          </p>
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
              <div class="stat-num">{{ s.num }}<sup v-if="s.sup">{{ s.sup }}</sup></div>
              <div class="stat-lbl">{{ s.label }}</div>
            </div>
          </div>
        </div>

        <!-- Cards derecha -->
        <div class="cards-col">
          <div
            v-for="(card, i) in cards"
            :key="card.title"
            class="acard"
            :class="{ featured: i === 0 }"
          >
            <div class="acard-icon" :style="{ background: card.bg, color: card.fg }">
              <component :is="card.icon" />
            </div>
            <div class="acard-body">
              <div class="acard-title">
                {{ card.title }}
                <span v-if="i === 0" class="acard-badge">principal</span>
              </div>
              <div class="acard-sub">{{ card.sub }}</div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { h } from 'vue'

const info = [
  { label: 'Ubicación',    value: 'Santiago, Chile',           green: false },
  { label: 'Rol',          value: 'Fullstack Developer',       green: false },
  { label: 'Modalidad',    value: 'Freelance · Remoto',        green: false },
  { label: 'Estado',       value: 'Disponible',                green: true  },
  { label: 'Email',        value: 'kfincheira@gmail.com',      green: false },
]

const stats = [
  { num: '+2',  sup: 'yr', label: 'años en producción' },
  { num: '+10', sup: '',   label: 'proyectos entregados' },
  { num: '5',   sup: '+',  label: 'tecnologías clave' },
]

// Iconos minimal (SVG) — reemplazan los emojis para un look más profesional.
const IconFrontend = () =>
  h('svg', { width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.6, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
    h('rect', { x: 3, y: 4, width: 18, height: 13, rx: 2 }),
    h('path', { d: 'M8 21h8M12 17v4' }),
  ])
const IconBackend = () =>
  h('svg', { width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.6, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
    h('ellipse', { cx: 12, cy: 5, rx: 8, ry: 2.5 }),
    h('path', { d: 'M4 5v6c0 1.4 3.6 2.5 8 2.5s8-1.1 8-2.5V5' }),
    h('path', { d: 'M4 11v6c0 1.4 3.6 2.5 8 2.5s8-1.1 8-2.5v-6' }),
  ])
const IconDB = () =>
  h('svg', { width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.6, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
    h('path', { d: 'M3 7l9-4 9 4-9 4-9-4z' }),
    h('path', { d: 'M3 12l9 4 9-4' }),
    h('path', { d: 'M3 17l9 4 9-4' }),
  ])
const IconDevOps = () =>
  h('svg', { width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.6, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
    h('path', { d: 'M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83' }),
    h('circle', { cx: 12, cy: 12, r: 3 }),
  ])

const cards = [
  { title: 'Frontend',  sub: 'Vue 3 · TypeScript · Tailwind · React',  icon: IconFrontend, bg: 'rgba(74, 222, 155, 0.10)',  fg: '#7ae2b2' },
  { title: 'Backend',   sub: 'Node.js · Express · PHP · Laravel',      icon: IconBackend,  bg: 'rgba(122, 167, 232, 0.08)', fg: '#a6c4ef' },
  { title: 'Databases', sub: 'PostgreSQL · MongoDB · MySQL',           icon: IconDB,       bg: 'rgba(231, 122, 163, 0.08)', fg: '#e8a9c2' },
  { title: 'DevOps',    sub: 'Docker · Git · Linux · REST APIs',       icon: IconDevOps,   bg: 'rgba(168, 140, 232, 0.08)', fg: '#c4b2ea' },
]
</script>

<style scoped>
.section {
  border-bottom: 1px solid var(--brd);
  padding: 120px 0;
}
.section-inner { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

.eyebrow { display: flex; align-items: center; gap: 16px; margin-bottom: 56px; }
.tag {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 600;
  color: var(--neon-soft);
  letter-spacing: 0.16em;
  text-transform: uppercase;
}
.tag-right {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.12em;
}
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(74, 222, 155, 0.25), transparent); }

.about-grid {
  display: grid;
  grid-template-columns: 1.1fr 1fr 300px;
  gap: 56px;
  align-items: start;
}

h2 {
  font-family: var(--font-display);
  font-size: clamp(30px, 3.8vw, 46px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.1;
  margin-bottom: 24px;
  color: var(--txt);
}
.acc { color: var(--neon-soft); }
.acc em { font-style: normal; color: var(--neon); text-shadow: 0 0 14px rgba(74, 222, 155, 0.5); }

.about-text .lede {
  font-size: 15.5px;
  color: var(--txt-soft);
  line-height: 1.65;
  margin-bottom: 14px;
  font-weight: 400;
}
.about-text p {
  font-size: 14px;
  color: var(--sub);
  line-height: 1.75;
  margin-bottom: 12px;
  font-weight: 400;
}
.about-text strong { color: var(--txt); font-weight: 500; }

.location {
  display: flex; align-items: center; gap: 8px;
  margin-top: 18px;
  color: var(--dim) !important;
  font-size: 13px !important;
}
.loc-dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--neon);
  box-shadow: 0 0 8px rgba(74, 222, 155, 0.6);
  animation: pulse-l 2.5s ease-in-out infinite;
}
@keyframes pulse-l { 0%,100%{opacity:1} 50%{opacity:.4} }

/* Info col */
.info-col { display: flex; flex-direction: column; gap: 14px; }

.info-card {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 12px;
  overflow: hidden;
}
.info-row {
  display: flex; justify-content: space-between; align-items: center;
  padding: 14px 18px;
  border-bottom: 1px solid var(--brd);
  transition: background .2s;
}
.info-row:last-child { border-bottom: none; }
.info-row:hover { background: rgba(255, 255, 255, 0.02); }

.info-label {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}
.info-val {
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 500;
  color: var(--txt);
  text-align: right;
}
.info-val.green {
  color: var(--neon-soft);
  display: inline-flex; align-items: center; gap: 7px;
}
.info-val.green::before {
  content: '';
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--neon);
  box-shadow: 0 0 6px rgba(74, 222, 155, 0.7);
}

.stats-row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; }
.stat-box {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 10px;
  padding: 16px 14px;
  transition: border-color .2s, transform .2s var(--ease-out);
}
.stat-box:hover {
  border-color: rgba(74, 222, 155, 0.2);
  transform: translateY(-2px);
}
.stat-num {
  font-family: var(--font-display);
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.04em;
  color: var(--txt);
  line-height: 1;
}
.stat-num sup {
  font-size: 12px;
  color: var(--neon-soft);
  vertical-align: super;
  line-height: 0;
  margin-left: 2px;
  font-weight: 500;
}
.stat-lbl {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  margin-top: 6px;
  letter-spacing: 0.02em;
}

/* Cards col */
.cards-col { display: flex; flex-direction: column; gap: 10px; }

.acard {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 12px;
  padding: 16px;
  display: flex; align-items: center; gap: 14px;
  transition: border-color .25s var(--ease-out), transform .25s var(--ease-out), box-shadow .25s var(--ease-out), background .25s var(--ease-out);
}
.acard:hover {
  border-color: rgba(74, 222, 155, 0.22);
  transform: translateY(-2px);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.25);
  background: rgba(255, 255, 255, 0.02);
}

.acard.featured {
  border-color: rgba(74, 222, 155, 0.35);
  background:
    linear-gradient(140deg, rgba(74, 222, 155, 0.06) 0%, rgba(122, 167, 232, 0.03) 100%),
    var(--bg3);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.04), 0 0 0 1px rgba(74, 222, 155, 0.08);
}

.acard-icon {
  width: 38px; height: 38px;
  border-radius: 9px;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.acard-body { min-width: 0; }

.acard-title {
  display: inline-flex; align-items: center; gap: 8px;
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 600;
  color: var(--txt);
  margin-bottom: 3px;
  letter-spacing: -0.005em;
}
.acard-badge {
  font-family: var(--font-body);
  font-size: 9.5px;
  font-weight: 600;
  padding: 2px 7px;
  border-radius: 4px;
  background: rgba(74, 222, 155, 0.12);
  color: var(--neon-soft);
  border: 1px solid rgba(74, 222, 155, 0.25);
  letter-spacing: 0.04em;
  text-transform: uppercase;
}
.acard-sub {
  font-family: var(--font-body);
  font-size: 12px;
  color: var(--sub);
  line-height: 1.5;
  letter-spacing: 0.005em;
}

@media (max-width: 900px) {
  .about-grid { grid-template-columns: 1fr 1fr; }
  .cards-col { grid-column: 1 / -1; flex-direction: row; flex-wrap: wrap; }
  .cards-col .acard { flex: 1 1 calc(50% - 5px); }
}
@media (max-width: 640px) {
  .section { padding: 80px 0; }
  .about-grid { grid-template-columns: 1fr; gap: 36px; }
  .section-inner { padding: 0 24px; }
  .cards-col .acard { flex: 1 1 100%; }
}
</style>
