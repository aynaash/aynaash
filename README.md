# Yussuf Hersi

**Software Engineer in Nairobi, Kenya · Creator of [NextDeploy](https://github.com/aynaash/NextDeploy)** · Building Go infrastructure tools, self-hosted Next.js deployment engines, and developer systems at **[hersi.dev](https://hersi.dev)**.

---

### Flagship Project — [NextDeploy v1.0.0](https://github.com/aynaash/NextDeploy)

**[NextDeploy](https://nextdeploy.org)** ([showcase](https://hersi.dev/nextdeploy) · [case study](https://hersi.dev/case-studies/nextdeploy) · [docs](https://nextdeploy.org)) is an open-source, self-hosted deployment engine for **Next.js 14, 15, and 16** (Turbopack + Webpack) written in Go. No monthly platform bill. No vendor lock-in.

```bash
curl -sSf https://nextdeploy.org/install.sh | sh
nextdeploy init && nextdeploy ship
```

- **NextCore Build Intelligence (`metadata.json`)** — Static route classification (Static, SSR, ISR, API, Middleware), external integration detection, ISR revalidation awareness, secret cross-referencing, and git provenance before a single file uploads.
- **Linux VPS Target (`nextdeployd`)** — Atomic zero-downtime port-swap, 5-release rollback ring buffer, Caddy auto-TLS, **Coraza WAF (OWASP CRS)**, Fail2Ban, **HMAC-SHA256** signed CLI-to-daemon commands, and systemd sandboxing (`DynamicUser`, `ProtectSystem=strict`, `PrivateTmp`).
- **AWS Serverless Target** — One-command provisioning of Lambda + HTTP bridge adapter, S3 static assets, CloudFront with OAC, ACM TLS, and AWS Secrets Manager + Lambda Extension.
- **Cloudflare Workers Target** — Global zero-cold-start edge compute with R2, D1, KV, and Hyperdrive bindings.
- **Agent Trace & Continuity (`:4044`)** — Tracks mental models, prompts, and diffs of AI coding agents (Antigravity, Claude Code, Cursor) with 1-command developer takeover.

---

### Other Open-Source Work

- **[Handoff](https://github.com/aynaash/handoff)** — Universal continuity layer for AI coding agent sessions (Claude Code, Antigravity, Kiro) preserving context, diffs, and verification state · [writeup](https://hersi.dev/blog/building-handoff-universal-ai-agent-continuity)
- **[NextDeploy VPS Template](https://github.com/aynaash/nextdeploy-vps-template)** — Next.js + Better Auth + Neon Postgres starter that deploys to your own VPS in one command (`nextdeploy ship`)
- **[Wasiliano](https://github.com/aynaash/wasiliano)** — Minimal, SMTP-first email library for Bun and Next.js using Notion as a CMS without SaaS lock-in · [docs](https://wasiliano.dev) · [case study](https://hersi.dev/case-studies/wasiliano)
- **[RamReaper](https://github.com/aynaash/ramreaper)** — Stdlib-only Linux Go daemon that reaps runaway memory-hungry processes with protected-shell safeguards and a terminal dashboard
- **[Golangcodes](https://github.com/Golangcodes/golangcodes)** — Open-source educational portal, guides, and developer tools for learning Go · [site](https://golangc.codes)
- **[Stingo](https://github.com/aynaash/stingo)** — Declarative video-as-text engine in TypeScript and FFmpeg where cuts land on the beat · [demo](https://aynaash.github.io/stingo/)

### Core Stack

- **Languages:** Go (Golang), TypeScript, JavaScript, Python, SQL, Zig
- **Infrastructure & Cloud:** Linux, systemd, Caddy, Coraza WAF, AWS (Lambda, S3, CloudFront, ACM, Secrets Manager), Cloudflare Workers (R2, D1, KV), Docker, PostgreSQL
- **Web & Tooling:** Next.js 14/15/16, React, Bun, Node.js, Drizzle, GitHub Actions

### Writing & Talks

- **[Engineering Notes & Essays](https://hersi.dev/blog)** — Field notes on NextDeploy, Go, self-hosted Next.js, and production infrastructure
- **[The New Engineering Equation](https://hersi.dev/essay)** — On specification, deterministic verification loops, and guiding autonomous agents
- **[NextDeploy at Fulsec '26](https://hersi.dev/talks/nextdeploy)** — Conference talk & slide deck on deploying full-stack apps to your own VPS
- **[Case Studies](https://hersi.dev/case-studies)** · **[Shipped Log](https://hersi.dev/shipped)** · **[CV / Resume](https://hersi.dev/cv)**

### Find Me

[hersi.dev](https://hersi.dev) · [NextDeploy](https://hersi.dev/nextdeploy) · [About](https://hersi.dev/about) · [LinkedIn](https://www.linkedin.com/in/yussuf-sheikh-36743826a/) · [X (@hersiyussuf)](https://x.com/hersiyussuf) · [YouTube](https://youtube.com/@hersiyussuf) · [Instagram](https://instagram.com/hersi.dev) · [yussuf@hersi.dev](mailto:yussuf@hersi.dev) · [Buy Me a Coffee](https://buymeacoffee.com/hersi)

<sub>Currently building: **[NextDeploy](https://github.com/aynaash/NextDeploy)** v1.0.0 and writing field notes at [hersi.dev](https://hersi.dev).</sub>
