# Mr Pro PrimeX YouTube Studio

<p align="center">
  <img src="./assets/banner.png" alt="Mr Pro PrimeX YouTube Studio Banner" width="100%" />
</p>

<p align="center">
  <strong>Created by daryakhan ABRO</strong> (<a href="https://github.com/daryakhanabro28-collab">@daryakhanabro28-collab</a>) &bull;
  Official Channel: <a href="https://youtube.com/@mrproprimex?si=m7dD_x7QYG43avYv">Mr Pro PrimeX on YouTube</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Namespace-YOUTUBE-ff2a44?style=flat-square" alt="Namespace: YOUTUBE" />
  <img src="https://img.shields.io/badge/Commands-31-1f6feb?style=flat-square" alt="31 Commands" />
  <img src="https://img.shields.io/badge/Language-Roman%20Urdu%20%2F%20Hinglish-2ea44f?style=flat-square" alt="Roman Urdu / Hinglish" />
  <img src="https://img.shields.io/badge/Budget%20Unit-PKR-8957e5?style=flat-square" alt="PKR Budgets" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="MIT License" />
</p>

---

**Mr Pro PrimeX YouTube Studio** is an isolated, production-ready AI skill designed specifically for the **[Mr Pro PrimeX](https://youtube.com/@mrproprimex?si=m7dD_x7QYG43avYv)** YouTube channel. It combines content strategy, trend research, thumbnail creative direction, SEO packaging, scripting, and production planning inside a strict `YOUTUBE`-prefixed command namespace.

> **Creator & Maintainer:** **daryakhan ABRO** — [GitHub @daryakhanabro28-collab](https://github.com/daryakhanabro28-collab) · [YouTube @mrproprimex](https://youtube.com/@mrproprimex?si=m7dD_x7QYG43avYv)

---

## Key Highlights

- **Strict Namespace Isolation:** Every command starts with `YOUTUBE` so this skill never collides with, modifies, or overrides other installed AI skills.
- **31 Dedicated Commands:** Full coverage from trend research to storyboards, editing guides, sound design, PKR budgets, and retention plans.
- **5-Studio Video Packaging:** Selecting an idea triggers copy-ready outputs across Thumbnail, Title, Description, Tag, and Production studios.
- **Pakistani & South Asian Context:** Practical ideas, affordable local prop alternatives, PKR budget estimates, and clear **Roman Urdu / Hinglish** output with professional English YouTube terminology.
- **Original, Safe & Honest:** Inspired by the storytelling craft of MrBeast, Mr Indian Hacker, and Crazy XYZ—without copying content, encouraging unsafe stunts, fabricating statistics, or promising guaranteed virality.

---

## Content Direction

- Real-life challenges & creative competitions
- Friends-based challenges & funny videos
- Interesting, safe, and supervised experiments
- Unique social challenges & entertainment concepts
- Creative real-world concepts tailored for South Asian audiences

---

## Installation

### Option 1: Workspace Skill (Project-Level)
Copy the skill folder into your workspace's `.agents/skills/` directory:

```bash
git clone https://github.com/daryakhanabro28-collab/Mr-Pro-PrimeX-YouTube-Studio.git
mkdir -p .agents/skills
cp -r Mr-Pro-PrimeX-YouTube-Studio/skills/mr-pro-primex-youtube-studio .agents/skills/
```

### Option 2: Global Skill (Antigravity / Gemini)
Copy the skill folder into your global skills directory so it works across conversations:

```bash
git clone https://github.com/daryakhanabro28-collab/Mr-Pro-PrimeX-YouTube-Studio.git
mkdir -p ~/.gemini/skills
cp -r Mr-Pro-PrimeX-YouTube-Studio/skills/mr-pro-primex-youtube-studio ~/.gemini/skills/
```

### Verify Isolation
All commands must use the `YOUTUBE` prefix:

- **Correct:** `YOUTUBE START CONTENT RESEARCH`
- **Incorrect:** `START CONTENT RESEARCH`

---

## Quick Start Workflow

1. **Start a research session** (default start command):
   ```text
   YOUTUBE START CONTENT RESEARCH
   ```
   Generates **10 original video ideas**, each with concept, challenge rules, team requirements, PKR budget, props, location, difficulty, entertainment potential, thumbnail potential, and safety notes—then pauses for your pick.

2. **Select an idea** from the latest list:
   ```text
   YOUTUBE SELECT IDEA 4
   ```
   Automatically activates **Complete Video Packaging** mode for Idea #4.

3. **Go deeper with any production command**, for example:
   ```text
   YOUTUBE CREATE VIDEO SCRIPT
   YOUTUBE CREATE THUMBNAIL PROMPTS
   YOUTUBE BUDGET PLANNER
   YOUTUBE AUDIENCE RETENTION PLAN
   ```

---

## Complete Video Packaging Studios

| Studio | What It Delivers |
| --- | --- |
| **Thumbnail Studio** | 3 unique concepts, placement, expressions, lighting, colors, text, and 3 detailed AI image prompts (`16:9`, `1280 × 720 px`, mobile-friendly) |
| **Title Studio** | 10 click-worthy, relevant titles with the strongest recommended title highlighted |
| **Description Studio** | Strong opening hook, summary, keywords, engagement prompt, Mr Pro PrimeX subscribe reminder, and hashtags |
| **Tag Studio** | Copy-ready comma-separated SEO tags (topic, long-tail, challenge keywords, `Mr Pro PrimeX`) |
| **Production Studio** | Storyline, hook, scene-by-scene shooting plan, camera angles/movements, B-roll, SFX, music, editing instructions, and CTA |

---

## Command Registry (31 Commands)

See [`COMMANDS.md`](./COMMANDS.md) for the complete copy-ready list across all six categories:

| Category | Count | Sample Command |
| --- | :---: | --- |
| A. Content Research | 5 | `YOUTUBE START CONTENT RESEARCH` |
| B. Video Selection | 3 | `YOUTUBE SELECT IDEA [NUMBER]` |
| C. Thumbnail Studio | 5 | `YOUTUBE CREATE THUMBNAIL PROMPTS` |
| D. SEO Studio | 5 | `YOUTUBE GENERATE TITLES` |
| E. Video Production | 7 | `YOUTUBE CREATE VIDEO SCRIPT` |
| F. Advanced Production | 6 | `YOUTUBE BUDGET PLANNER` |

---

## Repository Structure

```text
Mr-Pro-PrimeX-YouTube-Studio/
├── assets/
│   └── banner.png                        # Repository header banner
├── skills/
│   └── mr-pro-primex-youtube-studio/
│       └── SKILL.md                      # Main installable skill definition
├── COMMANDS.md                           # Copy-ready reference for all 31 commands
├── CONTRIBUTING.md                       # Contribution & isolation guidelines
├── LICENSE                               # MIT License (Copyright © 2026 daryakhan ABRO)
├── .gitignore                            # OS & editor ignores
└── README.md                             # Project overview & setup guide
```

---

## Creative & Safety Principles

- Original concepts only—no direct copying or repetitive ideas.
- No dangerous stunts, unsafe unsupervised experiments, trespassing, or harassment.
- Expensive concepts are adapted into realistic PKR-friendly alternatives.
- No fabricated statistics, unverified trend claims, or promised virality.
- Reference photos are preserved accurately when drafting thumbnail prompts.

---

## Contributing

Contributions are welcome! Please read [`CONTRIBUTING.md`](./CONTRIBUTING.md) first to make sure any proposed change preserves the `YOUTUBE` namespace isolation and safety standards.

---

## Author & License

- **Author:** **daryakhan ABRO** ([@daryakhanabro28-collab](https://github.com/daryakhanabro28-collab))
- **Channel:** [Mr Pro PrimeX](https://youtube.com/@mrproprimex?si=m7dD_x7QYG43avYv)
- **License:** Released under the [MIT License](./LICENSE).
