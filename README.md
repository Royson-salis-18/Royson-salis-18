<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Royson%20Salis&fontSize=54&fontColor=ffffff&fontAlign=27&fontAlignY=40&desc=Web%20Developer%20%C2%B7%20React%20%C2%B7%20TypeScript&descAlign=33&descAlignY=62&descSize=18&animation=fadeIn" width="100%" alt="Royson Salis header" />

# Royson Salis (`Royson-salis-18`)

GitHub profile repository for **Royson Salis** — showcasing web, mobile, AI/CV, and systems projects alongside automated GitHub Actions workflows that keep profile statistics and contribution visuals up to date.

<table>
<tr>
<td valign="top" width="58%">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=36BCF7&width=420&lines=Hi+%F0%9F%91%8B+I'm+Royson;Crafting+digital+experiences;Building+with+React+%26+TypeScript;From+India+%F0%9F%87%AE%F0%9F%87%B3)](https://github.com/Royson-salis-18)

- 🌱 Currently exploring **React.js**, **TypeScript**, and full-stack AI/observability tooling
- 💻 Building web, desktop, and mobile projects across TypeScript, Python, and Flutter
- 👥 Open to collaborating on innovative web and developer-tool projects
- 📫 Say hi: **roysonsalis2005@gmail.com**

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Royson-salis-18&label=Views&color=0e75b6&style=flat-square)
![Followers](https://img.shields.io/github/followers/Royson-salis-18?style=flat-square&logo=github&color=36BCF7)

</td>
<td valign="middle" align="right" width="42%">

<img src="https://i.pinimg.com/originals/90/70/32/9070324cdfc07c68d60eed0c39e77573.gif" alt="Coding animation" width="380" />

</td>
</tr>
</table>

---

## Featured Projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| [**microservice-mapper**](https://github.com/Royson-salis-18/microservice-mapper) | Real-time observability for Docker-based microservices with zero code changes required | TypeScript, React, Node.js, Docker |
| [**ops-grid**](https://github.com/Royson-salis-18/ops-grid) | Lightweight dual-machine LAN telemetry kiosk, focus suite, and standby clock for Linux laptops | Python, HTML, JavaScript |
| [**ARMOR**](https://github.com/Royson-salis-18/ARMOR) | Phase 1 MVP for motorcycle group ride safety with real-time GPS cluster tracking and alerts | Expo, React Native, FastAPI, MongoDB |
| [**resume-checker**](https://github.com/Royson-salis-18/resume-checker) | Local, cached CLI tool that parses resume PDFs and outputs explainable shortlists | Python, `pdfplumber`, `rapidfuzz`, `pandas` |
| [**hand-gesture-pc-control**](https://github.com/Royson-salis-18/hand-gesture-pc-control) | Real-time webcam hand-gesture PC controller | Python, OpenCV, MediaPipe, PyAutoGUI |
| [**youtube-learning-manager**](https://github.com/Royson-salis-18/youtube-learning-manager) | Desktop app for managing YouTube learning playlists, metadata, and API quota tracking | Python, Tkinter, `yt-dlp`, YouTube Data API |

---

## Tech Stack

<img src="https://skillicons.dev/icons?i=js,ts,react,html,css,python,cs,flutter,nodejs,git,github,vscode&perline=12" alt="Tech stack icons" />

---

## GitHub Stats

<table>
<tr>
<td valign="top" width="55%">
<img src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats" width="100%" />
</td>
<td valign="top" width="45%">
<img src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Most used languages" width="100%" />
</td>
</tr>
</table>

<img src="https://streak-stats.demolab.com/?user=Royson-salis-18&theme=tokyonight&hide_border=true&background=0D1117" alt="Streak stats" height="170" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Royson-salis-18/Royson-salis-18/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Royson-salis-18/Royson-salis-18/output/github-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Royson-salis-18/Royson-salis-18/output/github-snake-dark.svg" width="100%" />
</picture>

---

## Let's Connect

<a href="https://www.linkedin.com/in/royson-salis-3ab32628a/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.instagram.com/royson._/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
<a href="mailto:roysonsalis2005@gmail.com?subject=Hello%20Royson&body=Hi%20there," target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>

---

## Repository Documentation

### Use Case & How It Works

This special GitHub repository (`Royson-salis-18/Royson-salis-18`) powers the profile page at `github.com/Royson-salis-18`. Two scheduled GitHub Actions workflows keep the SVG visuals fresh without manual updates:

1. **Profile Summary Cards ([`.github/workflows/profile-cards.yaml`](.github/workflows/profile-cards.yaml))**
   - Runs daily at `00:00 UTC` (`cron: "0 0 * * *"`) or on manual `workflow_dispatch`.
   - Checks out `main` with `actions/checkout@v4` and runs `vn7n24fzkq/github-profile-summary-cards@release/4` using `GITHUB_TOKEN` and `github.repository_owner`.
   - Commits generated `tokyonight` SVG cards (`./profile-summary-card-output/tokyonight/3-stats.svg` and `2-most-commit-language.svg`) to the repository.
2. **Contribution Snake ([`.github/workflows/snake.yaml`](.github/workflows/snake.yaml))**
   - Runs every 12 hours (`cron: "0 */12 * * *"`), on pushes to `main`, or on manual `workflow_dispatch` (with a 10-minute timeout).
   - Generates `dist/github-snake.svg` and `dist/github-snake-dark.svg?palette=github-dark` via `Platane/snk/svg-only@v3`.
   - Publishes `dist/` to the `output` branch using `crazy-max/ghaction-github-pages@v3.1.0`, which `README.md` renders inside a theme-aware `<picture>` element.

### Screenshots / Visuals

![Profile Automation Architecture](docs/architecture.svg)

```mermaid
flowchart LR
    T1["Cron 00:00 UTC / Manual"] --> W1["profile-cards.yaml"]
    W1 -->|"vn7n24fzkq/github-profile-summary-cards@release/4"| B1["main: profile-summary-card-output/tokyonight/*.svg"]
    T2["Cron */12h / Push to main / Manual"] --> W2["snake.yaml"]
    W2 -->|"Platane/snk/svg-only@v3"| D["dist/github-snake*.svg"]
    D -->|"crazy-max/ghaction-github-pages@v3.1.0"| B2["output branch"]
    B1 --> R["README.md"]
    B2 --> R
```

### Automation & Visual Stack

- **CI/CD**: GitHub Actions (`ubuntu-latest`, `permissions: contents: write`)
- **Profile Summary Cards**: `actions/checkout@v4`, `vn7n24fzkq/github-profile-summary-cards@release/4`
- **Contribution Snake**: `Platane/snk/svg-only@v3`, `crazy-max/ghaction-github-pages@v3.1.0`
- **Dynamic Profile Badges & Headers**: `capsule-render.vercel.app`, `readme-typing-svg.demolab.com`, `komarev.com`, `img.shields.io`, `skillicons.dev`, `streak-stats.demolab.com`

### Repository Structure

```text
Royson-salis-18/
├── .github/
│   └── workflows/
│       ├── profile-cards.yaml   # Daily GitHub profile summary card generator
│       └── snake.yaml           # 12-hour contribution graph snake generator
├── docs/
│   └── architecture.svg         # Automation & profile rendering diagram
└── README.md                    # GitHub profile README & repository docs
```

### Setup & Usage

No local runtime, server port, or custom environment variables are required—the workflows use the built-in `GITHUB_TOKEN` provided by GitHub Actions.

1. **Clone the repository**

   ```bash
   git clone https://github.com/Royson-salis-18/Royson-salis-18.git
   cd Royson-salis-18
   ```

2. **Verify GitHub Actions permissions** (if adapting to your own `<username>/<username>` repository)
   - In **Settings → Actions → General → Workflow permissions**, ensure **Read and write permissions** is enabled so `contents: write` can push to `main` and `output`.

3. **Trigger workflows manually** (optional, via [GitHub CLI](https://cli.github.com/))

   ```bash
   gh workflow run profile-cards.yaml
   gh workflow run snake.yaml
   ```
