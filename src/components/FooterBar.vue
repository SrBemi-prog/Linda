<template>
  <footer class="footer">
    <div class="footer-line" aria-hidden="true"></div>
    <div class="footer-inner">
      <div class="brand-block">
        <div class="brand-row">
          <span class="brand-mark" aria-hidden="true">K</span>
          <span class="brand-name">Kristal<em>.</em></span>
        </div>
        <p class="brand-tag">Fullstack Developer — Santiago, Chile.</p>
      </div>

      <div class="footer-meta">
        <a href="mailto:kfincheira@gmail.com" class="meta-link">kfincheira@gmail.com</a>
        <span class="sep">·</span>
        <a href="https://github.com/Lindakrystal" target="_blank" rel="noopener" class="meta-link">GitHub</a>
        <span class="sep">·</span>
        <a href="https://www.linkedin.com/in/kristal-fincheira-5570a92a8" target="_blank" rel="noopener" class="meta-link">LinkedIn</a>
      </div>

      <div class="copy">© {{ year }} Kristal Fincheira. Diseñado y construido en Vue 3.</div>
    </div>
  </footer>
</template>

<script setup lang="ts">
const year = new Date().getFullYear()
</script>

<style scoped>
.footer { border-top: 1px solid var(--brd); background: rgba(5, 6, 13, 0.5); }

.footer-line {
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(74, 222, 155, 0.35), rgba(122, 167, 232, 0.25), transparent);
  opacity: 0.3;
}

.footer-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 44px 40px 36px;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 32px;
}

.brand-block { display: flex; flex-direction: column; gap: 6px; }

.brand-row { display: inline-flex; align-items: center; gap: 10px; }

.brand-mark {
  display: inline-flex;
  align-items: center; justify-content: center;
  width: 28px; height: 28px;
  border-radius: 8px;
  background: linear-gradient(140deg, rgba(74, 222, 155, 0.18) 0%, rgba(122, 167, 232, 0.12) 100%);
  border: 1px solid rgba(74, 222, 155, 0.3);
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 14px;
  color: var(--neon-soft);
  letter-spacing: -0.02em;
}

.brand-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 18px;
  letter-spacing: -0.03em;
  color: var(--txt);
}
.brand-name em {
  font-style: normal;
  color: var(--neon);
  text-shadow: 0 0 10px rgba(74, 222, 155, 0.5);
}

.brand-tag {
  font-family: var(--font-body);
  font-size: 12.5px;
  color: var(--sub);
  font-weight: 400;
}

.footer-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  justify-content: center;
  font-family: var(--font-body);
  font-size: 12.5px;
  color: var(--dim);
}
.meta-link {
  color: var(--sub);
  text-decoration: none;
  transition: color .2s;
}
.meta-link:hover { color: var(--neon-soft); }
.sep { color: var(--faint); }

.copy {
  font-family: var(--font-body);
  font-size: 11.5px;
  color: var(--dim);
  letter-spacing: 0.01em;
  text-align: right;
}

@media (max-width: 860px) {
  .footer-inner {
    grid-template-columns: 1fr;
    gap: 18px;
    padding: 36px 24px 28px;
    text-align: center;
  }
  .brand-row { justify-content: center; }
  .brand-block { align-items: center; }
  .footer-meta { flex-wrap: wrap; justify-content: center; }
  .copy { text-align: center; }
}
</style>
