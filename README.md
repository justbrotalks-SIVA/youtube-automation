YouTube Automation Agent
The open-source AI agent that runs a YouTube channel end to end, with you approving every video before it goes out.

It runs one channel—or an isolated portfolio of channels—end to end: spots outlier topics, ingests URLs or GitHub repos, writes scripts, generates narration and visuals, masters real MP4s to -14 LUFS broadcast loudness with kinetic captions and motion, dubs into 10 languages, exports multi-platform distribution packs, schedules approved videos, and learns from analytics and comments. It runs on your own machine with your own API keys—or 100% locally with Ollama and local TTS.

CI MIT License Node.js 18.17+ Releases

What's New
Latest Release (v3.0.0)
Multi-Channel Command Center & Isolated Workspaces
Manage multiple YouTube channels from one console (Multi-channel portfolio view + topbar channel switcher + /api/workspaces/*). Each channel gets its own isolated SQLite database, 0600 credential/OAuth store, media directories, readiness/approval/budget gates, and non-shared learning evidence—adopting existing single-channel setups into the default workspace with zero data loss.
Broadcast -14 LUFS Audio Mastering, Pronunciation Lexicon, TTS Fallback & Live SSE
Masters long-form videos, auto-ducked music mixes, vertical Shorts, and 10-language dubs to -14 LUFS (loudnorm=I=-14:TP=-1.5:LRA=11), applies a spoken-only Pronunciation Lexicon before TTS while keeping captions intact, falls back automatically across configured real TTS providers, streams live progress over Server-Sent Events (/api/events), and exposes every audio/caption/motion control directly in Channel setup.
Kinetic Captions, Ken Burns Motion, Stock B-Roll & Auto-Ducked Music
Added animated word-by-word .ass captions (kinetic-pop, karaoke-bold, clean-bottom, classic-srt) with active-word highlighting for Shorts and videos, paired with standard .srt tracks.
Upgraded free local video rendering with FFmpeg zoompan Ken Burns motion and varied xfade transitions (VIDEO_MOTION_EFFECT=kenburns).
Added free Pexels & Pixabay stock B-roll search and local caching (PEXELS_API_KEY, PIXABAY_API_KEY) with automatic Evidence Desk license provenance.
Added royalty-free background music mixing (BGM_TRACK_PATH, BGM_VOLUME) with FFmpeg sidechaincompress auto-ducking under narration.
100% Free Local Stack, Docker, npx CLI & Zero-Key Sandbox
Added Ollama (OLLAMA_MODEL, OLLAMA_BASE_URL) and LM Studio / vLLM (LOCAL_LLM_BASE_URL) local LLMs plus zero-key local narration via Kokoro / OpenAI-compatible TTS (KOKORO_TTS_URL), Edge-TTS (EDGE_TTS_VOICE), and Piper (PIPER_MODEL_PATH).
Added Local Studio Mode so you can generate real MP4s, Shorts, export packs, and dubs immediately without setting up Google Cloud Console OAuth first.
Added npm run demo — an isolated temporary SQLite sandbox pre-populated across every studio (publishing hard-blocked) so anyone can explore the dashboard in 5 seconds with zero API keys.
Added official Dockerfile, docker-compose.yml (with an optional --profile local Ollama service), render.yaml, and a full npx youtube-automation-agent CLI (create, demo, recipes, export-pack, receipt, mcp).
Content Opportunity Radar (Outlier Finder) & Localization / Dubbing Studio
Added Outlier Radar (Outlier radar view + /api/opportunities/*): detects competitor breakout videos (2.5x–10x above channel median), mines audience-requested themes, scores demand/fit/freshness/gap transparently without inventing missing signals, and feeds approved opportunities into Autonomous Operator planning.
Added Localization & Dubbing Studio (/api/content/:id/localizations): translates titles, descriptions, tags, scripts, and captions into 10 languages (Spanish, Hindi, Portuguese, French, German, Arabic, Japanese, Korean, Indonesian, Italian), muxes standalone dubbed MP4s reusing original visuals at zero extra video spend, enforces separate per-language approval, publishes localized metadata & captions via YouTube APIs, and generates a YouTube Studio multi-audio handoff checklist.
MCP Server, URL/GitHub Repo Ingest, Channel Recipes & Shareable Review Tools
Shipped a real JSON-RPC 2.0 stdio MCP Server (mcp/server.js) and reusable agent skill (skills/youtube-automation-agent/SKILL.md) for Claude Code, Cursor, Windsurf, and Antigravity (and fixed the legacy agents/content-strategy-agent-mcp.js entrypoint).
Added URL / GitHub Repo / Blog → Video + 3 Shorts ingestion (/api/ingest-url, --from-url) with SSRF protection and automatic Evidence Desk provenance, plus 5 one-click Viral Channel Recipes (faceless-history, ai-tech-digest, storytime-shorts, github-repo-explainer, quiz-did-you-know).
Added YouTube Feed Simulator (Desktop/Mobile & Dark/Light thumbnail legibility preview), Shareable Run Receipt Cards (1200×630 SVG + one-click X/Markdown copy), and Multi-Platform Export Packs (YouTube Shorts, TikTok, Instagram Reels, X Thread, LinkedIn).
