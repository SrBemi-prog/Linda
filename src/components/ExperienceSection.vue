<template>
  <section id="experiencia" class="section">
    <div class="section-inner">
      <div class="sec-header">
        <span class="sec-num">02</span>
        <div class="sec-line"></div>
        <span class="sec-title">experiencia</span>
      </div>

      <div class="list">
        <div v-for="item in experience" :key="item.role" class="item">
          <div class="item-date">{{ item.period }}</div>
          <div class="item-body">
            <div class="item-role">{{ item.role }}</div>
            <div class="item-company">{{ item.company }}</div>
            <p class="item-desc">{{ item.description }}</p>
            <div class="item-tags">
              <span v-for="tag in item.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Experience { role: string; company: string; period: string; description: string; tags: string[] }

const experience: Experience[] = [
  {
    role: 'Fullstack Developer', company: 'Empresa XYZ', period: '2022 — presente',
    description: 'Desarrollo y mantenimiento de aplicaciones web con Vue.js y Node.js. APIs REST, integración con servicios externos y optimización de rendimiento.',
    tags: ['Vue.js', 'Node.js', 'PostgreSQL', 'Docker'],
  },
  {
    role: 'Frontend Developer Jr.', company: 'Startup ABC', period: '2021 — 2022',
    description: 'Interfaces responsivas con React. Componentes reutilizables y accesibles en colaboración con diseño.',
    tags: ['React', 'TypeScript', 'CSS', 'Figma'],
  },
  {
    role: 'Desarrolladora Web Freelance', company: 'Proyectos independientes', period: '2020 — 2021',
    description: 'Sitios web y landing pages para distintos rubros. Gestión completa desde diseño hasta despliegue.',
    tags: ['HTML', 'CSS', 'JavaScript', 'WordPress'],
  },
]
</script>

<style scoped>
.section {
  border-bottom: 1px solid var(--brd);
  padding: 64px 0;
}

.section-inner {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 40px;
}

.sec-header {
  display: flex; align-items: center; gap: 16px; margin-bottom: 40px;
}
.sec-num, .sec-title {
  font-family: var(--font-mono); font-size: 11px;
  color: var(--dim); letter-spacing: 0.1em;
}
.sec-line { flex: 1; height: 1px; background: var(--brd); }

.list { display: flex; flex-direction: column; }

.item {
  display: grid; grid-template-columns: 120px 1fr;
  gap: 28px; padding: 28px 0;
  border-bottom: 1px solid var(--brd);
  transition: background .2s;
}
.item:first-child { padding-top: 0; }
.item:last-child  { border-bottom: none; padding-bottom: 0; }

.item-date {
  font-family: var(--font-mono); font-size: 11px;
  color: var(--dim); line-height: 1.6; padding-top: 3px;
}

.item-role {
  font-size: 15px; font-weight: 500; color: var(--txt);
  margin-bottom: 4px; letter-spacing: -0.01em;
}
.item-company {
  font-family: var(--font-mono); font-size: 11px;
  color: var(--neon); margin-bottom: 10px;
}
.item-desc {
  font-size: 13px; color: var(--sub);
  line-height: 1.65; font-weight: 300; margin-bottom: 12px;
}

.item-tags { display: flex; flex-wrap: wrap; gap: 5px; }
.tag {
  font-family: var(--font-mono); font-size: 10px;
  padding: 2px 8px; border-radius: 3px;
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--brd);
  color: var(--dim);
}

@media (max-width: 640px) {
  .section-inner { padding: 0 24px; }
  .item { grid-template-columns: 1fr; gap: 8px; }
}
</style>