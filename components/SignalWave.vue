<template>
  <canvas ref="canvas" class="signal-canvas" />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvas = ref(null)
let animId = null

onMounted(() => {
  const el = canvas.value
  if (!el) return
  const ctx = el.getContext('2d')

  let width, height, time = 0

  const inputs = [
    { speed: 0.02, amp: 30, offset: 0 },
    { speed: 0.03, amp: 22, offset: 100 },
    { speed: 0.015, amp: 38, offset: 200 },
    { speed: 0.04, amp: 15, offset: 50 },
  ]

  function resize() {
    width = el.parentElement?.clientWidth || window.innerWidth
    height = el.parentElement?.clientHeight || window.innerHeight
    el.width = width
    el.height = height
  }

  function draw() {
    ctx.clearRect(0, 0, width, height)
    const cy = height / 2
    const cx = width / 2
    time += 1
    ctx.lineWidth = 1

    inputs.forEach((inp, i) => {
      ctx.beginPath()
      ctx.strokeStyle = `rgba(51, 255, 119, ${0.15 + Math.sin(time * 0.04 + i) * 0.1})`
      for (let x = 0; x < cx; x += 4) {
        const progress = x / cx
        const mergeFactor = 1 - Math.pow(progress, 3)
        const baseWave = Math.sin(x * inp.speed + time * inp.speed + inp.offset) * inp.amp
        const noiseVal = (Math.random() - 0.5) * 20 * mergeFactor
        const y = cy + (baseWave + noiseVal) * mergeFactor + (i - 1.5) * 30 * mergeFactor
        if (x === 0) ctx.moveTo(x, y)
        else ctx.lineTo(x, y)
      }
      ctx.stroke()
    })

    ctx.beginPath()
    ctx.lineWidth = 1.5
    ctx.strokeStyle = 'rgba(51, 255, 119, 0.3)'
    ctx.moveTo(cx, cy)
    ctx.lineTo(width, cy)
    ctx.stroke()

    ctx.beginPath()
    ctx.setLineDash([3, 3])
    ctx.strokeStyle = 'rgba(255,255,255,0.04)'
    ctx.moveTo(cx, 0)
    ctx.lineTo(cx, height)
    ctx.stroke()
    ctx.setLineDash([])

    ctx.beginPath()
    ctx.strokeStyle = 'rgba(51, 255, 119, 0.2)'
    ctx.arc(cx, cy, 4, 0, Math.PI * 2)
    ctx.stroke()

    animId = requestAnimationFrame(draw)
  }

  window.addEventListener('resize', resize)
  resize()
  draw()
})

onUnmounted(() => {
  if (animId) cancelAnimationFrame(animId)
})
</script>

<style scoped>
.signal-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
  opacity: 0.5;
}
</style>
