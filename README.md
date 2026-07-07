# ⚫ Newton's Cradle — Sound Physics

> **물리 기반 뉴턴의 요람 시뮬레이터** — 5개의 은색 금속 구가 매달린 3D 뉴턴의 요람을 구현하되, 운동량 보존 법칙에 따라 공이 부딪힐 때마다 에너지가 전달되는 과정을 시각적 파동으로 보여주고, 충돌 강도에 따라 정확한 물리적 피치(Pitch)와 볼륨의 쇠공 부딪히는 소리를 웹 오디오 API로 생성합니다.

---

## 🎮 핵심 기능 (예정)

- 🔮 **3D 뉴턴의 요람** — 5개의 은색 금속 구를 Three.js로 렌더링
- ⚛️ **3D 물리 충돌** — Cannon.js (또는 Ammo.js)로 운동량 보존 정확 구현
- 🌊 **시각적 파동 전파** — 충돌 시 에너지 전달 과정을 파동으로 시각화
- 🔔 **물리적 피치 사운드** — Web Audio API 오실레이터로 충돌 강도별 metallic 'ding' 생성
- 🔊 **볼륨 매핑** — 충돌 세기에 비례한 정확한 볼륨
- 📦 **단일 HTML** — 모든 의존성을 `index.html` 하나에 포함

---

## 🤖 생성 정보

이 프로젝트는 **OpenCode CLI**에서 **MiniMax-M3 (미니맥스) 모델**과 다음 프롬프트를 사용해 생성됩니다.

### 사용된 프롬프트

> 5개의 은색 금속 구가 매달린 뉴턴의 요람(Newton's Cradle)을 3D로 구현하되, 운동량 보존 법칙에 따라 공이 부딪힐 때마다 에너지가 전달되는 과정을 시각적 파동으로 보여주고, 충돌 강도에 따라 정확한 물리적 피치(Pitch)와 볼륨의 쇠공 부딪히는 소리가 웹 오디오 API를 통해 생성되도록 해줘.
>
> **Implementation Advice**: Use Three.js for visuals and Cannon.js (or Ammo.js) for 3D physics collisions. Use Web Audio API to trigger oscillator sounds (metallic 'ding') on collision events (contact event in Cannon.js). 모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.

### 생성 환경

| 항목 | 값 |
|---|---|
| **Agent** | OpenCode CLI |
| **LLM Model** | MiniMax-M3 (MiniMax) |
| **렌더링** | Three.js |
| **물리** | Cannon.js 또는 Ammo.js |
| **사운드** | Web Audio API (OscillatorNode) |
| **배포 형태** | 단일 HTML 파일 (`index.html`) |

---

## 🛠️ 기술 스택 (예정)

- **Three.js** — 3D 렌더링 (구, 끈, 프레임)
- **Cannon.js / Ammo.js** — 강체 물리 + 운동량 보존 충돌
- **Web Audio API** — 오실레이터로 metallic 'ding' 생성, 충돌 강도 → 피치/볼륨 매핑
- **requestAnimationFrame** — 메인 루프

---

## 🚀 실행 방법 (코드 완성 후)

```bash
git clone https://github.com/sigco3111/newtons-cradle.git
cd newtons-cradle
open index.html        # macOS
```

---

## 📁 프로젝트 구조

```
newtons-cradle/
├── README.md      ← 지금 보고 있는 파일
└── index.html     ← 게임 전체 (구현 예정)
```

---

## 📝 라이선스

MIT