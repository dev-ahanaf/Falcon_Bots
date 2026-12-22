# Falcon Bots — Robotics & IoT Team

Official 3D interactive portfolio website for **Falcon Bots**, a competitive robotics, embedded systems, and IoT team from **Daffodil International University (DIU)**.

![Falcon Bots Preview](assets/og-preview.jpg)

---

## Overview

Founded in **June 2026**, Falcon Bots builds custom high-speed Line Follower Robots (LFRs), embedded hardware, and connected IoT systems—achieving **7 competition achievements within 5 months**, including champion titles from the very first match and a Silver Medal national qualification for Japan at the World Robot Games 2026.

The website pairs an alternating storytelling layout with an interactive **Three.js** 3D line-following robot driving along a closed spline track synced to page scroll.

---

## Interactive Features

- **Scroll-Driven 3D Line Follower Simulation:** Custom 5-layer 3D LFR following a closed `CatmullRomCurve3` track with spinning knurled wheels and dynamic camera framing (`Chase`, `Top`, and `Bot Eye` views).
- **14-IR Sensor Vision & Live Telemetry:** Underside 14-IR optical array (electric-blue glow in light/day theme, bright white glow in dark/night theme) synced to live simulated L/R PWM bars and PID error readouts.
- **Manual Exploded View:** Interactive slider and toggle button separating the robot into 5 hardware layers with 2D projected SVG leader-line callouts.
- **Race Start Intro & Autopilot:** 5-red-light countdown gantry intro (skippable, once per session) and **Start Run** autopilot mode that drives smoothly through all checkpoints.
- **Procedural Web Audio:** Muted-by-default Web Audio API synthesizer generating motor pitch linked to scroll/run speed and achievement unlock chimes.
- **Interactive Track Mini-Map & Trophy Counter:** Clickable spline SVG map tracking live robot position and unlocking `0/7` to `7/7` achievements.
- **Responsive & Accessible:** Optimized for desktop, tablets, portrait/landscape phones, safe-area insets, keyboard navigation, and `prefers-reduced-motion`, with a clean `.no-webgl` and `<noscript>` fallback.

---

## Achievements (2026)

1. **World Robot Games 2026** — Silver Medal & National Qualifier for Japan
2. **NSTU EEE Day 2026** — Line Follower Robot Champion
3. **NSTU National Science Fest** — Line Follower Robot Champion
4. **DIU RoboCamp 2026** — Line Follower Robot Champion
5. **BAUST EEE Fest 2026** — Line Follower Robot Champion (Team B)
6. **DIU EEE Fest 2026** — Line Follower Robot Champion
7. **DIU RoboCamp 2026** — Special Mention (Project Showcasing / Smart Home Automation)

---

## Robot Hardware Architecture

- **14-IR Sensor Wing:** Curved front optical array for high-speed line tracking
- **Main Perfboard:** Custom solder-grid chassis deck
- **MCUs & Drivers:** Dual control boards and motor drivers
- **Battery Pack:** Custom Falcon Bots 3S 11.1V 1500mAh 35C LiPo
- **Motors & Grip Tires:** Twin metal drives with knurled wheels

---

## Team

- **[Ahanaf](https://ahanaf-portfolio.vercel.app/#hero)** — Team Leader *(Competition runs, team strategy, and full robot integration)*
- **Nafisa** — AI Engineer *(AI control logic, vision logic, and autonomous behaviors)*
- **Shakila** — Research & Development *(R&D prototyping, sensor calibration, and chassis tuning)*
- **Srijon** — IoT *(Connected IoT modules and smart home automation systems)*

---

## Tech Stack & Project Structure

- **Zero-build static site:** Self-contained HTML, CSS, and vanilla ES6+ JavaScript (`index.html`) with [Three.js r128](https://threejs.org/) (`WebGLRenderer`) and inline Base64-encoded media assets.
- **Structured SEO & Social Metadata:** Open Graph, Twitter Cards (`summary_large_image`), and `SportsTeam` JSON-LD schema.

```text
Falcon_Bots/
├── index.html             # Complete interactive 3D portfolio application
├── README.md              # Project documentation
└── assets/
    └── og-preview.jpg     # Social media preview image (Open Graph / Twitter Card)
```

---

## Local Preview

Run any static HTTP server from the repository root:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Then open [http://127.0.0.1:8080/](http://127.0.0.1:8080/) in your browser.

---

## Contact

- **Email:** [ahanaffayek@gmail.com](mailto:ahanaffayek@gmail.com)
- **Facebook:** [Falcon Bots](https://www.facebook.com/profile.php?id=61591696834668)
