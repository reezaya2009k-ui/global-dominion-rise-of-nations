<div align="center">

<img src="./assets/banner.svg" width="100%" alt="GLOBAL DOMINION — Rise of Nations — a living geopolitical simulator" />

# 🌍 GLOBAL DOMINION

**Rise of Nations — a living geopolitical simulator**

![JavaScript](https://img.shields.io/badge/JavaScript-Simulation-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Offline](https://img.shields.io/badge/Offline-First-2ea44f?style=for-the-badge)
![Countries](https://img.shields.io/badge/Countries-40-0284c7?style=for-the-badge)
![Persian](https://img.shields.io/badge/Persian-+%20English-00b4d8?style=for-the-badge)

**[Features](#features)** · **[Architecture](#architecture)** · **[Quick Start](#quick-start)** · **[Roadmap](#roadmap)** · **[Ecosystem](#ecosystem)**

</div>

---

> شبیه‌ساز ژئوپلیتیک و استراتژی کلان؛ نقشهٔ جهان زنده، دولت و اقتصاد، تحریم و دیپلماسی، ارتش و جنگ، شهرهای قابل ورود و کشورهای هوش مصنوعی خودمختار. فول‌اسکرین افقی و آفلاین روی موبایل.

<a id="features"></a>

## ✨ Features

| | |
|---|---|
| 🗺️ Living world map | 40 nations, each with its own flag — Iran with the Lion and Sun |
| 🏛️ Government & economy | Budget, trade, sanctions, blockade and diplomacy |
| 🏙️ Enterable cities | 9 Iranian cities plus capitals, with construction stages |
| ⚔️ Combined warfare | Ground, air and naval forces, logistics and deterrence |
| 🤖 Autonomous nations | AI countries with personality, memory and alliances |
| 🎓 Guide secretary | Sara explains your starting balance and first steps |

<a id="architecture"></a>

## 🏗️ Architecture

```mermaid
flowchart TD
    W[World Map] --> N[40 Autonomous Nations]
    N --> D[Diplomacy & Sanctions]
    N --> E[Economy & Trade]
    N --> A[Army · Air · Navy]
    W --> C[Enterable Cities]
    C --> B[Construction & Levels]
```

<a id="quick-start"></a>

## 🚀 Quick Start

```bash
git clone https://github.com/reezaya2009k-ui/global-dominion-rise-of-nations.git
cd global-dominion-rise-of-nations
# open index.html in your browser — landscape on mobile
```

Single-file and offline. Equipment and construction unlock automatically as your nation levels up.

<a id="roadmap"></a>

## 🗺️ Roadmap

- [ ] More languages with full RTL support
- [ ] Deeper city interiors and living citizens
- [ ] Scenario editor and historical campaigns
- [ ] Optional online diplomacy layer

<a id="ecosystem"></a>

---

<div align="center">

### Part of one connected ecosystem

[PERSIAN NEXUS AI](https://github.com/reezaya2009k-ui/persian-nexus-ai) ·
[Fighter Empire](https://github.com/reezaya2009k-ui/fighter-empire) ·
[GLOBAL DOMINION](https://github.com/reezaya2009k-ui/global-dominion-rise-of-nations) ·
[CS & AI Platform](https://github.com/reezaya2009k-ui/cs-ai-learning-platform) ·
[AI BUSINESS OS](https://github.com/reezaya2009k-ui/ai-business-os) ·
[Neon Fighter](https://github.com/reezaya2009k-ui/neon-fighter) ·
[Counter: Desert Ops](https://github.com/reezaya2009k-ui/counter-desert-ops)

**Built by Mohammad Javad** · [Stay connected on Telegram: @Mmd_9946](https://t.me/Mmd_9946)

<sub>Real over decorative — working systems, clean interfaces, honest limits.</sub>

</div>

## Protocol constants

Protocol metadata lives in `src/constants.js` and is mirrored inline in the
standalone `index.html` for offline use. The page exposes the frozen
`window.GLOBAL_DOMINION_CONSTANTS` object and protocol data attributes for save
compatibility checks and diagnostics. `PROTOCOL_UPGRADE_FREQUENCY = 7200`
documents a two-hour review cadence, not an automatic upgrade.
