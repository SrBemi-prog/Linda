<template>
  <section id="proyectos" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">Proyectos</span>
        <div class="line"></div>
        <span class="tag-right">03 / 05</span>
      </div>

      <div class="section-head">
        <h2>Trabajos <span class="acc">seleccionados<em>.</em></span></h2>
        <p class="lede">
          Una muestra de productos en los que he trabajado —
          desde <strong>e-commerce</strong> hasta <strong>APIs internas</strong> y
          <strong>dashboards</strong> para análisis de datos.
        </p>
      </div>

      <div class="proj-grid">
        <article
          v-for="(p, i) in projects"
          :key="p.title"
          class="pc"
          :class="{ featured: p.featured }"
        >
          <div class="pc-top">
            <span class="pc-num">{{ String(i + 1).padStart(2, '0') }}</span>
            <span v-if="p.featured" class="pc-flag">destacado</span>
            <div class="pc-links">
              <a v-if="p.github" :href="p.github" target="_blank" rel="noopener" class="plnk" aria-label="GitHub">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
              </a>
              <a v-if="p.demo" :href="p.demo" target="_blank" rel="noopener" class="plnk" aria-label="Demo">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
              </a>
            </div>
          </div>
          <h3 class="pc-title">{{ p.title }}</h3>
          <p class="pc-impact">{{ p.impact }}</p>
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
  title: string
  impact: string
  description: string
  tags: string[]
  github?: string
  demo?: string
  featured: boolean
}

const projects: Project[] = [
  {
    title: 'E-commerce con pagos en línea',
    impact: 'Plataforma completa con carrito, checkout y panel de administración.',
    description: 'Integración con Stripe, gestión de inventario en tiempo real y panel para el equipo de operaciones. Optimizada para tiempos de carga < 1.5s.',
    tags: ['Vue 3', 'Node.js', 'PostgreSQL', 'Stripe'],
    github: 'https://github.com/Lindakrystal',
    featured: true,
  },
  {
    title: 'API de gestión de tareas',
    impact: 'REST API con autenticación, roles y documentación Swagger.',
    description: 'Endpoints versionados, JWT con refresh tokens, permisos granulares por proyecto y documentación auto-generada para el equipo cliente.',
    tags: ['Node.js', 'Express', 'MongoDB', 'JWT'],
    github: 'https://github.com/Lindakrystal',
    featured: true,
  },
  {
    title: 'Dashboard de analítica',
    impact: 'Visualización de métricas con gráficos interactivos y exportación.',
    description: 'Reportes personalizables, filtros en tiempo real y exportación a CSV. Usado por el equipo comercial para decisiones semanales.',
    tags: ['Vue 3', 'Chart.js', 'Tailwind'],
    github: 'https://github.com/Lindakrystal',
    featured: false,
  },
  {
    title: 'Microservicio de autenticación',
    impact: 'OAuth2, 2FA y manejo seguro de sesiones para múltiples apps.',
    description: 'Servicio independiente que centraliza el login de varias aplicaciones, con Redis para invalidación de tokens y rate-limit.',
    tags: ['Node.js', 'Redis', 'Docker', 'OAuth2'],
    github: 'https://github.com/Lindakrystal',
    featured: false,
  },
]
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
}
.tag-right {
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.12em;
}
.line { flex: 1; height: 1px; background: linear-gradient(90deg, rgba(74, 222, 155, 0.25), transparent); }

.section-head { max-width: 760px; margin-bottom: 48px; }
.section-head h2 {
  font-family: var(--font-display);
  font-size: clamp(28px, 3.5vw, 42px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.15;
  margin-bottom: 16px;
  color: var(--txt);
}
.acc { color: var(--neon-soft); }
.acc em { font-style: normal; color: var(--neon); text-shadow: 0 0 14px rgba(74, 222, 155, 0.5); }
.section-head .lede {
  font-size: 15px;
  color: var(--sub);
  line-height: 1.65;
  font-weight: 400;
  max-width: 620px;
}
.section-head .lede strong { color: var(--txt); font-weight: 500; }

.proj-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.pc {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 14px;
  padding: 28px 26px;
  position: relative;
  overflow: hidden;
  transition: transform .3s var(--ease-out), border-color .3s var(--ease-out), background .3s var(--ease-out), box-shadow .3s var(--ease-out);
  cursor: pointer;
}

.pc::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--neon), var(--blue));
  opacity: 0;
  transition: opacity .3s;
}

.pc:hover {
  border-color: rgba(74, 222, 155, 0.25);
  transform: translateY(-4px);
  background: linear-gradient(165deg, rgba(74, 222, 155, 0.03) 0%, rgba(122, 167, 232, 0.02) 100%), var(--bg3);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
}
.pc:hover::before { opacity: 0.7; }

.pc.featured {
  border-color: rgba(74, 222, 155, 0.22);
  background:
    linear-gradient(165deg, rgba(74, 222, 155, 0.04) 0%, rgba(122, 167, 232, 0.02) 100%),
    var(--bg3);
}

.pc-top {
  display: flex; align-items: center;
  gap: 10px;
  margin-bottom: 18px;
}

.pc-num {
  font-family: var(--font-display);
  font-size: 30px;
  font-weight: 700;
  color: rgba(74, 222, 155, 0.22);
  line-height: 1;
  letter-spacing: -0.03em;
}

.pc-flag {
  font-family: var(--font-body);
  font-size: 9.5px;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 4px;
  background: rgba(74, 222, 155, 0.1);
  color: var(--neon-soft);
  border: 1px solid rgba(74, 222, 155, 0.25);
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

.pc-links { display: flex; gap: 6px; margin-left: auto; }

.plnk {
  width: 30px; height: 30px;
  border-radius: 7px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--brd);
  display: flex; align-items: center; justify-content: center;
  color: var(--dim);
  text-decoration: none;
  transition: all .2s var(--ease-out);
}
.plnk:hover {
  border-color: rgba(74, 222, 155, 0.4);
  color: var(--neon-soft);
  transform: translateY(-1px);
  background: rgba(74, 222, 155, 0.04);
}

.pc-title {
  font-family: var(--font-display);
  font-size: 20px;
  font-weight: 700;
  color: var(--txt);
  margin-bottom: 8px;
  letter-spacing: -0.02em;
  line-height: 1.25;
}

.pc-impact {
  font-family: var(--font-body);
  font-size: 13.5px;
  color: var(--txt-soft);
  line-height: 1.55;
  margin-bottom: 8px;
  font-weight: 500;
}

.pc-desc {
  font-size: 13px;
  color: var(--sub);
  line-height: 1.7;
  margin-bottom: 18px;
  font-weight: 400;
}

.pc-tags { display: flex; gap: 6px; flex-wrap: wrap; }

.ptag {
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 500;
  padding: 3px 9px;
  border-radius: 4px;
  background: rgba(122, 167, 232, 0.08);
  color: rgba(166, 196, 239, 0.85);
  border: 1px solid rgba(122, 167, 232, 0.14);
  letter-spacing: 0.02em;
}

@media (max-width: 640px) {
  .section { padding: 80px 0; }
  .proj-grid { grid-template-columns: 1fr; }
  .section-inner { padding: 0 24px; }
}
</style>
