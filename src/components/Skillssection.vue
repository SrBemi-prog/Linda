<template>
  <section id="skills" class="section">
    <div class="section-inner">

      <div class="eyebrow">
        <span class="tag">stack tecnológico</span>
        <div class="line"></div>
      </div>

      <div class="skills-grid">
        <div
          v-for="skill in skills"
          :key="skill.name"
          class="sk"
          :class="{ featured: skill.featured }"
        >
          <div class="sk-icon">{{ skill.icon }}</div>
          <div class="sk-name">{{ skill.name }}</div>
          <div v-if="skill.featured" class="sk-badge">principal</div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
interface Skill { name: string; icon: string; featured: boolean }

const skills: Skill[] = [
  { name: 'Vue.js 3',    icon: '🟢', featured: true  },
  { name: 'Node.js',     icon: '🟢', featured: true  },
  { name: 'TypeScript',  icon: '🔵', featured: true  },
  { name: 'PostgreSQL',  icon: '🐘', featured: true  },
  { name: 'React',       icon: '⚛️', featured: false },
  { name: 'Laravel',     icon: '🔴', featured: false },
  { name: 'PHP',         icon: '🐘', featured: false },
  { name: 'MongoDB',     icon: '🍃', featured: false },
  { name: 'Docker',      icon: '🐳', featured: false },
  { name: 'Express',     icon: '⚡', featured: false },
  { name: 'Tailwind',    icon: '🎨', featured: false },
  { name: 'Git',         icon: '🔀', featured: false },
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

.skills-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 10px;
}

.sk {
  background: var(--bg3);
  border: 1px solid var(--brd);
  border-radius: 10px;
  padding: 18px 12px;
  text-align: center;
  transition: all 0.2s;
  cursor: default;
  position: relative;
}

.sk:hover {
  border-color: rgba(0,255,157,0.15);
  transform: translateY(-3px);
}

.sk.featured {
  border-color: rgba(0,255,157,0.15);
  background: rgba(0,255,157,0.03);
}

.sk-icon { font-size: 22px; margin-bottom: 8px; }

.sk-name {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--sub);
  letter-spacing: 0.03em;
}

.sk.featured .sk-name { color: var(--neon); }

.sk-badge {
  position: absolute;
  top: -8px;
  right: 6px;
  font-family: var(--font-mono);
  font-size: 8px;
  color: var(--neon);
  background: var(--bg);
  border: 1px solid rgba(0,255,157,0.2);
  padding: 1px 5px;
  border-radius: 3px;
  letter-spacing: 0.05em;
}

@media (max-width: 900px) { .skills-grid { grid-template-columns: repeat(4, 1fr); } }
@media (max-width: 600px) { .skills-grid { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 640px) { .section-inner { padding: 0 24px; } }
</style>