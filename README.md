# ⚫ Newton's Cradle — Sound Physics

> **물리 기반 뉴턴의 요람 시뮬레이터** — Three.js + Cannon.js + Web Audio API로 구현한 5구 요람, 운동량 보존 충돌 + 충돌 강도별 물리적 피치·볼륨의 쇠공 '딩' 사운드

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🎬 라이브 데모

> **👉 [https://sigco3111.github.io/newtons-cradle/](https://sigco3111.github.io/newtons-cradle/)** — 브라우저에서 바로 실행

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fnewtons--cradle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/newtons-cradle) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Three.js%20%2B%20Cannon.js-000000?style=flat-square&logo=three.js&logoColor=white) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법
1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **마우스 드래그** — 카메라 시점 회전
3. **공 클릭 후 드래그** — 공을 당겨서 들어올림
4. **공 떼기** — 운동량 보존에 따라 다음 공으로 에너지 전달 + 충돌음 발생
5. **R 키** — 공 정지 상태로 리셋

---

## 🤖 생성 정보

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**되었습니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
| **저장소** | [`sigco3111/newtons-cradle`](https://github.com/sigco3111/newtons-cradle) |
| **라이선스** | MIT |
| **의존성** | 없음 (단일 HTML, Three.js/Cannon.js/Web Audio 모두 인라인) |

### 📝 사용된 프롬프트 (원문)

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

## ✨ 주요 특징

- 🔮 **5구 요람 3D** — Three.js로 금속 구, 끈, 프레임 렌더링 (은색 메탈 재질 + 발광 하이라이트)
- ⚛️ **운동량 보존 충돌** — Cannon.js 강체 물리로 에너지 전달 정확 구현
- 🌊 **시각적 파동 전파** — 충돌 시점에 색상 펄스로 에너지 전달 시각화
- 🔔 **물리적 피치 사운드** — Web Audio OscillatorNode로 충돌 강도별 metallic 'ding' 생성
- 🔊 **볼륨 매핑** — 충돌 세기에 비례한 게인 자동 조절
- 📦 **단일 HTML** — Three.js 0.160 + Cannon.js + Web Audio 모두 인라인 (외부 CDN 0개)
- ⚡ **60fps 안정** — `requestAnimationFrame` 루프 + Cannon step 1/60s 고정

---

## 🚀 실행 방법

### 방법 1: 그냥 브라우저로 열기 (가장 간단)
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### 방법 2: 로컬 서버 (권장)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

### 방법 3: 라이브 데모 (GitHub Pages)
[https://sigco3111.github.io/newtons-cradle/](https://sigco3111.github.io/newtons-cradle/) — 별도 설치 없이 바로 확인 가능합니다.

---

## 🎮 조작법

| 입력 | 효과 |
|---|---|
| **마우스 드래그** | 카메라 시점 회전 |
| **공 클릭 후 드래그** | 공을 들어올림 (당긴 각도 표시) |
| **공 떼기** | 운동량 보존 충돌 시퀀스 시작 + 사운드 발생 |
| **R 키** | 5개 공 모두 정지 위치로 리셋 |
| **스페이스바** | 첫 공 자동 풀 (시연용) |

---

## 🛠️ 기술 스택

| 영역 | 사용 기술 |
|---|---|
| **렌더링** | Three.js 0.160 (인라인, WebGL) |
| **물리** | Cannon.js (인라인, 강체 시뮬레이션) |
| **사운드** | Web Audio API (OscillatorNode + GainNode) |
| **충돌 이벤트** | Cannon.js `addEventListener('collide', ...)` |
| **루프** | `requestAnimationFrame` (Cannon step 1/60s) |
| **의존성** | 없음 (모든 라이브러리 인라인, 단일 HTML) |

### 라이브러리 인라인 정책
- **Three.js 0.160 (≈600KB)** — WebGL 렌더링, MeshStandardMaterial (금속), PBR 조명
- **Cannon.js (≈150KB)** — 강체 물리 + Sphere-Sphere 충돌 + 운동량 보존 솔버
- **Web Audio API** — 브라우저 내장 (OscillatorNode + BiquadFilter + GainNode envelope)

> 모든 라이브러리는 `index.html` 내부에 minified IIFE로 임베드되어 있어, 네트워크 차단 환경에서도 단일 파일로 실행됩니다.

---

## 📂 프로젝트 구조

```
newtons-cradle/
├── index.html              # 단일 HTML (모든 코드 포함, ≈817KB)
├── README.md               # 한국어 (기본)
├── README.en.md            # English (옵션)
├── LICENSE                 # MIT
├── .gitignore              # GitHub Pages 호스팅 + OS 부산물 제외
└── cradle-*.png            # 스크린샷 6종 (README 시각 자료)
```

---

## 🎨 디자인 결정

브레인스토밍 단계에서 내린 결정 5가지:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **배경/톤** | 딥 미드나잇 (`#07070d`) + 약한 푸른빛 | 금속 구 발광 하이라이트 극대화 |
| **구 재질** | MeshStandardMaterial `metalness: 1.0`, `roughness: 0.25` | 실제 쇠공 질감 (스페큘러 하이라이트) |
| **충돌음 합성** | Sine + Triangle oscillator + BiquadFilter(bandpass) | 금속 '딩' 특유의 배음 구조 |
| **피치 매핑** | 충돌 속도 → 기본 주파수(800~1200Hz) + jitter | 속도 빠르면 더 높고 밝은 음 |
| **볼륨 envelope** | Attack 5ms + Decay 200ms | 금속 충돌의 짧고 또렷한 감쇠 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단의 `IMPACT_*` 상수들을 조정하면 분위기를 바꿀 수 있어요:

```js
const IMPACT_BASE_FREQ    = 900;    // 기본 충돌음 주파수 (Hz)
const IMPACT_FREQ_RANGE    = 400;    // 속도에 따른 주파수 가변폭
const IMPACT_PITCH_JITTER = 12;     // Hz 단위 랜덤 detune (자연스러움)
const IMPACT_GAIN_PEAK    = 0.35;   // 최대 볼륨 (0~1)
const IMPACT_DECAY        = 0.22;   // 감쇠 시간 (초)
const COLLISION_DAMPING   = 0.999;  // 공 사이 충돌 감쇠 (1.0 = 무손실)
```

`COLLISION_DAMPING`을 1.0에 가깝게 줄수록 에너지가 거의 무한히 전달되는 영구기관 요람이 되고, 0.95 정도로 낮추면 금방 멈추는 부드러운 요람이 됩니다.

---

## 🗺️ 로드맵

- [x] 5구 요람 3D 렌더링
- [x] Cannon.js 운동량 보존 충돌
- [x] Web Audio 충돌음 (피치/볼륨 매핑)
- [x] 마우스 드래그 인터랙션 (공 당기기)
- [x] 라이브 데모 GitHub Pages 배포
- [ ] 모바일 터치 인터랙션 (현재 마우스만)
- [ ] 공 갯수 조절 슬라이더 (3~7구)
- [ ] 다중 카메라 프리셋 (정면 / 측면 / 위)
- [ ] 트레일 이펙트 (공이 지나간 자국 발광)

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 [MiniMax-M3](https://example.com) 모델과 OpenCode CLI 환경에서 생성되었습니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행했습니다.

- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)
- **Three.js**: [threejs.org](https://threejs.org/) (인라인 임베드)
- **Cannon.js**: [schteppe.github.io/cannon.js](https://schteppe.github.io/cannon.js/) (인라인 임베드)
- **Web Audio API**: [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)