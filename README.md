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

I am a **Systems Builder** who turns scattered technologies into integrated machines. I work on real-time AI — voice agents, computer vision, streaming inference — and on the deployment layer that decides whether any of it actually reaches people.

---

### 🔧 Currently shipping

#### [`shipfree`](https://github.com/AryanRajMaurya/shipfree) — deploy an AI service for $0

A free tier is not a smaller paid tier. It is a different shape. Some work fits it beautifully — streaming a model response costs almost no CPU, because time spent waiting on a socket is not CPU time — and other work cannot fit at all.

`shipfree` is an Agent Skill that teaches any AI coding agent how to deploy an AI service under a zero-cost budget: the platform decision matrix, the limits that actually bite, the traps that account for most free-tier failures, and working templates.

What makes it different is that **every limit it quotes is verified by CI against the platform's own documentation source.** A weekly job re-reads the upstream docs, compares all 82 asserted values and opens an issue the moment one moves. A stale limit is worse than no limit, because it produces a deployment that looks correct and isn't.

One repository publishes to **twelve agent harnesses** — Claude Code, Codex, Cursor, Copilot, opencode, Kimi, Grok, Devin, Cline, Kiro, OpenClaw and the agents standard.

```bash
/plugin marketplace add AryanRajMaurya/shipfree
/plugin install shipfree@shipfree
```

---

#### [`IZGIV API`](https://izgiv.vercel.app) — one endpoint over every free LLM that exists

Free LLM endpoints fail in a dozen distinct ways: quota exhaustion, IP bans, retired models, silent 429s, hosts that only answer residential networks. This gateway aggregates the whole unstable free pool into one OpenAI-compatible endpoint where the caller never learns — and can never learn — which upstream answered.

Routing is keyless-first: all normal traffic rotates across anonymous upstreams (Pollinations Classic, Kilo Gateway, APIsFreeLLM, Free.ai) with per-call failover, and keyed routers engage only when the entire keyless pool is down. Publicly there are exactly three models — `izgiv-auto`, `izgiv-fast`, `izgiv-smart` — and every response is sanitized server-side, so no upstream model name, backend or plan tier ever leaks. A keyless caller and a key holder receive byte-identical error shapes; the 429 doesn't tell you which one you are.

Conversation state lives on the server. A request can be a single `message`; the gateway returns a `conversation_id` and replays stored history from Postgres on the next call, so clients never manage context themselves. Stateless `messages[]` callers keep working unchanged — both shapes hit the same chain.

Rate limiting exposed a serverless truth: in-memory counters scatter across lambda instances, so a sixth request in a minute could land on a fresh instance and pass. The limiter is now fixed-window buckets in shared Postgres with atomic upserts — 1 req/35s keyless, 5 req/min with a key — enforced identically on every instance, failing open if the database drops so chat never dies with it.

```bash
curl https://izgiv.vercel.app/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "hello"}'
# → {"choices":[{"message":{"content":"..."}}], "conversation_id": "..."}
```

The source is private; the API and its docs are live: **[izgiv.vercel.app](https://izgiv.vercel.app)** · **[docs](https://izgiv.vercel.app/docs)**

---

#### [`remotion-headless`](https://github.com/AryanRajMaurya/remotion-headless) — render Remotion where its CDN is blocked

Remotion fetches Chrome Headless Shell from `remotion.media` on its first render. On a locked-down host that download dies with `read ECONNRESET`, and the CLI has no mirror flag. This wrapper resolves the same pinned Chrome for Testing build from `storage.googleapis.com`, passes `--browser-executable`, and ships the Debian image that still builds when Alpine's `apk` CDN is unreachable.

It is three unrelated-looking failures with one shape: `npx remotion` resolving the core library (no `bin`) instead of `@remotion/cli`, the browser download, and `apk add: Permission denied`. CI renders a real 1080×1920 frame to prove the path.

---

#### [`waxwing`](https://aryanrajmaurya.github.io/waxwing/) — a crate-digger that plays

No backend, no accounts, no uploads. The files you already own get real playback: tags and covers parsed straight out of the files, a ten-band equalizer built on Web Audio, synced lyrics from any `.lrc`, artwork that decides the accent colour of the whole interface, and a spectrum analyser — all of it in a page that works offline.

<p>
  <a href="https://aryanrajmaurya.github.io/waxwing/">
    <img src="https://raw.githubusercontent.com/AryanRajMaurya/waxwing/main/docs/player.png" alt="Waxwing: cover art, spectrum, synced lyrics" width="640" />
  </a>
</p>

It finds music too: full-length concerts and Creative Commons records from the Internet Archive, and Apple's official 30-second previews of the mainstream catalogue with a link to buy — preview-source badges on every row. (Deliberately absent: scraping download rips. Everything here is performer-permitted, openly licensed, or granted by its publisher.)

It also plays YouTube songs, inside [YouTube's own embed](https://github.com/AryanRajMaurya/waxwing#plays-youtube-inside-youtube) — the one playback route the publishers have actually agreed to. A pasted link joins the queue next to your local files with its real title and channel, and the transport, seek, volume and lyric clock all work on it. The equalizer deliberately does not apply to YouTube tracks; the audio never leaves YouTube's player, and the app says so instead of letting you push a slider that changes nothing.

65 tests, and on every push CI boots the app in headless Chrome and — when the sandbox allows both search engines — drives a full search-and-cue pass with mocked APIs before it deploys. in headless Chrome and refuses to deploy it if the first paint fails. **[Open it](https://aryanrajmaurya.github.io/waxwing/)** — if it looks stale, one hard reload outgrows the old cache.

---

### 🔬 Research

Lead-authored, Springer-format, 2026.

| Work | Result |
| --- | --- |
| **Coordinate Attention-Enhanced YOLO11 for Small UAV Surveillance** | +4.2% mAP@0.5, 15% fewer false positives on small, high-velocity UAVs |
| **Spatio-Temporal Reasoning for Motorcycle Safety Compliance** | +8.7% temporal tracking accuracy, 45+ FPS real-time reporting |

Both target the same failure mode: a single frame is not enough evidence. Objects are small, fast and frequently occluded, so the work is about retaining spatial detail where it matters and rejecting single-frame errors with temporal consensus.

---

### 🌐 The IZGIV ecosystem — under remake

The ecosystem is being rebuilt from the ground up, node by node, with the
infrastructure finally matching the ambition. The nodes below are the ones
already designed and being re-implemented; the live subdomains return as
each one ships.

| Node | Focus | Status |
| :--- | :--- | :--- |
| **shipfree** | Agent Skill for zero-cost AI deployment | **Live** |
| **waxwing** | Crate-digging browser player — your files, Apple previews, full archive.org recordings, YouTube via its own embed | **[Live](https://aryanrajmaurya.github.io/waxwing/)** |
| **@TheIZGIV** | Autonomous content agent — runs a YouTube, Instagram and Facebook channel with no human in the publishing loop | **Live** |
| **friday** | Agentic voice assistant, RAG-backed memory | Under remake |
| **llama** | Free LLM API gateway — keyless-first multi-upstream failover, server-side context, chat + image gen | **[Live](https://izgiv.vercel.app)** ✅ |
| **groq** | Groq/Llama chat panel | [izgiv-groq.vercel.app](https://izgiv-groq.vercel.app) ⚠️ |
| **stream** | High-fidelity music streaming | [izgiv-stream.vercel.app](https://izgiv-stream.vercel.app) |
| **chat** | Ephemeral encrypted chat — no accounts, no logs | [izgiv-chat.levelingdragon.workers.dev](https://izgiv-chat.levelingdragon.workers.dev) |
| **image** | AI image generation hub | [izgiv-image.vercel.app](https://izgiv-image.vercel.app) |
| **wallpaper** | Premium HD wallpaper library | [thewallpaper.vercel.app](https://thewallpaper-ieffh3zjw-levelingdragons-projects.vercel.app) ✅ |
| **desktop** | Futuristic OS simulation | Under remake |
| **hymn** | AI voice assistant — conversations stay local | [izgiv-hymn.vercel.app](https://izgiv-hymn.vercel.app) |
| **armage** | Python Flask web app | [armage.izgiv.tech](https://armage.izgiv.tech) |
| **chatroom** | Real-time chat engine — SQLite DO + WebSocket | [izgiv-chatroom.levelingdragon.workers.dev](https://izgiv-chatroom.levelingdragon.workers.dev) |
| **monarch** | Python bot framework | Planned |
| **studio** | Next.js 15 creative studio | Planned |
| **moody** | AI mood analysis | [moody.izgiv.tech](https://moody.izgiv.tech) |
| **mail** | Verbal mail server | Planned |

The pattern across all of them is the same one `shipfree` encodes: cheap
tiers are a different shape, and knowing the shape is the whole game.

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

Everything else in the ecosystem is being rebuilt node by node.

---

### 🛠️ Technical Arsenal
<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,electron,nodejs,flask,fastapi,docker,cloudflare,linux,git,postgres,mongodb,redis" />
</p>

- **AI/ML**: PyTorch, YOLOv8/v11, OpenCV, BLIP-2, coordinate attention, Albumentations
- **Agents**: Model Context Protocol, LiveKit, Gemini Live, LangChain, RAG, Mem0, Chroma, n8n, MCP tool execution
- **Realtime**: WebRTC, WebSockets, Durable Objects, streaming inference, 10-band WebAudio EQ
- **Media**: FFmpeg, MoviePy, Librosa, Edge-TTS, beat-synchronous editing, autonomous publishing agents
- **Edge & infra**: Cloudflare Workers, D1, KV, R2, Queues, Durable Objects, Docker, Wrangler, Vercel
- **Languages**: Python, TypeScript, JavaScript, SQL, C/C++, HTML/CSS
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
- **Profile visits**: <img src="https://komarev.com/ghpvc/?username=AryanRajMaurya&color=blueviolet&style=flat-square" align="center" />

**[@TheIZGIV](https://www.youtube.com/@theizgiv)** is where the autoposter lives — an
autonomous content agent that writes, edits and publishes to YouTube,
Instagram and Facebook with no human in the publishing loop. It runs the
channel, not just the tooling.
- 
**YouTube**: [@TheIZGIV](https://www.youtube.com/@theizgiv)
- **Instagram**: [@TheIZGIV](https://www.instagram.com/theizgiv/)
- **Facebook**: [@TheIZGIV](https://www.facebook.com/theizgiv)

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
