<template>
  <header class="navbar" :class="{ scrolled: isScrolled }">
    <div class="navbar-inner">
      <a class="brand" @click="scrollTo('hero')" role="button" tabindex="0">
        <span class="brand-mark" aria-hidden="true">K</span>
        <span class="brand-name">Kristal<em class="brand-dot">.</em></span>
      </a>

      <nav class="nav-links">
        <button @click="scrollTo('sobre-mi')">Sobre mí</button>
        <button @click="scrollTo('skills')">Stack</button>
        <button @click="scrollTo('proyectos')">Proyectos</button>
        <button @click="scrollTo('experiencia')">Experiencia</button>
        <button @click="scrollTo('contacto')">Contacto</button>
      </nav>

      <div class="nav-actions">
        <div class="nav-socials">
          <a href="https://github.com/Lindakrystal" target="_blank" rel="noopener" class="soc-btn" aria-label="GitHub">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/>
            </svg>
          </a>
          <a href="https://www.linkedin.com/in/kristal-fincheira-5570a92a8" target="_blank" rel="noopener" class="soc-btn" aria-label="LinkedIn">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor">
              <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
            </svg>
          </a>
        </div>
        <button class="cta" @click="scrollTo('contacto')">Hablemos</button>
      </div>
    </div>
    <div class="nav-line" aria-hidden="true"></div>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)

function scrollTo(id: string): void {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function onScroll(): void { isScrolled.value = window.scrollY > 40 }
onMounted(()  => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(5, 6, 13, 0.35);
  backdrop-filter: blur(6px);
  transition: background 0.3s, backdrop-filter 0.3s, border-color 0.3s;
  border-bottom: 1px solid transparent;
}

.navbar.scrolled {
  background: rgba(5, 6, 13, 0.82);
  backdrop-filter: blur(18px);
  border-bottom-color: var(--brd);
}

.navbar-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
  height: 68px;
  display: flex;
  align-items: center;
  gap: 40px;
}

/* ── Brand ── */
.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  text-decoration: none;
  user-select: none;
  outline: none;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 8px;
  background: linear-gradient(140deg, rgba(74, 222, 155, 0.18) 0%, rgba(122, 167, 232, 0.12) 100%);
  border: 1px solid rgba(74, 222, 155, 0.3);
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 15px;
  color: var(--neon-soft);
  letter-spacing: -0.02em;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06), 0 0 14px rgba(74, 222, 155, 0.1);
  transition: transform .25s var(--ease-out), box-shadow .25s var(--ease-out);
}

.brand:hover .brand-mark {
  transform: translateY(-1px) rotate(-2deg);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08), 0 0 22px rgba(74, 222, 155, 0.22);
}

.brand-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 19px;
  letter-spacing: -0.03em;
  color: var(--txt);
  white-space: nowrap;
}

.brand-dot {
  font-style: normal;
  color: var(--neon);
  text-shadow: 0 0 10px rgba(74, 222, 155, 0.55);
  margin-left: 1px;
}

/* ── Nav links ── */
.nav-links {
  display: flex;
  gap: 6px;
  flex: 1;
  justify-content: center;
}

.nav-links button {
  background: none;
  border: none;
  padding: 8px 14px;
  border-radius: 8px;
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 500;
  color: var(--sub);
  cursor: pointer;
  letter-spacing: 0.005em;
  transition: color .2s, background .2s;
}

.nav-links button:hover {
  color: var(--txt);
  background: rgba(255, 255, 255, 0.04);
}

/* ── Actions ── */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.nav-socials { display: flex; gap: 6px; }

.soc-btn {
  width: 34px; height: 34px;
  border-radius: 8px;
  border: 1px solid var(--brd);
  background: rgba(255, 255, 255, 0.02);
  display: flex; align-items: center; justify-content: center;
  color: var(--sub);
  text-decoration: none;
  transition: all .2s var(--ease-out);
}

.soc-btn:hover {
  border-color: rgba(74, 222, 155, 0.45);
  color: var(--neon-soft);
  transform: translateY(-1px);
  background: rgba(74, 222, 155, 0.05);
}

.cta {
  padding: 8px 16px;
  border-radius: 8px;
  border: 1px solid rgba(74, 222, 155, 0.35);
  background: rgba(74, 222, 155, 0.08);
  color: var(--neon-soft);
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.005em;
  cursor: pointer;
  transition: all .22s var(--ease-out);
}
.cta:hover {
  transform: translateY(-1px);
  background: rgba(74, 222, 155, 0.14);
  border-color: rgba(74, 222, 155, 0.5);
  box-shadow: 0 6px 18px rgba(74, 222, 155, 0.15);
}

.nav-line {
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(74, 222, 155, 0.4), rgba(122, 167, 232, 0.3), transparent);
  opacity: 0.3;
}

@media (max-width: 860px) {
  .nav-links, .nav-socials { display: none; }
  .navbar-inner { padding: 0 24px; justify-content: space-between; gap: 16px; }
}
</style>
