<template>
  <footer v-if="$nav.currentLayout !== 'cover' && $nav.currentLayout !== 'none'" class="slide-footer">
    <span class="footer-label">CDP // PRESENTATION</span>
    <span class="footer-page">{{ $nav.currentPage }} / {{ $nav.total }}</span>
  </footer>
</template>

<style>
.slide-footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 8px 24px;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.2);
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  z-index: 100;
}
</style>
