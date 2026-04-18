<template>
  <section id="experiencia" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">Trayectoria</span>
        <div class="line"></div>
        <span class="tag-right">04 / 05</span>
      </div>

      <div class="section-head">
        <h2>Experiencia <span class="acc">profesional<em>.</em></span></h2>
        <p class="lede">
          Más de 2 años construyendo productos para equipos que necesitan
          <strong>código mantenible</strong> y <strong>tiempos de entrega</strong> realistas.
        </p>
      </div>

      <div class="timeline">
        <div v-for="item in experience" :key="item.role" class="item">
          <div class="item-rail">
            <div class="item-dot"></div>
            <div class="item-line"></div>
          </div>

          <div class="item-date">{{ item.period }}</div>

          <div class="item-body">
            <div class="item-role">{{ item.role }}</div>
            <div class="item-company">{{ item.company }}</div>
            <p class="item-desc">{{ item.description }}</p>
            <ul class="item-points">
              <li v-for="pt in item.points" :key="pt">{{ pt }}</li>
            </ul>
            <div class="item-tags">
              <span v-for="tag in item.tags" :key="tag" class="tag-pill">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Experience {
  role: string
  company: string
  period: string
  description: string
  points: string[]
  tags: string[]
}

const experience: Experience[] = [
  {
    role: 'Fullstack Developer',
    company: 'Empresa XYZ',
    period: '2022 — hoy',
    description: 'Responsable del desarrollo y mantenimiento de aplicaciones web internas usando Vue 3 y Node.js.',
    points: [
      'Diseño e implementación de APIs REST versionadas, con autenticación JWT y documentación Swagger.',
      'Integración con servicios externos (Stripe, SendGrid, S3) y optimización de consultas PostgreSQL.',
      'Refactor de componentes legacy a Vue 3 + TypeScript, reduciendo bugs reportados en ~30%.',
    ],
    tags: ['Vue 3', 'Node.js', 'PostgreSQL', 'Docker', 'TypeScript'],
  },
  {
    role: 'Frontend Developer Jr.',
    company: 'Startup ABC',
    period: '2021 — 2022',
    description: 'Desarrollo de interfaces responsivas y accesibles en colaboración con el equipo de diseño.',
    points: [
      'Construcción de componentes reutilizables siguiendo un design system interno.',
      'Trabajo cercano con diseño (Figma) para implementar estados de error, carga y vacío consistentes.',
      'Mejoras de accesibilidad (WCAG AA) y performance en páginas clave.',
    ],
    tags: ['React', 'TypeScript', 'CSS', 'Figma'],
  },
  {
    role: 'Desarrolladora Web Freelance',
    company: 'Proyectos independientes',
    period: '2020 — 2021',
    description: 'Sitios web y landing pages para pequeños negocios, gestionando el ciclo completo del proyecto.',
    points: [
      'Descubrimiento con el cliente, propuesta visual y entrega en plazos ajustados.',
      'Publicación, configuración de dominio y handoff con documentación de mantenimiento.',
    ],
    tags: ['HTML', 'CSS', 'JavaScript', 'WordPress'],
  },
]
</script>

<style scoped>
.section { border-bottom: 1px solid var(--brd); padding: 120px 0; }
.section-inner { max-width: 960px; margin: 0 auto; padding: 0 40px; }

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

.section-head { max-width: 680px; margin-bottom: 56px; }
.section-head h2 {
  font-family: var(--font-display);
  font-size: clamp(28px, 3.5vw, 42px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.15;
  margin-bottom: 14px;
  color: var(--txt);
}
.acc { color: var(--neon-soft); }
.acc em { font-style: normal; color: var(--neon); text-shadow: 0 0 14px rgba(74, 222, 155, 0.5); }
.section-head .lede {
  font-size: 15px;
  color: var(--sub);
  line-height: 1.65;
  font-weight: 400;
}
.section-head .lede strong { color: var(--txt); font-weight: 500; }

/* Timeline */
.timeline { display: flex; flex-direction: column; }

.item {
  display: grid;
  grid-template-columns: 28px 140px 1fr;
  gap: 24px;
  padding: 8px 0 40px;
  position: relative;
}
.item:last-child { padding-bottom: 0; }
.item:last-child .item-line { display: none; }

.item-rail { position: relative; display: flex; justify-content: center; padding-top: 6px; }
.item-dot {
  width: 11px; height: 11px;
  border-radius: 50%;
  background: var(--bg);
  border: 2px solid var(--neon);
  box-shadow: 0 0 10px rgba(74, 222, 155, 0.45);
  z-index: 1;
}
.item-line {
  position: absolute;
  top: 18px; bottom: -8px;
  width: 1px;
  background: linear-gradient(180deg, rgba(74, 222, 155, 0.25), rgba(74, 222, 155, 0.04));
}

.item-date {
  font-family: var(--font-body);
  font-size: 12px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.04em;
  padding-top: 4px;
}

.item-role {
  font-family: var(--font-display);
  font-size: 20px;
  font-weight: 700;
  color: var(--txt);
  margin-bottom: 3px;
  letter-spacing: -0.02em;
  line-height: 1.2;
}
.item-company {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 500;
  color: var(--neon-soft);
  margin-bottom: 14px;
  letter-spacing: 0.01em;
}
.item-desc {
  font-size: 14px;
  color: var(--txt-soft);
  line-height: 1.65;
  font-weight: 400;
  margin-bottom: 12px;
  max-width: 640px;
}

.item-points {
  list-style: none;
  margin-bottom: 16px;
  max-width: 640px;
}
.item-points li {
  position: relative;
  padding-left: 18px;
  font-size: 13.5px;
  color: var(--sub);
  line-height: 1.65;
  margin-bottom: 6px;
  font-weight: 400;
}
.item-points li::before {
  content: '';
  position: absolute;
  left: 0; top: 9px;
  width: 8px; height: 1px;
  background: rgba(74, 222, 155, 0.45);
}

.item-tags { display: flex; flex-wrap: wrap; gap: 6px; }
.tag-pill {
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 500;
  padding: 3px 9px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--brd);
  color: var(--sub);
  letter-spacing: 0.02em;
}

@media (max-width: 640px) {
  .section { padding: 80px 0; }
  .section-inner { padding: 0 24px; }
  .item { grid-template-columns: 22px 1fr; gap: 16px; }
  .item-date { grid-column: 2; padding-top: 0; margin-bottom: 8px; order: -1; }
  .item-body { grid-column: 2; }
}
</style>
