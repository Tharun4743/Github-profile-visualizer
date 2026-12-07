<div align="center">

# ⚡ GitHub Profile Visualizer — 14-in-1 Developer Telemetry & 3D SVG Engine

### *Zero-Browser Node.js 20 GitHub Action & CLI Generating 14 Isometric 3D, Contribution & Coding-Platform SVGs*

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-GitHub_Profile_Visualizer-purple?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/github-profile-visualizer)
[![GitHub release](https://img.shields.io/github/v/release/Tharun4743/github-profile-visualizer?color=7aa2f7&style=for-the-badge)](https://github.com/Tharun4743/github-profile-visualizer/releases)
[![Version](https://img.shields.io/badge/Version-v1.5.0-00d26a?style=for-the-badge&logo=nodedotjs&logoColor=white)](package.json)
[![Architecture Docs](https://img.shields.io/badge/Architecture-Specification-0284c7?style=for-the-badge&logo=gitbook&logoColor=white)](docs/ARCHITECTURE.md)
[![Technical Report](https://img.shields.io/badge/Report-LaTeX_PDF-ffd700?style=for-the-badge&logo=latex&logoColor=white)](docs/report/project-report.pdf)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](LICENSE.md)

<br/>

<img src="examples/profile-3d-pearl-neon.svg" alt="3D Isometric Contribution City" width="100%" />

</div>

---

## 1. 📌 Problem Statement & Context

Developers maintaining dynamic GitHub profile READMEs face brittle tooling chains:

1. **Fragmented Third-Party Widget Outages**: Embedding multiple external Heroku/Vercel image URLs means a single remote endpoint timeout breaks half of a profile's badges and contribution charts.
2. **Slow Headless Browser CI Pipelines**: Rendering 3D contribution skylines using Chromium or Puppeteer inflates GitHub Actions runtime, cache footprint, and failure rates.
3. **Siloed Multi-Platform Progress**: GitHub activity cards omit competitive programming and learning telemetry across LeetCode, GeeksforGeeks, HackerRank, and Duolingo.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | External Dynamic Image Proxies | Puppeteer / Canvas Action Generators | **GitHub Profile Visualizer (`v1.5.0`)** |
| :--- | :--- | :--- | :--- |
| **Execution Footprint** | ❌ Depends on shared hosted uptime | ❌ Heavy headless Chromium downloads | ✅ **Pure Node.js 20 SVG generation (`@actions/core` + native `https`/`fs`) bundled via `@vercel/ncc`** |
| **Suite Coverage** | ⚠️ 1–2 GitHub-only widgets | ⚠️ Single contribution skyline | ✅ **14 SVG generators in one Action/CLI pass (GitHub + LeetCode + GFG + HackerRank + Duolingo)** |
| **Self-Contained Caching** | ❌ Cold external HTTP requests per view | ⚠️ Large CI runners | ✅ **Commits static vector SVGs directly into profile repo `assets/` via cron** |
| **Custom Palette & Themes** | ⚠️ Limited per widget | ⚠️ CSS-dependent | ✅ **Built-in light/dark themes (`pearl-neon` default) + custom 5-color ramps, `random`/`auto`/`rotate`** |

### ⚠️ Critical Limitations of Existing Alternatives:

- **Cross-Widget Inconsistency**: Mixing separate third-party card generators produces mismatched palettes, border radii, and font styles on one profile page.
- **No Deterministic 2.5D Vector Projection**: Browser-dependent screenshot tools produce blurry raster PNGs instead of crisp resolution-independent SVGs.

---

## 3. 💡 Proposed Solution & Architectural Innovation

**GitHub Profile Visualizer (`v1.5.0`)** compiles into a fast single-bundle **Node.js 20 GitHub Action (`dist/index.js`)** and **CLI (`bin/cli.js`)** producing **14 deterministic SVG cards** without headless browsers:

- **14-Visualizer Single-Pass Engine (`src/index.js`, `bin/cli.js`)**: Generates `3d-city`, `activity`, `habits`, `languages`, `leetcode`, `gfg`, `hackerrank`, `duolingo`, `achievements`, `velocity`, `radar`, `summary`, `stats`, and `chart` (`contribution-chart.svg`).
- **2.5D Isometric Depth Projection (`src/isometric.js`)**: Projects a full 365-day contribution matrix onto a `1280x850` isometric 3D skyline alongside a 5-axis activity radar and language distribution donut using pure trigonometry and painter's depth sorting.
- **Multi-Source Telemetry Fetcher (`src/fetcher.js`)**: Queries GitHub GraphQL v4 (with public/REST fallback), LeetCode GraphQL, GeeksforGeeks API, HackerRank REST, and Duolingo public endpoints.
- **Runtime Theme & Custom Palette Engine (`src/themes.js`)**: Defaults to `pearl-neon` and supports `ocean-light` (`white-ocean`), `solar-light` (`white-solar`), `cyberpunk`, `tokyonight`, `dracula`, `synthwave`, `emerald`, plus custom hex ramps (`custom-colors`, `custom-bg`), `transparent`, `random`, `auto`, and `rotate`.

---

## 4. ⚙️ Technical Approach & System Architecture

### 📐 High-Level Architectural Flowchart:

```mermaid
graph TD
    subgraph Triggers ["Invocation Interfaces"]
        GHAction["GitHub Action (`action.yml` -> `dist/index.js`)"]
        CLI["CLI Tool (`bin/cli.js` / `npm test`)"]
    end

    subgraph Fetchers ["Telemetry Aggregation (`src/fetcher.js` & Platform Clients)"]
        GH["GitHub GraphQL v4 + REST Fallback"]
        CP["LeetCode GraphQL + GFG + HackerRank + Duolingo APIs"]
    end

    subgraph Renderers ["Zero-Browser Vector Engines (`src/isometric.js`, `src/visualizers/*`)"]
        Theme["Theme Resolver (`src/themes.js` · `pearl-neon` Default)"]
        Engine["14 Vector Generators (`3d-city` .. `chart`)"]
        Out["Static `.svg` Assets -> Profile Repo `assets/` + Action Outputs"]
    end

    GHAction --> GH
    GHAction --> CP
    CLI --> GH
    CLI --> CP
    GH --> Engine
    CP --> Engine
    Theme --> Engine
    Engine --> Out
```

| Gallery Preview | Light Mode (`ocean-light`) Sample | Card / Visualizer Keys |
| :--- | :--- | :--- |
| **Executive Summary Banner** | <img src="examples/executive-summary-ocean-light.svg" alt="Executive Summary" width="420" /> | `summary` |
| **Achievements & Commit Velocity** | ![Achievements](examples/achievements-ocean-light.svg) ![Velocity](examples/commit-velocity-ocean-light.svg) | `achievements`, `velocity` |
| **Competency Radar & Coding Habits** | ![Radar](examples/skills-radar-ocean-light.svg) ![Habits](examples/coding-habits-ocean-light.svg) | `radar`, `habits` |
| **Language Matrix & Core Stats** | ![Languages](examples/languages-matrix-ocean-light.svg) ![Stats](examples/stats-ocean-light.svg) | `languages`, `stats` |
| **Activity Timeline & Duolingo** | ![Activity](examples/activity-timeline-ocean-light.svg) ![Duolingo](examples/duolingo-card-ocean-light.svg) | `activity`, `duolingo` |
| **LeetCode & GeeksforGeeks** | ![LeetCode](examples/leetcode-card-ocean-light.svg) ![GFG](examples/gfg-card-ocean-light.svg) | `leetcode`, `gfg` *(plus `hackerrank`, `chart`, `3d-city`)* |

### 🎨 Supported Theme Keys (`src/themes.js`):

| Theme Key | Mode | Notes & Colors |
| :--- | :--- | :--- |
| `pearl-neon` *(default)* | ☀️ Light | `#ffffff` canvas with high-contrast indigo & magenta accents |
| `ocean-light` / `white-ocean` | ☀️ Light | `#ffffff` canvas with `#0f766e` teal & `#0284c7` ocean cyan |
| `solar-light` / `white-solar` | ☀️ Light | `#ffffff` canvas with `#c2410c` sunset orange & amber |
| `cyberpunk` | 🌙 Dark | Neon cyan `#00f0ff` & magenta dark palette |
| `emerald` | 🌙 Dark | Contribution matrix green `#39d353` dark palette |
| `tokyonight` | 🌙 Dark | Soft `#7aa2f7` blues & Tokyo Night purple |
| `synthwave` | 🌙 Dark | `#f92aad` pink & `#fede5d` retro accents |
| `dracula` | 🌙 Dark | `#bd93f9` purple & `#50fa7b` green |

### 🔄 End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    Cron["1. Schedule / Push GitHub Action (`action.yml`)"] --> Fetch["2. Fetch GitHub + LeetCode/GFG/HR/Duolingo"]
    Fetch --> Render["3. Generate 14 Patterned SVGs (`src/visualizers/`)"]
    Render --> Commit["4. Write Static SVGs to Profile `assets/`"]
```

### ⚡ GitHub Action Workflow & CLI Quickstart:

Save as `.github/workflows/profile-visualizers.yml` in your `username/username` repo (ensure **Actions → General → Read and write permissions** is enabled):

```yaml
name: Update Profile Visualizers
on:
  schedule:
    - cron: "0 0,6,12,18 * * *"
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Tharun4743/github-profile-visualizer@v1
        with:
          username: ${{ github.repository_owner }}
          visualizers: 'all' # Generates all 14 visualizers
          theme: 'pearl-neon'
          leetcode-username: ${{ github.repository_owner }}
          gfg-username: ${{ github.repository_owner }}
          hackerrank-username: ${{ github.repository_owner }}
          duolingo-username: ${{ github.repository_owner }}
          output-dir: 'assets'
          filename: 'profile-3d-city.svg'
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add assets/
          git diff --cached --quiet || (git commit -m "chore: update visualizers [skip ci]" && git push)
```

Local CLI & build commands (`package.json`):

```bash
npm install
npm run build   # Bundles dist/index.js via @vercel/ncc
npm test        # Runs CLI generation for all 14 visualizers into ./examples
node bin/cli.js --username Tharun4743 --visualizers all --theme ocean-light --output ./examples
```

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **14 Telemetry Visualizers in One Pass**: Replaces 5+ fragile external badges/iframes with one bundled Action run producing cohesive vector SVGs.
- **Zero Headless Browser Dependencies**: Requires only `@actions/core ^1.10.1` at runtime (pure Node.js SVG string synthesis), keeping Action runs lean and fast.
- **Self-Hosted Static SVG Uptime**: Because SVGs are committed directly to `assets/`, GitHub renders every chart cleanly with zero third-party server cold starts.
- **Documented Engineering Architecture**: Paired with [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and compiled LaTeX specification [`docs/report/project-report.pdf`](docs/report/project-report.pdf).

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Compiled Distribution (`@vercel/ncc`)**: `dist/index.js` ships pre-bundled dependencies so GitHub runners execute immediately without slow runtime `npm install` steps.
- **Cross-Platform CLI & Action Parity**: Both [`action.yml`](action.yml) and `bin/cli.js` share the same core fetchers, theme engine, and 14 visualizers.
- **Graceful API Fallbacks**: Combines authenticated GraphQL v4 with unauthenticated public fallback scraping when API scopes vary.

---

## 7. 👨‍💻 Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. 🔒 License

Governed by the [Proprietary & Strictly Restricted Software License](LICENSE.md) included in this repository *(Copyright © 2024–2026 Tharunkumar K — All Rights Reserved; note legacy `"MIT"` metadata in `package.json` is superseded by root [`LICENSE.md`](LICENSE.md))*.

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: GitHub Profile Visualizer
   Canonical URL: https://github.com/Tharun4743/github-profile-visualizer
   Author: Tharunkumar K (Tharun4743)
========================================================================= -->
