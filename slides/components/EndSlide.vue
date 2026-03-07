<template>
    <div class="end-slide">
        <div class="end-grid-bg"></div>
        <div class="end-noise"></div>
        <SpinningGlobe />

        <div class="end-layout">
            <header class="end-header">
                <div class="end-header-left">
                    <span class="end-status-dot"></span>
                    <span class="end-header-label"
                        >CDP // SESSION COMPLETE</span
                    >
                </div>
                <span class="end-header-label">2026</span>
            </header>

            <main class="end-main">
                <div class="end-title-wrapper">
                    <h1 class="end-title">THANK<br />YOU</h1>
                    <div class="end-title-line"></div>
                </div>

                <p class="end-connect-label">Let's Connect</p>

                <div class="end-links">
                    <a href="#" class="end-pill">
                        <mdi-web class="end-icon" />
                        daniakash.com
                    </a>
                    <a href="#" class="end-pill end-pill-accent">
                        <mdi-twitter class="end-icon" />
                        @dani_akash_
                    </a>
                    <a href="#" class="end-pill">
                        <span class="end-icon-emoji">🦋</span>
                        @daniakash.com
                    </a>
                </div>
            </main>

            <footer class="end-footer">
                <div class="end-footer-left">
                    <span>AI DRIVEN WEB DEV</span><br />
                    <span>CHROME DEVTOOLS PROTOCOL</span>
                </div>
                <div class="end-coordinate-circle">
                    <div class="end-crosshair-h"></div>
                    <div class="end-crosshair-v"></div>
                </div>
                <div class="end-footer-right">
                    <span>DANI AKASH</span><br />
                    <span>SOFTWARE ENGINEER</span>
                </div>
            </footer>
        </div>
    </div>
</template>

<style scoped>
.end-slide {
    position: absolute;
    inset: 0;
    background: #0a0a0f;
    overflow: hidden;
}

.end-grid-bg {
    position: absolute;
    inset: 0;
    background-image:
        linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
        linear-gradient(180deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
    background-size: 40px 40px;
}

.end-noise {
    position: absolute;
    inset: 0;
    opacity: 0.06;
    pointer-events: none;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
}

.end-layout {
    position: relative;
    z-index: 10;
    width: 100%;
    height: 100%;
    display: grid;
    grid-template-rows: auto 1fr auto;
    pointer-events: none;
}

.end-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 32px;
    font-family: "JetBrains Mono", monospace;
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.35);
}

.end-header-left {
    display: flex;
    align-items: center;
    gap: 10px;
}

.end-header-label {
    font-family: "JetBrains Mono", monospace;
}

.end-status-dot {
    width: 6px;
    height: 6px;
    background: #33ff77;
    border-radius: 50%;
    box-shadow: 0 0 8px #33ff77;
    animation: end-pulse 2s infinite;
}

@keyframes end-pulse {
    0%,
    100% {
        opacity: 1;
    }
    50% {
        opacity: 0.4;
    }
}

.end-main {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    position: relative;
}

.end-title-wrapper {
    text-align: center;
    position: relative;
}

.end-connect-label {
    font-family: "JetBrains Mono", monospace;
    font-size: 14px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #33ff77;
    margin-top: 20px;
    margin-bottom: 0;
}

.end-icon {
    font-size: 16px;
    vertical-align: middle;
    margin-right: 4px;
}

.end-icon-emoji {
    font-size: 14px;
    margin-right: 4px;
}

.end-title {
    font-family: "Outfit", sans-serif;
    font-size: clamp(4rem, 12vw, 10rem);
    font-weight: 900;
    line-height: 0.85;
    letter-spacing: -0.04em;
    color: #fff;
    position: relative;
    z-index: 2;
}

.end-title-line {
    height: 2px;
    background: rgba(255, 255, 255, 0.08);
    position: absolute;
    top: 50%;
    width: 100vw;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 1;
}

.end-links {
    display: flex;
    gap: 12px;
    justify-content: center;
    margin-top: 28px;
    flex-wrap: wrap;
    pointer-events: auto;
}

.end-pill {
    border: 1px solid rgba(255, 255, 255, 0.2);
    padding: 6px 20px;
    border-radius: 50px;
    font-family: "JetBrains Mono", monospace;
    font-weight: 500;
    text-transform: none;
    font-size: 12px;
    color: rgba(255, 255, 255, 0.7);
    text-decoration: none;
    transition: all 0.3s ease;
    letter-spacing: 0.5px;
}

.end-pill:hover {
    background: rgba(255, 255, 255, 0.08);
    color: #fff;
    border-color: rgba(255, 255, 255, 0.4);
}

.end-pill-accent {
    border-color: rgba(51, 255, 119, 0.3);
    color: #33ff77;
}

.end-pill-accent:hover {
    background: rgba(51, 255, 119, 0.08);
    color: #33ff77;
    border-color: #33ff77;
}

.end-footer {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    padding: 24px 32px;
    font-family: "JetBrains Mono", monospace;
    font-size: 9px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.25);
    line-height: 1.6;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.end-footer-right {
    text-align: right;
}

.end-coordinate-circle {
    width: 40px;
    height: 40px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 50%;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    animation: end-spin 30s linear infinite;
}

.end-crosshair-h {
    position: absolute;
    width: 100%;
    height: 1px;
    background: rgba(255, 255, 255, 0.08);
}

.end-crosshair-v {
    position: absolute;
    width: 1px;
    height: 100%;
    background: rgba(255, 255, 255, 0.08);
}

@keyframes end-spin {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}
</style>
