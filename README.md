<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Xingling Wang (@shisisishi) — Hardware × Edge AI × Multi-Agent Systems" src="./assets/hero-light.svg" width="100%">
  </picture>
</div>

<p align="center">
  <a href="https://shisisishi.github.io/"><img src="https://img.shields.io/badge/Portfolio-shisisishi.github.io-0969da?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://space.bilibili.com/3747589977542186"><img src="https://img.shields.io/badge/Bilibili-%E5%8D%81%E5%9B%9B%E5%9B%9B%E5%8D%81%E6%9F%BF%E5%AD%90-24292f?style=flat-square&logo=bilibili&logoColor=00a1d6" alt="Bilibili"></a>
  <a href="https://www.youtube.com/@xinglingwang-o8r"><img src="https://img.shields.io/badge/YouTube-%40xinglingwang--o8r-24292f?style=flat-square&logo=youtube&logoColor=ff0000" alt="YouTube"></a>
  <a href="https://x.com/shisisisshizi"><img src="https://img.shields.io/badge/X-%40shisisisshizi-24292f?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.xiaohongshu.com/user/profile/5fb796950000000001003b3c"><img src="https://img.shields.io/badge/Xiaohongshu-%E5%8D%81%E5%9B%9B%E5%9B%9B%E5%8D%81%E6%9F%BF%E5%AD%90-24292f?style=flat-square&logo=xiaohongshu&logoColor=ff2442" alt="Xiaohongshu"></a>
  <a href="https://gitee.com/shisisishi"><img src="https://img.shields.io/badge/Gitee-shisisishi-24292f?style=flat-square&logo=gitee&logoColor=c71d23" alt="Gitee"></a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg">
    <img alt="Key Engineering Milestones and Metrics" src="./assets/metrics-light.svg" width="100%">
  </picture>
</div>

---

### Builder Snapshot

- **Hardware-to-Agent Full Stack:** Undergraduate in **Automation (Intelligent Systems & Smart Manufacturing, English Honors Track)** at **Beijing Jiaotong University (BJTU)**, shipping end-to-end across custom 2-layer STM32 PCBs, on-device smart-glasses vision & speech, and local-first multi-agent infrastructure.
- **Verified Shipping Velocity:** Shipped [`wechat-agent-bridge`](https://github.com/shisisishi/wechat-agent-bridge) to **67★ / 23 forks / 7 releases** (delivered Apple Silicon macOS support in 3 days after Issue `#2`, indexed on [Glama MCP](https://glama.ai/mcp/servers/shisisishi/wechat-agent-bridge) & [SkillsLLM](https://skillsllm.com/skill/wechat-agent-bridge)), won **1st Prize** at Rebuild-Z × GEIA 48h Embodied AI Hackathon, cleared **5/5** BNGU RoboMaster tracks, and scaled multi-platform creator channels (**`十四四十柿子`**) to **29.5K+** peak video views.
- **Open Collaboration:** Embodied AI & hard-tech founding teams, edge-AI wearables & BCI prototypes, deterministic MCP / agent tooling, robotics hackathons, and university research labs.

---

### Flagship Systems & Shipped Products

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shisisishi/wechat-agent-bridge">WeChat + QQ + WeCom Agent Bridge v3.2</a> &nbsp;<code>OSS · 67★ / 23⑂</code></h4>
      <p>Local-first, strictly read-only 3-in-1 IM todo workbench and <b>14-tool MCP server</b> for Windows &amp; macOS (Apple Silicon). Overhauled storage &amp; UI engine achieved <b>30×–1000×+</b> speedups, 6 synced skins, pure-Python SQLCipher 4 reader, and an isolated SSE mobile PWA.</p>
      <sub><b>Stack:</b> Python · PySide6 · SQLite WAL · MCP · PWA &nbsp;|&nbsp; <a href="https://shisisishi.github.io/wechat-agent-bridge/">Site ↗</a> · <a href="https://glama.ai/mcp/servers/shisisishi/wechat-agent-bridge">Glama ↗</a> · <a href="https://youtu.be/E8_KDKB92Hk">Demo ↗</a></sub>
    </td>
    <td width="50%" valign="top">
      <h4>VISION ONE / Social Lens &amp; Memory eXe v1.1.0 &nbsp;<code>Edge AI · XR · 1st Prize</code></h4>
      <p><b>Rebuild-Z × GEIA 48h 1st Prize</b> wearable AI memory system spanning <b>RayNeo X3 Pro</b>, <b>VITURE XR</b>, <b>AIMB-G7</b>, and <b>Linker Hand O6</b> (1 Mbps PCAN 6-DoF teleop). Runs <b>~20 ms</b> on-device ONNX face engine (zero raw images persisted), X3 voice v3 cutting WER <b>23.21% → 11.51%</b> (2,200 replays, <b>166–186 ms</b> latency), <code>1440×1080 @ 25–28 FPS</code> cast, and approved <b>Memory eXe v1.1.0</b> Mini-Program (39/39 tests).</p>
      <sub><b>Stack:</b> ONNX Runtime · InsightFace · Zipformer INT8 · Android · CAN-Bus · WeChat Mini-Program</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Embedded PCB &amp; Robotics Control Stack &nbsp;<code>Hardware · STM32 · CV</code></h4>
      <p><b>C1 Mainboard P1.2</b> (<code>98×96 mm</code> 2-layer STM32F103 + DRV8701E PCB, 0 ERC/DRC, 83.2% JLC Basic SMD, manufactured), <b>NUETIAC-2027</b> (STM32F407 + 6× CAN steppers + 6-color cylinder CV <code>55/55</code> / <code>3.2 px</code> error), <b>J.A.R.V.I.S. BCI × SO-101</b> (<code>3.41 ms</code> EEG/EMG DSP, 15/15 ERC + 12/12 fault tests), plus <a href="https://github.com/shisisishi/stm32-learning-notes"><code>stm32-learning-notes</code></a> (1★), <a href="https://github.com/shisisishi/vision-assessment"><code>vision-assessment</code></a> (<code>1.3 ms/frame</code> armor CV, <code>0.81 px</code> calib, 490/490 serial frames), and <a href="https://github.com/shisisishi/esp32-mg90s"><code>esp32-mg90s</code></a>.</p>
      <sub><b>Stack:</b> STM32F1/F4/G4 · KiCad / EasyEDA · CAN · PID · OpenCV · AprilTag</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Multi-Agent &amp; DevTools Infrastructure &nbsp;<code>Systems · MCP · Perf</code></h4>
      <p>Open-source Windows multi-instance &amp; quota tools (<a href="https://github.com/shisisishi/ai-multi-cockpit"><code>ai-multi-cockpit</code></a> &amp; <a href="https://github.com/shisisishi/antigravity-multi-windows"><code>antigravity-multi-windows</code></a> with native SID isolation, DPAPI vault &amp; SQLite WAL hot sync), <b>Token Ledger</b> parallel SQLite/Protobuf scanner (<b>21×–23×</b> faster across 40 DBs / 2.25 GB / 5.48B tokens, <code>293.8×</code> fewer queries, 0 drift), and <b>Self-Evolver + Persistent Mode</b> lifecycle hooks (mined 150 sessions → 20 instincts, 6 <code>PreToolUse</code> guardrails, 21/21 tests).</p>
      <sub><b>Stack:</b> Node.js ESM · Python · SQLite WAL · Win32 / DPAPI · MCP · Lifecycle Hooks</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>HeadCamPilot &amp; Real-Time Device Control &nbsp;<code>HCI · Computer Use</code></h4>
      <p><b>HeadCamPilot</b> turns an iOS head-cam into a Windows virtual webcam &amp; egocentric hand-gesture controller (<b>6.69M</b> Monte Carlo frames; Fitts Hit% <b>1.3% → 91.3% / 96.0%</b>, pinch-slip <code>70.0 → 6.1 px</code>, <code>0.00/min</code> Midas clicks, <b>88.9%</b> ego rejection, <b>46.06 FPS</b> real MediaPipe E2E). Paired with <b>USB Phone Publisher v2.1 + Phone Dev Studio</b> (<code>1.0 ms</code> ADB discovery, <b>&lt;5 ms</b> RAM H.264 snapshots, <b>&lt;50 ms</b> offline voice actions) &amp; native Rust <b>DeskDive</b> (<b>&lt;6 ms</b> DXGI capture).</p>
      <sub><b>Stack:</b> OpenCV · MediaPipe · Rust · PyAV · scrcpy · Faster-Whisper · FastMCP</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Creative Engineering, 3D Worlds &amp; Indie Games &nbsp;<code>3D · Games · Media</code></h4>
      <p><b>6 Douyin Mini-Site H5/Three.js games</b> (submitted <i>StickRush</i> + uploaded 3D draft <i>cream-studio</i>, 0 missing CJK glyphs, dual-DPR QA), <b>BJTU 1:2 OSM 3D Campus Island</b> (<code>1.68 MiB</code> GLB, 25,248 tris, WowLand 554 plays), <code>suotou_engine</code> (ONNX + DIS optical-flow zero-border head-lock), native <b>3840×3840 60fps</b> Blender 5.2 MV (<a href="https://www.bilibili.com/video/BV1AgmZzBEiF/"><code>BV1AgmZzBEiF</code></a>), plus <a href="https://github.com/shisisishi/pip-pixel-quest"><code>pip-pixel-quest</code></a> and <a href="https://github.com/shisisishi/debate-notes"><code>debate-notes</code></a> (2★, Electron + React + SQLite).</p>
      <sub><b>Links:</b> <a href="https://shisisishi.github.io/pip-pixel-quest/">Play Pip Quest ↗</a> · <a href="https://shisisishi.github.io/persistence-of-memory/">3D Scene ↗</a> · <a href="https://shisisishi.github.io/project-showcase/">Archive ↗</a></sub>
    </td>
  </tr>
</table>

---

### Hardware & Bench Proof

<table width="100%">
  <tr>
    <td width="27%" align="center" valign="top">
      <img src="./assets/hw-c1-mainboard-pcb.jpg" alt="C1 Mainboard P1.2 — 98×96 mm 2-layer STM32F103 PCB 3D Render" width="100%">
      <br>
      <sub><b>C1 Mainboard P1.2</b> · 98×96 mm 2-layer STM32F103 PCB · 0 ERC/DRC · 83.2% JLC Basic SMT</sub>
    </td>
    <td width="73%" align="center" valign="top">
      <img src="./assets/hw-stm32-bench.jpg" alt="STM32F103 CAN 500 kbps motor rig, 115200 bps dual-board UART/OLED, and 4× encoder 119.1–119.9 rpm PID bench" width="100%">
      <br>
      <sub><b>STM32F103 Bench Bring-Up</b> · CAN 500 kbps motor rig · 115.2 kbps dual-board UART/OLED · 4× quadrature encoder (2,496 counts/rev) 119.1–119.9 rpm closed-loop PID</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="./assets/hw-pcb-vision-cad.jpg" alt="BNGU 5-Track Proof: Soldered 96×70 mm PCB, 61-part SolidWorks self-locking gripper, 0.81 px calibration, and 1.3 ms/frame AprilTag pose" width="100%">
      <br>
      <sub><b>BNGU RoboMaster All-5-Track Hardware · CAD · Vision Proof</b> · Soldered &amp; lit 96×70 mm PCB (69× LEDs, 0/92 DRC) · 61-part SolidWorks self-locking gripper (0 interference) · 0.81 px RMS calibration · 1.3 ms/frame AprilTag 6-DoF pose across 1,137 frames</sub>
    </td>
  </tr>
</table>

---

### Technical Capability Matrix

| Layer | Core Stack & Engineering Tooling |
| :--- | :--- |
| **Hardware & Embedded** | `C (C99)` · `STM32F103 / F407 / G474` · `ESP32` · `KiCad / EasyEDA Pro (2-Layer PCB & SMT)` · `CAN / PCAN-USB (1 Mbps)` · `PID & Feedforward` · `DRV8701E / TB6612 / ZDT Steppers` · `Linker Hand O6` · `SolidWorks` · `Multi-Color 3D Printing` |
| **Edge AI, CV & XR** | `Python` · `ONNX Runtime (INT8)` · `InsightFace / MediaPipe / OpenCV / AprilTag` · `Zipformer Streaming ASR` · `RayNeo X3 Pro / VITURE XR HUD` · `Android (Java / Camera2 / BLE / RFCOMM)` · `EEG/EMG Bio-Signal DSP` · `Raspberry Pi` |
| **Agentic & Systems** | `Node.js ESM` · `TypeScript` · `Rust` · `MCP (Model Context Protocol)` · `Multi-Agent Orchestration` · `SQLite WAL / FTS5 / SQLCipher 4` · `PySide6 / Electron` · `Win32 / DPAPI` · `Playwright` · `Docker / Linux (WSL2)` |
| **Creative & Distribution** | `Blender 5.2 (Cycles OptiX / Python)` · `Three.js / WebGL / Canvas 2D` · `Phaser 3` · `Remotion` · `Manim` · `FFmpeg (NVENC)` · `Local VoxCPM2 / Faster-Whisper` · `Multi-Platform Publishing Automation` |

---

### Creator & Self-Media Distribution Matrix (`十四四十柿子`)

Treating technical storytelling and multi-platform distribution as first-class product leverage:

| Channel | Handle / Brand | Verified Public Link | Focus & Verified Traction |
| :--- | :--- | :--- | :--- |
| **Bilibili (Primary)** | `十四四十柿子` | [space.bilibili.com/3747589977542186](https://space.bilibili.com/3747589977542186) | **154 followers · 5,246 likes · 16 videos** — AI animation, Blender 3D MVs ([`BV1AgmZzBEiF`](https://www.bilibili.com/video/BV1AgmZzBEiF/)), Kling shorts ([`BV11CSwzsE2Q`](https://www.bilibili.com/video/BV11CSwzsE2Q/)), dev commentary *(Secondary: [`是十四四十呐`](https://space.bilibili.com/3747605221738947))* |
| **YouTube** | `@xinglingwang-o8r` | [youtube.com/@xinglingwang-o8r](https://www.youtube.com/@xinglingwang-o8r) | Active bilingual AI/voxel/pop-up MV channel (**1,418 views** on [Voxel Loop](https://youtu.be/9bPxzD4VzPc), [Song of Youth](https://youtu.be/RqskEH2mSvI)); earlier [`@wang-v9x9f`](https://www.youtube.com/@wang-v9x9f) hit **29,523 views** ([video](https://youtu.be/kGp3UfHXbqk)) + [WeChat Studio Demo](https://youtu.be/E8_KDKB92Hk) |
| **X (Twitter)** | `@shisisisshizi` | [x.com/shisisisshizi](https://x.com/shisisisshizi) | Global English-captioned AI animations, 3D loops & open-source showcases (10 posts, 8 media) |
| **Xiaohongshu** | `十四四十柿子` | [xiaohongshu.com/user/profile/5fb79695...](https://www.xiaohongshu.com/user/profile/5fb796950000000001003b3c) | 12+ published visual/tech notes (incl. [Counting Stars 3D MV](https://xhslink.com/o/6eS91qOZrgY)) |
| **Douyin** | `十四四十柿子` (`55122247818`) | [BJTU 3D World Showcase ↗](https://v.douyin.com/MkoKs8jEjmw/) | **8,565 total likes** · 14+ videos · WowLand 3D Campus (**554 plays**, #743) · Douyin Mini-Site H5 Games (`十四四十狮子`) |
| **Kuaishou & Weibo** | `十四四十柿子` | [Kuaishou ↗](https://www.kuaishou.com/profile/3xwi3c9nzbg3df6) · [Weibo ↗](https://weibo.com/u/9039377664) | 15+ Kuaishou public shorts ([`3x8hixm7txxwmeq`](https://www.kuaishou.com/short-video/3x8hixm7txxwmeq)), 6+ Weibo video posts; also active on **WeChat Channels** (11+ videos) & **Zhihu** |

---

### Honors & Milestones

- **2026.12 · Rebuild-Z × GEIA S3 2026 Beijing (48h AI + Embodied Intelligence Hackathon)** — **First Prize** + Snapmaker U1 Official Interview (*VISION ONE smart glasses + Linker Hand O6 teleop*).
- **2026.09–Present · BNGU RoboMaster Robotics Team (BJTU)** — **All-5-Track Assessment Grand Slam** (Embedded CAN/PID, OpenCV/AprilTag CV, 2-Layer PCB, 61-Part SolidWorks Gripper, Brand Ops); Dual-Track Member.
- **2026.11 · "Zihua Cup" Freshman Debate Tournament** — **School-Level Champion** (Affirmative 3rd Speaker).
- **2026.10 · FLTRP · ETIC Cup National English Competition** — **Dual Bronze Awards** (Translation & Comprehensive Ability).

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shisisishi/shisisishi/output/telemetry-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shisisishi/shisisishi/output/telemetry-light.svg">
    <img alt="GitHub Live Telemetry" src="./assets/telemetry-light.svg" width="100%">
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shisisishi/shisisishi/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shisisishi/shisisishi/output/github-snake.svg">
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/shisisishi/shisisishi/output/github-snake.svg" width="100%">
  </picture>
</div>
