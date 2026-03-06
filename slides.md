---
theme: default
title: AI Driven Web Development with CDP
author: Dani Akash
colorSchema: dark
transition: slide-left
fonts:
  sans: Outfit
  mono: JetBrains Mono
drawings:
  persist: false
duration: 35min
---

<!-- SLIDE 1: COVER -->

<div class="cover-slide noise-overlay">
  <ParticleBackground />
  <div class="cover-content crosshair-frame">
    <div class="cover-meta">
      <span class="badge">LIVE</span>
      <span class="status-dot" style="margin-left: 12px;"></span>
    </div>
    <h1 class="cover-title">
      AI Driven<br/>Web Development
    </h1>
    <p class="cover-subtitle">with Chrome DevTools Protocol</p>
    <div class="cover-footer-data">
      <span class="data-label">SESSION</span>
      <span class="data-value" style="margin-left: 8px;">ACTIVE</span>
      <span style="margin: 0 16px; color: rgba(255,255,255,0.1);">|</span>
      <span class="data-label">PROTOCOL</span>
      <span class="data-value" style="margin-left: 8px;">CDP v1.3</span>
    </div>
  </div>
</div>

<style>
.cover-slide {
  position: absolute;
  inset: 0;
  background: #0a0a0f;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.cover-content {
  position: relative;
  z-index: 10;
  text-align: center;
  padding: 60px;
}
.cover-meta {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 40px;
}
.cover-title {
  font-family: 'Outfit', sans-serif;
  font-size: 4.2em;
  font-weight: 900;
  line-height: 1.05;
  letter-spacing: -0.03em;
  color: #ffffff;
  margin: 0;
}
.cover-subtitle {
  font-family: 'JetBrains Mono', monospace;
  font-size: 1.1em;
  color: #33ff77;
  margin-top: 16px;
  letter-spacing: 2px;
}
.cover-footer-data {
  margin-top: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>

<!--
Welcome everyone! Today we're going to explore how Chrome DevTools Protocol can supercharge your AI-driven development workflow.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# About Me

<div style="margin-top: 40px;">

<div v-click style="margin-bottom: 32px;">
  <h3 style="margin-bottom: 8px;">Dani Akash</h3>
  <p style="color: #888; font-size: 0.95em;">Software Engineer & AI Enthusiast</p>
</div>

<div v-click style="margin-bottom: 24px;">
  <p style="font-size: 1.05em; line-height: 1.7; max-width: 600px;">
    Building tools that bridge the gap between AI agents and the real browser. Passionate about developer experience and automation.
  </p>
</div>

</div>

<!--
Quick intro about myself before we dive into the technical content.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# My Work

<div style="margin-top: 32px; display: grid; grid-template-columns: 1fr 1fr; gap: 32px;">

<div v-click class="project-card">
  <div class="project-number">01</div>
  <h3>Project One</h3>
  <p style="color: #999; font-size: 0.9em; margin-top: 8px;">
    Building AI-powered development tools that understand and interact with web applications through the browser.
  </p>
</div>

<div v-click class="project-card">
  <div class="project-number">02</div>
  <h3>Project Two</h3>
  <p style="color: #999; font-size: 0.9em; margin-top: 8px;">
    Creating seamless integrations between AI coding agents and browser automation protocols.
  </p>
</div>

</div>

<style>
.project-card {
  padding: 28px;
  border: 1px solid rgba(255,255,255,0.08);
  background: rgba(255,255,255,0.02);
  position: relative;
}
.project-number {
  font-family: 'Outfit', sans-serif;
  font-size: 3em;
  font-weight: 900;
  color: rgba(51, 255, 119, 0.12);
  position: absolute;
  top: 12px;
  right: 20px;
  line-height: 1;
}
</style>

<!--
Two projects that are central to what I do - both involve connecting AI with the browser.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# Fun Questions

<div style="margin-top: 24px;">

<ul class="question-list">
  <li v-click>Who is currently using AI agents to code?</li>
  <li v-click>Who can <span style="color: #ff8c69; font-weight: 700;">only</span> code with AI agents?</li>
  <li v-click>Who thinks they make development <span style="color: #ff8c69; font-weight: 700;">harder</span>?</li>
  <li v-click>Anyone using it to <span style="color: #33ff77; font-weight: 700;">design</span>?</li>
</ul>

</div>

<div v-click style="margin-top: 40px; padding: 16px 24px; border-left: 2px solid #33ff77; background: rgba(51, 255, 119, 0.04);">
  <p style="font-size: 0.95em; color: #ccc;">
    No matter where you are on this spectrum, what we'll cover today will level up your workflow.
  </p>
</div>

<!--
Let's get a feel for the room. Raise your hands!

[click] Who uses AI agents?
[click] Who can only code with them?
[click] Who thinks they're harder?
[click] Anyone designing with AI?
[click] Great - today's talk helps everyone here.
-->

---
layout: center
class: grid-bg noise-overlay
---

<div style="text-align: center;">
  <p class="data-label" style="margin-bottom: 16px; font-size: 13px;">NEXT UP</p>
  <h1 style="font-size: 2.8em; margin-bottom: 16px;">MCPs & Skills</h1>
  <p style="color: #888; font-size: 1.1em;">Who likes using MCPs and Skills<br/>in your agents?</p>
</div>

<!--
Transition to the core technical content. MCPs and Skills are the building blocks of what we're going to explore.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# What's an MCP?

<SignalWave />

<div style="position: relative; z-index: 10; margin-top: 20px;">

<div v-click style="padding: 20px 28px; border: 1px solid rgba(51, 255, 119, 0.2); background: rgba(51, 255, 119, 0.04); margin-bottom: 32px;">
  <p style="font-size: 1.2em; font-weight: 500;">
    A way to let agents know <span style="color: #33ff77; font-weight: 700;">what tools are available</span> for it to use
  </p>
</div>

<div v-click style="display: flex; align-items: center; justify-content: center; gap: 16px; flex-wrap: wrap; margin-top: 32px;">
  <div class="flow-box"><span style="color: #ff8c69;">AI Agent</span></div>
  <span class="flow-arrow">&larr;&rarr;</span>
  <div class="flow-box"><span style="color: #33ff77;">MCP Server</span></div>
  <span class="flow-arrow">&larr;&rarr;</span>
  <div class="flow-box"><span style="color: #e0e0e0;">Browser / Tools</span></div>
</div>

</div>

<!--
MCP stands for Model Context Protocol. Think of it as the bridge that tells your AI agent what it can interact with.

[click] Simple definition - it's a tool discovery mechanism.

[click] Here's the flow: Agent talks to MCP server, which connects to actual tools like the browser.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# What's a Skill?

<div style="margin-top: 28px;">

<div v-click style="padding: 20px 28px; border: 1px solid rgba(255, 140, 105, 0.2); background: rgba(255, 140, 105, 0.04); margin-bottom: 36px;">
  <p style="font-size: 1.2em; font-weight: 500;">
    A way to let the agent know <span style="color: #ff8c69; font-weight: 700;">how to effectively use</span> a tool
  </p>
</div>

<div v-click style="display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-top: 24px;">

  <div style="padding: 24px; border: 1px solid rgba(51, 255, 119, 0.15); text-align: center;">
    <p class="data-label" style="margin-bottom: 12px;">MCP</p>
    <p style="font-size: 1.4em; font-weight: 700; color: #33ff77;">"What tools exist"</p>
    <p style="color: #666; font-size: 0.85em; margin-top: 8px;">Tool discovery & availability</p>
  </div>

  <div style="padding: 24px; border: 1px solid rgba(255, 140, 105, 0.15); text-align: center;">
    <p class="data-label" style="margin-bottom: 12px;">SKILL</p>
    <p style="font-size: 1.4em; font-weight: 700; color: #ff8c69;">"How to use them"</p>
    <p style="color: #666; font-size: 0.85em; margin-top: 8px;">Usage patterns & best practices</p>
  </div>

</div>

</div>

<!--
If MCP tells the agent WHAT tools exist, Skills tell it HOW to use them effectively.

[click] Simple one-liner definition.

[click] Think of it this way - MCP is the menu, Skills are the recipes.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# Installing the MCP

<div style="margin-top: 36px;">

<p v-click style="color: #888; margin-bottom: 20px;">One command to get Chrome DevTools MCP running:</p>

<div v-after class="terminal" style="font-size: 1.1em;">
  <span class="terminal-prompt">$</span>
  <span class="terminal-text"> npx -y chrome-devtools-mcp@latest</span>
</div>

<div v-click style="margin-top: 40px;">
  <p style="color: #888; margin-bottom: 12px;">That's it. This starts an MCP server that speaks Chrome DevTools Protocol.</p>
  <p style="color: #555; font-size: 0.85em; font-family: 'JetBrains Mono', monospace;">
    Connects to Chrome on debugging port 9222
  </p>
</div>

</div>

<!--
Installation is dead simple - one npx command and you're running.

[click] This single command starts an MCP server that knows how to talk to Chrome through the DevTools Protocol.

[click] It connects to Chrome's debugging port - that's port 9222 by default.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# Connecting to Claude

<p style="color: #888; margin-top: 28px;">Drop this in your <code>.mcp.json</code> config:</p>

```json {all|3|4|5|6-8|all}
{
  "mcpServers": {
    "chrome-devtools-mcp": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"],
      "env": {
        "CHROME_DEBUGGING_PORT": "9222"
      }
    }
  }
}
```

<!--
Here's the config that connects Claude to the MCP server.

[click] The .mcp.json file is where Claude looks for MCP configurations.

[click] We name our server "chrome-devtools-mcp"
[click] The command is npx
[click] With the args to install and run the latest version
[click] And we set the Chrome debugging port
[click] That's the complete configuration.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# Installing Skills

<div style="margin-top: 32px;">

<div v-click style="margin-bottom: 28px;">
  <p style="font-size: 1.1em; margin-bottom: 16px;">
    I personally like <span style="color: #33ff77; font-weight: 700;">skills.sh</span>
  </p>
  <p style="color: #888;">Find the Chrome CDP skills and install them into your agent.</p>
</div>

<div v-click style="margin-top: 32px;">
  <div class="terminal">
    <p style="margin-bottom: 8px;"><span class="terminal-prompt">></span> <span class="terminal-text">Browse skills.sh</span></p>
    <p style="margin-bottom: 8px;"><span class="terminal-prompt">></span> <span class="terminal-text">Find "Chrome DevTools" skills</span></p>
    <p><span class="terminal-prompt">></span> <span class="terminal-text">Install into your project</span></p>
  </div>
</div>

<div v-click style="margin-top: 32px; padding: 16px 24px; border-left: 2px solid #ff8c69; background: rgba(255, 140, 105, 0.04);">
  <p style="font-size: 0.95em; color: #ccc;">
    Skills give the agent context on <em>how</em> to effectively use the Chrome DevTools MCP -
    what commands to run, what patterns to follow, what to watch out for.
  </p>
</div>

</div>

<!--
skills.sh is a great resource for finding pre-built skills.

[click] Just browse, find the Chrome skills, and install.

[click] Three simple steps.

[click] The skills give your agent the "how-to" knowledge for working with Chrome DevTools.
-->

---
layout: default
class: grid-bg noise-overlay crosshair-frame
---

# MCP + Skill = Full Browser Control

<div style="margin-top: 24px;">

<div v-click style="text-align: center; margin-bottom: 36px;">
  <p style="font-size: 1.3em; font-weight: 600;">
    When you combine MCP + Skill, your agent gets <span style="color: #33ff77;">full access</span> over the Chrome browser
  </p>
</div>

<div v-click style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 24px;">
  <div class="capability-card">
    <div class="cap-icon" style="color: #33ff77;">&#9679;</div>
    <p class="cap-title">Navigate</p>
    <p class="cap-desc">Open pages, click elements, fill forms</p>
  </div>
  <div class="capability-card">
    <div class="cap-icon" style="color: #ff8c69;">&#9679;</div>
    <p class="cap-title">Inspect</p>
    <p class="cap-desc">Read DOM, check console, network requests</p>
  </div>
  <div class="capability-card">
    <div class="cap-icon" style="color: #ffff99;">&#9679;</div>
    <p class="cap-title">Debug</p>
    <p class="cap-desc">Screenshots, performance, accessibility</p>
  </div>
</div>

<div v-click style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 16px;">
  <div class="capability-card">
    <div class="cap-icon" style="color: #c79fef;">&#9679;</div>
    <p class="cap-title">Test</p>
    <p class="cap-desc">Visual regression, Lighthouse audits</p>
  </div>
  <div class="capability-card">
    <div class="cap-icon" style="color: #98fb98;">&#9679;</div>
    <p class="cap-title">Automate</p>
    <p class="cap-desc">Workflows, scraping, monitoring</p>
  </div>
  <div class="capability-card">
    <div class="cap-icon" style="color: #7fffd4;">&#9679;</div>
    <p class="cap-title">Design</p>
    <p class="cap-desc">Live preview, iterate on UI in real-time</p>
  </div>
</div>

</div>

<style>
.capability-card {
  padding: 20px;
  border: 1px solid rgba(255,255,255,0.06);
  background: rgba(255,255,255,0.02);
  text-align: center;
}
.cap-icon {
  font-size: 12px;
  margin-bottom: 8px;
}
.cap-title {
  font-weight: 700;
  font-size: 1em;
  margin-bottom: 4px;
}
.cap-desc {
  color: #777;
  font-size: 0.78em;
  line-height: 1.4;
}
</style>

<!--
This is where the magic happens.

[click] MCP gives the agent the tools, Skills tell it how to use them.

[click] Navigate, inspect, debug...

[click] Test, automate, and even design - all through your AI agent talking to Chrome.
-->

---
layout: center
class: noise-overlay
---

<div style="text-align: center; position: relative;">
  <ParticleBackground />
  <div style="position: relative; z-index: 10;">
    <h1 style="font-size: 3em; margin-bottom: 16px;">Thank You</h1>
    <p style="color: #33ff77; font-family: 'JetBrains Mono', monospace; font-size: 0.95em; letter-spacing: 1px;">
      [ SESSION_COMPLETE ]
    </p>
    <div style="margin-top: 40px; display: flex; gap: 24px; justify-content: center;">
      <span class="badge">@DaniAkash</span>
    </div>
  </div>
</div>

<!--
Thanks for attending! Let's connect and build amazing things with AI and the browser.
-->
