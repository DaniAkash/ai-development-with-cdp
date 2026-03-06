<template>
  <canvas ref="canvas" class="particle-canvas" />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvas = ref(null)
let animId = null

onMounted(() => {
  const el = canvas.value
  if (!el) return
  const ctx = el.getContext('2d')

  let width, height
  let particles = []

  const colors = [
    'rgba(51, 255, 119, ',
    'rgba(255, 140, 105, ',
    'rgba(60, 70, 90, ',
    'rgba(200, 200, 200, ',
  ]

  function resize() {
    width = el.parentElement?.clientWidth || window.innerWidth
    height = el.parentElement?.clientHeight || window.innerHeight
    el.width = width
    el.height = height
  }

  class Particle {
    constructor(initial = false) {
      this.reset(initial)
    }
    reset(initial = false) {
      const angle = Math.random() * Math.PI * 2
      const distance = initial ? Math.random() * Math.max(width, height) : 0
      this.x = width / 2 + Math.cos(angle) * distance
      this.y = height / 2 + Math.sin(angle) * distance
      this.vx = Math.cos(angle) * (Math.random() * 0.4 + 0.05)
      this.vy = Math.sin(angle) * (Math.random() * 0.4 + 0.05)
      this.size = Math.random() * 1.8 + 0.3
      this.colorBase = colors[Math.floor(Math.random() * colors.length)]
      this.alpha = 0
      this.life = Math.random() * 400 + 150
      this.age = 0
    }
    update() {
      this.x += this.vx
      this.y += this.vy
      this.age++
      this.x += Math.sin(this.age * 0.008) * 0.15
      if (this.age < 60) this.alpha = (this.age / 60) * 0.6
      else if (this.age > this.life - 60) this.alpha = ((this.life - this.age) / 60) * 0.6
      if (this.age >= this.life || this.x < -50 || this.x > width + 50 || this.y < -50 || this.y > height + 50) this.reset()
    }
    draw() {
      ctx.beginPath()
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
      ctx.fillStyle = this.colorBase + this.alpha + ')'
      if (this.colorBase.includes('51, 255, 119')) {
        ctx.shadowBlur = 8
        ctx.shadowColor = 'rgba(51, 255, 119, 0.4)'
      } else {
        ctx.shadowBlur = 0
      }
      ctx.fill()
    }
  }

  function init() {
    resize()
    particles = []
    for (let i = 0; i < 120; i++) particles.push(new Particle(true))
    animate()
  }

  function animate() {
    ctx.fillStyle = 'rgba(10, 10, 15, 0.15)'
    ctx.fillRect(0, 0, width, height)
    particles.forEach(p => { p.update(); p.draw() })
    const gradient = ctx.createRadialGradient(width / 2, height / 2, 0, width / 2, height / 2, width * 0.5)
    gradient.addColorStop(0, 'rgba(51, 255, 119, 0.02)')
    gradient.addColorStop(0.5, 'rgba(10, 10, 15, 0.0)')
    gradient.addColorStop(1, 'rgba(0,0,0,0)')
    ctx.fillStyle = gradient
    ctx.fillRect(0, 0, width, height)
    animId = requestAnimationFrame(animate)
  }

  window.addEventListener('resize', resize)
  init()
})

onUnmounted(() => {
  if (animId) cancelAnimationFrame(animId)
})
</script>

<style scoped>
.particle-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
}
</style>
