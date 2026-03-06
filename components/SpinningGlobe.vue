<template>
    <canvas ref="canvas" class="globe-canvas" />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const canvas = ref(null);
let animId = null;

onMounted(() => {
    const el = canvas.value;
    if (!el) return;
    const ctx = el.getContext("2d");

    let width, height, time = 0;
    const radius = 160;
    const meridians = 12;
    const parallels = 8;

    function resize() {
        width = el.parentElement?.clientWidth || window.innerWidth;
        height = el.parentElement?.clientHeight || window.innerHeight;
        el.width = width;
        el.height = height;
    }

    function projectPoint(lat, lon, rotation) {
        const phi = lat;
        const theta = lon + rotation;
        const x = radius * Math.cos(phi) * Math.sin(theta);
        const y = radius * Math.sin(phi);
        const z = radius * Math.cos(phi) * Math.cos(theta);
        const cx = width / 2;
        const cy = height / 2;
        return { x: cx + x, y: cy - y, z };
    }

    function draw() {
        ctx.clearRect(0, 0, width, height);
        time += 0.003;

        const rotation = time;

        // Outer circle
        ctx.beginPath();
        ctx.arc(width / 2, height / 2, radius, 0, Math.PI * 2);
        ctx.strokeStyle = "rgba(51, 255, 119, 0.08)";
        ctx.lineWidth = 1;
        ctx.stroke();

        // Draw meridians (longitude lines)
        for (let i = 0; i < meridians; i++) {
            const lon = (i / meridians) * Math.PI * 2;
            ctx.beginPath();
            let started = false;
            for (let j = -90; j <= 90; j += 2) {
                const lat = (j * Math.PI) / 180;
                const p = projectPoint(lat, lon, rotation);
                const alpha = p.z > 0 ? 0.12 : 0.03;
                if (!started) {
                    ctx.moveTo(p.x, p.y);
                    started = true;
                    ctx.strokeStyle = `rgba(51, 255, 119, ${alpha})`;
                } else {
                    ctx.lineTo(p.x, p.y);
                }
            }
            ctx.strokeStyle = "rgba(51, 255, 119, 0.1)";
            ctx.lineWidth = 0.8;
            ctx.stroke();
        }

        // Draw parallels (latitude lines)
        for (let i = 1; i < parallels; i++) {
            const lat = ((i / parallels) * Math.PI) - Math.PI / 2;
            ctx.beginPath();
            let started = false;
            for (let j = 0; j <= 360; j += 3) {
                const lon = (j * Math.PI) / 180;
                const p = projectPoint(lat, lon, rotation);
                if (!started) {
                    ctx.moveTo(p.x, p.y);
                    started = true;
                } else {
                    ctx.lineTo(p.x, p.y);
                }
            }
            ctx.strokeStyle = "rgba(51, 255, 119, 0.07)";
            ctx.lineWidth = 0.6;
            ctx.stroke();
        }

        // Glow at center
        const gradient = ctx.createRadialGradient(
            width / 2, height / 2, 0,
            width / 2, height / 2, radius
        );
        gradient.addColorStop(0, "rgba(51, 255, 119, 0.03)");
        gradient.addColorStop(1, "rgba(51, 255, 119, 0)");
        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(width / 2, height / 2, radius, 0, Math.PI * 2);
        ctx.fill();

        // Dots at intersections on front face
        for (let i = 0; i < meridians; i++) {
            const lon = (i / meridians) * Math.PI * 2;
            for (let j = 1; j < parallels; j++) {
                const lat = ((j / parallels) * Math.PI) - Math.PI / 2;
                const p = projectPoint(lat, lon, rotation);
                if (p.z > 0) {
                    const alpha = (p.z / radius) * 0.4;
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, 1.2, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(51, 255, 119, ${alpha})`;
                    ctx.fill();
                }
            }
        }

        animId = requestAnimationFrame(draw);
    }

    window.addEventListener("resize", resize);
    resize();
    draw();
});

onUnmounted(() => {
    if (animId) cancelAnimationFrame(animId);
});
</script>

<style scoped>
.globe-canvas {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    pointer-events: none;
    opacity: 0.7;
}
</style>
