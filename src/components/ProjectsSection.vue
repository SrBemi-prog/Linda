<template>
  <section id="proyectos" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">proyectos</span>
        <div class="line"></div>
      </div>

      <div class="proj-grid">
        <article
          v-for="(p, i) in projects"
          :key="p.title"
          class="pc"
          :class="{ featured: p.featured }"
        >
          <div class="pc-top">
            <div class="pc-num">0{{ i + 1 }}</div>
            <div class="pc-links">
              <a v-if="p.github" :href="p.github" target="_blank" rel="noopener" class="plnk" title="GitHub">
                <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
              </a>
              <a v-if="p.demo" :href="p.demo" target="_blank" rel="noopener" class="plnk" title="Demo">
                <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
              </a>
            </div>
          </div>
          <h3 class="pc-title">{{ p.title }}</h3>
          <p class="pc-desc">{{ p.description }}</p>
          <div class="pc-tags">
            <span v-for="tag in p.tags" :key="tag" class="ptag">{{ tag }}</span>
          </div>
        </article>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
interface Project {
  title: string; description: string; tags: string[]
  github?: string; demo?: string; featured: boolean
}

const projects: Project[] = [
  {
    title: 'E-commerce App',
    description: 'Plataforma de ventas completa con carrito de compras, pagos con Stripe y panel de administración en tiempo real.',
    tags: ['Vue.js', 'Node.js', 'PostgreSQL', 'Stripe'],
    github: 'https://github.com/Lindakrystal',
    featured: true,
  },
  {
    title: 'Task Manager API',
    description: 'REST API con autenticación JWT, roles de usuario, gestión de proyectos y documentación Swagger.',
    tags: ['Node.js', 'Express', 'MongoDB', 'JWT'],
    github: 'https://github.com/Lindakrystal',
    featured: true,
  },
  {
    title: 'Dashboard Analytics',
    description: 'Visualización de métricas de negocio con gráficos interactivos y exportación a CSV.',
    tags: ['Vue.js', 'Chart.js', 'Tailwind'],
    github: 'https://github.com/Lindakrystal',
    featured: false,
  },
  {
    title: 'Auth Microservice',
    description: 'Microservicio con OAuth2, autenticación de dos factores y manejo seguro de refresh tokens.',
    tags: ['Node.js', 'Redis', 'Docker', 'OAuth2'],
    github: 'https://github.com/Lindakrystal',
    featured: false,
  },
]
</script>

<style scoped>
.section {
  border-bottom: 1px solid var(--brd);
  padding: 64px 0;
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
  margin-bottom: 36px;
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

.proj-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.pc {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 12px;
  padding: 24px;
  position: relative;
  overflow: hidden;
  transition: all 0.2s;
  cursor: pointer;
}

.pc::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--neon), var(--blue));
  opacity: 0;
  transition: opacity 0.2s;
}

.pc:hover { border-color: rgba(0,255,157,0.15); transform: translateY(-2px); }
.pc:hover::before { opacity: 1; }
.pc.featured { border-color: rgba(0,255,157,0.12); }

.pc-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 14px;
}

.pc-num {
  font-family: var(--font-display);
  font-size: 32px;
  font-weight: 800;
  color: rgba(0,255,157,0.1);
  line-height: 1;
  letter-spacing: -0.02em;
}

.pc-links { display: flex; gap: 6px; }

.plnk {
  width: 28px;
  height: 28px;
  border-radius: 6px;
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--brd);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--dim);
  text-decoration: none;
  transition: all 0.15s;
}

.plnk:hover { border-color: var(--neon); color: var(--neon); }

.pc-title {
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: 700;
  color: var(--txt);
  margin-bottom: 8px;
  letter-spacing: -0.02em;
}

.pc-desc {
  font-size: 12px;
  color: var(--sub);
  line-height: 1.65;
  margin-bottom: 14px;
  font-weight: 300;
}

.pc-tags { display: flex; gap: 5px; flex-wrap: wrap; }

.ptag {
  font-family: var(--font-mono);
  font-size: 9px;
  padding: 2px 7px;
  border-radius: 3px;
  background: rgba(77,159,255,0.07);
  color: rgba(77,159,255,0.65);
}

@media (max-width: 640px) {
  .proj-grid { grid-template-columns: 1fr; }
  .section-inner { padding: 0 24px; }
}
</style>