<template>
  <section id="skills" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">Stack</span>
        <div class="line"></div>
        <span class="tag-right">02 / 05</span>
      </div>

      <div class="section-head">
        <h2>Tecnologías que uso <span class="acc">día a día<em>.</em></span></h2>
        <p class="lede">
          Herramientas probadas en producción. Priorizo un stack que me permita
          <strong>entregar rápido</strong> sin sacrificar mantenibilidad.
        </p>
      </div>

      <div class="skills-grid">
        <div
          v-for="skill in skills"
          :key="skill.name"
          class="sk"
          :class="{ featured: skill.featured, core: skill.core }"
        >
          <div class="sk-icon">{{ skill.icon }}</div>
          <div class="sk-name">{{ skill.name }}</div>
          <div class="sk-level">{{ skill.level }}</div>
          <div v-if="skill.core" class="sk-badge">core</div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
interface Skill { name: string; icon: string; level: string; featured: boolean; core?: boolean }

const skills: Skill[] = [
  { name: 'Vue 3',       icon: '🟢', level: 'avanzado',    featured: true,  core: true },
  { name: 'TypeScript',  icon: '🔵', level: 'avanzado',    featured: true  },
  { name: 'Node.js',     icon: '🟢', level: 'avanzado',    featured: true  },
  { name: 'PostgreSQL',  icon: '🐘', level: 'intermedio',  featured: true  },
  { name: 'React',       icon: '⚛️', level: 'intermedio',  featured: false },
  { name: 'Tailwind',    icon: '🎨', level: 'avanzado',    featured: false },
  { name: 'Express',     icon: '⚡', level: 'avanzado',    featured: false },
  { name: 'Laravel',     icon: '🔴', level: 'intermedio',  featured: false },
  { name: 'MongoDB',     icon: '🍃', level: 'intermedio',  featured: false },
  { name: 'Docker',      icon: '🐳', level: 'básico',      featured: false },
  { name: 'Git',         icon: '🔀', level: 'avanzado',    featured: false },
  { name: 'REST APIs',   icon: '🔌', level: 'avanzado',    featured: false },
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

.skills-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 12px;
}

.sk {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 12px;
  padding: 20px 14px 16px;
  text-align: center;
  transition: transform .25s var(--ease-out), border-color .25s var(--ease-out), background .25s var(--ease-out), box-shadow .25s var(--ease-out);
  cursor: default;
  position: relative;
}

.sk:hover {
  border-color: rgba(74, 222, 155, 0.25);
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.02);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.25);
}

.sk.featured {
  border-color: rgba(74, 222, 155, 0.2);
  background:
    linear-gradient(160deg, rgba(74, 222, 155, 0.04) 0%, rgba(122, 167, 232, 0.02) 100%),
    var(--bg3);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.03);
}
.sk.featured:hover { border-color: rgba(74, 222, 155, 0.4); }

.sk.core {
  border-color: rgba(74, 222, 155, 0.45);
  background:
    linear-gradient(160deg, rgba(74, 222, 155, 0.12) 0%, rgba(122, 167, 232, 0.04) 100%),
    var(--bg3);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.06),
    0 0 0 1px rgba(74, 222, 155, 0.1),
    0 12px 30px rgba(74, 222, 155, 0.06);
}
.sk.core:hover { border-color: rgba(74, 222, 155, 0.6); }
.sk.core .sk-name { color: var(--neon); }

.sk-icon { font-size: 22px; margin-bottom: 10px; filter: grayscale(0.1); }

.sk-name {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 600;
  color: var(--txt);
  letter-spacing: -0.005em;
  margin-bottom: 2px;
}
.sk.featured .sk-name { color: var(--neon-soft); }

.sk-level {
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 500;
  color: var(--dim);
  letter-spacing: 0.04em;
}

.sk-badge {
  position: absolute;
  top: -8px; right: 8px;
  font-family: var(--font-body);
  font-size: 9px;
  font-weight: 600;
  color: var(--neon-soft);
  background: var(--bg);
  border: 1px solid rgba(74, 222, 155, 0.35);
  padding: 2px 7px;
  border-radius: 4px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

@media (max-width: 900px) { .skills-grid { grid-template-columns: repeat(4, 1fr); } }
@media (max-width: 600px) { .skills-grid { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 640px) {
  .section { padding: 80px 0; }
  .section-inner { padding: 0 24px; }
}
</style>
