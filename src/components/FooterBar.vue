<template>
  <footer class="footer">
    <div class="footer-line" aria-hidden="true"></div>
    <div class="footer-inner">
      <span class="left">Kristal Fincheira · Fullstack Developer · Santiago, Chile · 2025</span>
      <span class="right">Hecho con Vue.js + ❤️</span>
    </div>
  </footer>
</template>

<style scoped>
.footer { border-top: 1px solid var(--brd); }

.footer-line {
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--neon), var(--pink), transparent);
  opacity: 0.15;
}

.footer-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 18px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.left, .right {
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--dim);
}

@media (max-width: 640px) {
  .footer-inner { padding: 18px 24px; }
}
</style>