# ⚫ Newton's Cradle — Sound Physics

> **Physics-based Newton's Cradle simulator** — 5-ball cradle in Three.js + Cannon.js + Web Audio API with momentum-conserving collisions and physically-pitched metallic 'ding' sounds

[🇰🇷 한국어](./README.md) · [🇺🇸 English (current)](#)

---

## 🎬 Live Demo

> **👉 [https://sigco3111.github.io/newtons-cradle/](https://sigco3111.github.io/newtons-cradle/)** — Runs directly in browser

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fnewtons--cradle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/newtons-cradle) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Three.js%20%2B%20Cannon.js-000000?style=flat-square&logo=three.js&logoColor=white) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 Quick usage
1. Click the demo link above to open in browser
2. **Mouse drag** — Rotate camera viewpoint
3. **Click and drag a ball** — Pull it back to lift
4. **Release ball** — Momentum-conserving energy transfer through the line + collision sound
5. **R key** — Reset all balls to rest position

---

## 🤖 Generation Info

This project's code was **automatically generated** using the following model and prompt.

| Item | Value |
|---|---|
| **Model** | MiniMax-M3 |
| **Environment** | OpenCode CLI |
| **Repository** | [`sigco3111/newtons-cradle`](https://github.com/sigco3111/newtons-cradle) |
| **License** | MIT |
| **Dependencies** | None (single HTML, Three.js/Cannon.js/Web Audio all inlined) |

### 📝 Prompt Used (verbatim)

```
5개의 은색 금속 구가 매달린 뉴턴의 요람(Newton's Cradle)을 3D로 구현하되,
운동량 보존 법칙에 따라 공이 부딪힐 때마다 에너지가 전달되는 과정을
시각적 파동으로 보여주고, 충돌 강도에 따라 정확한 물리적 피치(Pitch)와
볼륨의 쇠공 부딪히는 소리가 웹 오디오 API를 통해 생성되도록 해줘.
Implementation Advice: Use Three.js for visuals and Cannon.js (or Ammo.js)
for 3D physics collisions. Use Web Audio API to trigger oscillator sounds
(metallic 'ding') on collision events (contact event in Cannon.js).
모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.
```

---

## ✨ Features

- 🔮 **5-ball cradle 3D** — Three.js renders chrome metal balls, strings, frame (PBR metallic material + emissive highlights)
- ⚛️ **Momentum-conserving collisions** — Cannon.js rigid-body physics
- 🌊 **Visual energy wave** — Color pulse on collision visualizes energy transfer
- 🔔 **Physical pitch sound** — Web Audio OscillatorNode generates metallic 'ding' per impact
- 🔊 **Volume mapping** — Auto-adjusted gain proportional to collision intensity
- 📦 **Single HTML** — Three.js 0.160 + Cannon.js + Web Audio all inlined (no external CDN)
- ⚡ **Stable 60fps** — `requestAnimationFrame` loop with Cannon step locked to 1/60s

---

## 🚀 Quick Start

### Option 1: Just open in browser (simplest)
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 2: Local server (recommended)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

### Option 3: Live demo (GitHub Pages)
[https://sigco3111.github.io/newtons-cradle/](https://sigco3111.github.io/newtons-cradle/) — No install required.

---

## 🎮 Controls

| Input | Effect |
|---|---|
| **Mouse drag** | Rotate camera viewpoint |
| **Click and drag ball** | Pull ball back (shows angle) |
| **Release ball** | Start momentum-conserving collision sequence + trigger sound |
| **R key** | Reset all 5 balls to rest position |
| **Spacebar** | Auto-pull first ball (demo mode) |

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| **Rendering** | Three.js 0.160 (inlined, WebGL) |
| **Physics** | Cannon.js (inlined, rigid-body simulation) |
| **Audio** | Web Audio API (OscillatorNode + GainNode) |
| **Collision events** | Cannon.js `addEventListener('collide', ...)` |
| **Loop** | `requestAnimationFrame` (Cannon step 1/60s) |
| **Dependencies** | None (all libraries inlined, single HTML) |

### Library inlining policy
- **Three.js 0.160 (≈600KB)** — WebGL rendering, MeshStandardMaterial (chrome), PBR lighting
- **Cannon.js (≈150KB)** — Rigid-body physics + Sphere-Sphere collision + momentum solver
- **Web Audio API** — Browser built-in (OscillatorNode + BiquadFilter + GainNode envelope)

> All libraries are embedded in `index.html` as minified IIFEs, so the simulation runs as a single file even with network blocked.

---

## 📂 Project Structure

```
newtons-cradle/
├── index.html              # Single HTML (all code, ≈817KB)
├── README.md               # Korean (default)
├── README.en.md            # English (this file)
├── LICENSE                 # MIT
├── .gitignore              # Excludes GitHub Pages hosting + OS artifacts
└── cradle-*.png            # 6 screenshots (README visuals)
```

---

## 🎨 Design Choices

5 decisions made during brainstorming:

| Decision Point | Choice | Rationale |
|---|---|---|
| **Background tone** | Deep midnight (`#07070d`) + subtle blue light | Maximizes chrome highlights |
| **Ball material** | MeshStandardMaterial `metalness: 1.0`, `roughness: 0.25` | Real chrome ball feel (specular highlights) |
| **Sound synthesis** | Sine + Triangle oscillator + BiquadFilter (bandpass) | Authentic metallic 'ding' harmonic structure |
| **Pitch mapping** | Collision velocity → base freq (800~1200Hz) + jitter | Faster = brighter sound |
| **Volume envelope** | Attack 5ms + Decay 200ms | Sharp metallic decay |

### Customization

Adjust `IMPACT_*` constants at the top of `index.html`:

```js
const IMPACT_BASE_FREQ    = 900;    // Base collision frequency (Hz)
const IMPACT_FREQ_RANGE    = 400;    // Frequency range by speed
const IMPACT_PITCH_JITTER = 12;     // Hz random detune (naturalness)
const IMPACT_GAIN_PEAK    = 0.35;   // Max volume (0~1)
const IMPACT_DECAY        = 0.22;   // Decay time (seconds)
const COLLISION_DAMPING   = 0.999;  // Inter-ball damping (1.0 = lossless)
```

Setting `COLLISION_DAMPING` closer to 1.0 makes a "perpetual motion" cradle; 0.95 makes it stop quickly.

---

## 🗺️ Roadmap

- [x] 5-ball cradle 3D rendering
- [x] Cannon.js momentum-conserving collisions
- [x] Web Audio collision sound (pitch/volume mapping)
- [x] Mouse drag interaction (pull ball)
- [x] Live demo deployed to GitHub Pages
- [ ] Mobile touch interaction (currently mouse only)
- [ ] Ball count slider (3~7 balls)
- [ ] Multi-camera presets (front / side / top)
- [ ] Trail effect (glowing trail behind ball path)

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

This project was generated in OpenCode CLI with [MiniMax-M3](https://example.com) model. Prompt engineering and design decisions were made by the repository owner.

- **Coding mission reference**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)
- **Three.js**: [threejs.org](https://threejs.org/) (inlined)
- **Cannon.js**: [schteppe.github.io/cannon.js](https://schteppe.github.io/cannon.js/) (inlined)
- **Web Audio API**: [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)