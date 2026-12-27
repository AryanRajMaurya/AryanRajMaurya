# <p align="center"> ARYAN RAJ MAURYA</p>
<p align="center">
  <svg width="800" height="200" viewBox="0 0 800 200" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" style="stop-color:#4f46e5;stop-opacity:1" />
        <stop offset="100%" style="stop-color:#818cf8;stop-opacity:1" />
      </linearGradient>
    </defs>
    <rect width="800" height="200" rx="40" fill="url(#grad1)" opacity="0.1" />
    <text x="50%" y="55%" text-anchor="middle" font-family="Arial, sans-serif" font-size="44" font-weight="900" fill="white" font-style="italic" letter-spacing="2">
      SYSTEMS BUILDER
    </text>
    <text x="50%" y="75%" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" font-weight="bold" fill="white" opacity="0.4" letter-spacing="8">
      APPLIED AI · REALTIME · OPEN SOURCE
    </text>
  </svg>
</p>

<p align="center">
  <a href="https://github.com/AryanRajMaurya"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://linkedin.com/in/AryanRajMaurya"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/AryanRajMaurya/shipfree"><img src="https://img.shields.io/badge/shipfree-4f46e5?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://instagram.com/aryanrajmauryavanshi"><img src="https://img.shields.io/badge/@aryanrajmauryavanshi-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <a href="mailto:aryanrajmauryavanshi@gmail.com"><img src="https://img.shields.io/badge/email-4f46e5?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.youtube.com/@theizgiv"><img src="https://img.shields.io/badge/YouTube-@TheIZGIV-FF0000?style=for-the-badge&logo=youtube&logoColor=white" /></a>
  <a href="https://www.instagram.com/theizgiv/"><img src="https://img.shields.io/badge/Instagram-@TheIZGIV-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <a href="https://www.facebook.com/theizgiv"><img src="https://img.shields.io/badge/Facebook-@TheIZGIV-0866FF?style=for-the-badge&logo=facebook&logoColor=white" /></a>
  <a href="https://discord.gg/T2uZnVfQPw"><img src="https://img.shields.io/badge/izgiv-5865F2?style=for-the-badge&logo=discord&logoColor=white" /></a>
</p>

---

### 🧬 The Core Directive
> "I may not know everything yet, but I trust myself to figure it out faster than most... and that's enough to keep me moving."

**Systems Builder** — scattered technologies into integrated machines: real-time AI (voice agents, computer vision, streaming inference) and the deployment layer that gets it to people.

---

### 🔧 Currently shipping

#### [`shipfree`](https://github.com/AryanRajMaurya/shipfree) — deploy an AI service for $0

Agent Skill that teaches any AI coding agent to deploy under a zero-cost budget: platform matrix, the limits that actually bite, working templates. All 82 quoted limits are re-verified weekly by CI against the platform's own docs — a stale limit produces a deployment that looks correct and isn't. One repo publishes to twelve agent harnesses.

```bash
/plugin marketplace add AryanRajMaurya/shipfree
/plugin install shipfree@shipfree
```

---

#### [`IZGIV API`](https://izgiv.vercel.app) — one endpoint over every free LLM that exists

OpenAI-compatible gateway over the unstable free-LLM pool: keyless-first rotation across anonymous upstreams with silent failover, three opaque aliases (`izgiv-auto` / `izgiv-fast` / `izgiv-smart`) that never leak backend or tier, server-side conversation context via `conversation_id`, and Postgres-backed rate limiting that survives serverless instance scatter. Source private; API and docs live.

```bash
curl https://izgiv.vercel.app/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "hello"}'
```

---

#### [`remotion-headless`](https://github.com/AryanRajMaurya/remotion-headless) — render Remotion where its CDN is blocked

Resolves the pinned Chrome for Testing build from `storage.googleapis.com` instead of `remotion.media`, passes `--browser-executable`, and ships the Debian image that still builds when Alpine's `apk` CDN is unreachable. CI renders a real 1080×1920 frame to prove the path.

---

#### [`waxwing`](https://aryanrajmaurya.github.io/waxwing/) — a crate-digger that plays

No backend, no accounts, no uploads. Your own files with real playback: tags and covers parsed from the files, ten-band Web Audio EQ, synced `.lrc` lyrics, artwork-driven accent colours, spectrum analyser — all offline. Plus full-length Internet Archive concerts and CC records, Apple's official 30-second previews with buy links, and YouTube tracks inside YouTube's own embed. 65 tests; CI boots the app in headless Chrome before every deploy. **[Open it](https://aryanrajmaurya.github.io/waxwing/)**

<p>
  <a href="https://aryanrajmaurya.github.io/waxwing/">
    <img src="https://raw.githubusercontent.com/AryanRajMaurya/waxwing/main/docs/player.png" alt="Waxwing: cover art, spectrum, synced lyrics" width="640" />
  </a>
</p>

---

### 🔬 Research

Lead-authored, Springer-format, 2026. Both target the same failure mode: a single frame is not enough evidence.

| Work | Result |
| --- | --- |
| **Coordinate Attention-Enhanced YOLO11 for Small UAV Surveillance** | +4.2% mAP@0.5, 15% fewer false positives on small, high-velocity UAVs |
| **Spatio-Temporal Reasoning for Motorcycle Safety Compliance** | +8.7% temporal tracking accuracy, 45+ FPS real-time reporting |

---

### 🌐 The IZGIV ecosystem — under remake

Rebuilt node by node; live subdomains return as each one ships.

| Node | Focus | Status |
| :--- | :--- | :--- |
| **shipfree** | Agent Skill for zero-cost AI deployment | **Live** |
| **waxwing** | Browser music player — local files, archive.org, Apple previews, YouTube embed | **[Live](https://aryanrajmaurya.github.io/waxwing/)** |
| **@TheIZGIV** | Autonomous content agent — runs YouTube/Instagram/Facebook, no human in the loop | **Live** |
| **llama** | Free LLM API gateway — keyless-first failover, server-side context | **[Live](https://izgiv.vercel.app)** ✅ |
| **friday** | Agentic voice assistant, RAG-backed memory | Under remake |
| **groq** | Groq/Llama chat panel | [izgiv-groq.vercel.app](https://izgiv-groq.vercel.app) ⚠️ |
| **stream** | High-fidelity music streaming | [izgiv-stream.vercel.app](https://izgiv-stream.vercel.app) |
| **chat** | Ephemeral encrypted chat — no accounts, no logs | [izgiv-chat.levelingdragon.workers.dev](https://izgiv-chat.levelingdragon.workers.dev) |
| **image** | AI image generation hub | [izgiv-image.vercel.app](https://izgiv-image.vercel.app) |
| **wallpaper** | Premium HD wallpaper library | [thewallpaper.vercel.app](https://thewallpaper.vercel.app) ✅ |
| **chatroom** | Real-time chat engine — SQLite DO + WebSocket | [izgiv-chatroom.levelingdragon.workers.dev](https://izgiv-chatroom.levelingdragon.workers.dev) |
| **hymn** | AI voice assistant — conversations stay local | [izgiv-hymn.vercel.app](https://izgiv-hymn.vercel.app) |
| **armage** | Python Flask web app | [armage.izgiv.tech](https://armage.izgiv.tech) |
| **moody** | AI mood analysis | [moody.izgiv.tech](https://moody.izgiv.tech) |
| **desktop** | Futuristic OS simulation | Under remake |
| **monarch** | Python bot framework | Planned |
| **studio** | Next.js 15 creative studio | Planned |
| **mail** | Verbal mail server | Planned |

---

### 📦 Open source

<!-- live:begin -->
| Repository | What it is | Stars | Last push |
| --- | --- | ---: | --- |
| [`AryanRajMaurya`](https://github.com/AryanRajMaurya/AryanRajMaurya) | _no description yet_ | 2 | 2026-10-22 |
| [`freetier`](https://github.com/AryanRajMaurya/freetier) | Will it fit? — the free-tier planner for AI services. Limits verified against upstream documentation by CI, not remembered. | 1 | 2026-10-22 |
| [`linkedin-engine`](https://github.com/AryanRajMaurya/linkedin-engine) | Publish what you actually shipped. An Agent Skill for LinkedIn: drafts built from real GitHub artefacts, a quality gate that refuses posts which read as generated, and your profile managed from a versioned file. | 0 | 2026-10-22 |
| [`linkedin-mcp`](https://github.com/AryanRajMaurya/linkedin-mcp) | A Model Context Protocol server for LinkedIn, with a quality gate that refuses posts which read as generated. Official API, no browser automation. | 0 | 2026-10-22 |
| [`plancks-constant-iitk`](https://github.com/AryanRajMaurya/plancks-constant-iitk) | _no description yet_ | 0 | 2026-10-22 |
| [`waxwing`](https://github.com/AryanRajMaurya/waxwing) | [A browser player for the music you already own](https://aryanrajmaurya.github.io/waxwing/) — type a name and hear it: full archive.org concerts and CC records, Apple 30″ previews with buy links, your own files — one queue, offline, with EQ and synced lyrics. | 0 | 2026-10-28 |
| [`shipfree`](https://github.com/AryanRajMaurya/shipfree) | Deploy an AI service for $0 — streaming APIs, realtime agents, RAG endpoints and background jobs on free tiers, with machine-verified limits. | 0 | 2026-10-22 |
| [`TheIZGIV`](https://github.com/AryanRajMaurya/TheIZGIV) | IZGIV is a premium, AI-powered desktop music player built for those who value minimalist aesthetics, high-fidelity audio, and a seamless cloud-local hybrid experience. | 5 | 2026-04-03 |
<!-- live:end -->

---

### 🛠️ Technical Arsenal
<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,electron,nodejs,flask,fastapi,docker,cloudflare,linux,git,postgres,mongodb,redis" />
</p>

- **AI/ML**: PyTorch, YOLOv8/v11, OpenCV, BLIP-2, coordinate attention, Albumentations
- **Agents**: MCP, LiveKit, Gemini Live, LangChain, RAG, Mem0, Chroma, n8n
- **Realtime**: WebRTC, WebSockets, Durable Objects, streaming inference, WebAudio
- **Media**: FFmpeg, MoviePy, Librosa, Edge-TTS, autonomous publishing agents
- **Edge & infra**: Cloudflare Workers/D1/KV/R2/Queues, Docker, Vercel
- **Languages**: Python, TypeScript, JavaScript, SQL, C/C++
- **Environment**: CachyOS/Arch + Hyprland, Linux // Windows

---

### 📊 Stats
<p align="center">
  <img src="https://img.shields.io/github/stars/AryanRajMaurya?style=for-the-badge&logo=github&color=4f46e5" />
  <img src="https://img.shields.io/github/followers/AryanRajMaurya?style=for-the-badge&logo=github&color=818cf8" />
  <img src="https://img.shields.io/github/commit-activity/y/AryanRajMaurya?style=for-the-badge&logo=github&color=c7d2fe" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=AryanRajMaurya&theme=tokyonight" width="100%" />
</p>

---

### 🤝 Connect
- **LinkedIn**: [AryanRajMaurya](https://linkedin.com/in/AryanRajMaurya)
- **Email**: [aryanrajmauryavanshi@gmail.com](mailto:aryanrajmauryavanshi@gmail.com)
- **Discord**: `@izgiv` — [join the community](https://discord.gg/T2uZnVfQPw)
- **[@TheIZGIV](https://www.youtube.com/@theizgiv)**: autonomous content agent running [YouTube](https://www.youtube.com/@theizgiv) · [Instagram](https://www.instagram.com/theizgiv/) · [Facebook](https://www.facebook.com/theizgiv) — no human in the publishing loop
- **Profile visits**: <img src="https://komarev.com/ghpvc/?username=AryanRajMaurya&color=blueviolet&style=flat-square" align="center" />

<p align="center">
  <img src="https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner-direct-single.gif" width="100%" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./images/github-snake.svg" />
  <img alt="github-snake" src="./images/github-snake.svg" style="width: 100%;" />
</picture>

---

<p align="center">
  <i>"Designing the intelligence that designs the future."</i>
</p>
