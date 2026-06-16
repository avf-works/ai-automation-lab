# AI Automation Lab

Hands-on learning lab covering AI workflow automation, self-hosted infrastructure, n8n pipeline development, and AI-assisted knowledge management. Built through real project work — documented as it progresses.

> Skills here are foundational and hands-on. Built through iteration, troubleshooting, and building from scratch — not formal coursework.

---

## Stack

| Layer | Tools |
|---|---|
| Knowledge base | Obsidian · Markdown · Git |
| Automation engine | n8n (self-hosted) |
| VPS | Hostinger · AlmaLinux 8 |
| Containers | Docker |
| Secure remote access | Twingate (zero-trust tunnel) |
| Local LLM | Ollama (CPU mode) |
| LLM routing | LiteLLM |
| Agent framework | OpenSwarm |
| AI assistants | Claude Code · Codex · Gemini CLI |

---

## Projects

### Morning Brief v3.0
Daily email digest delivered to Telegram via n8n.

- Reads 3 Gmail accounts (inbox + spam folders) on a schedule
- Scores each email with a multi-signal spam detector — bad TLD, fear keywords, all-caps patterns, subdomain stacking — with a trusted-sender allowlist
- Routes results: spam → auto-move and label | legit → LLM summarization | borderline → watch list
- Formats and delivers a clean HTML-safe brief to Telegram every morning

**Skills:** n8n workflow design · Gmail OAuth multi-account · LLM API integration · Telegram bot output · spam scoring logic

---

### Job Scraper v8.0
Multi-source job scraping and ranking pipeline built in n8n.

- Pulls from 10+ job boards: RemoteOK, Remotive, JSearch, Arbeitnow, Himalayas, Jobicy, NoDesk, Pangian, TheMuse, WeWorkRemotely, WorkingNomads
- LLM ranks each job against target role criteria
- Content-fingerprint deduplication prevents the same posting from multiple boards reaching the output
- Enriches each job with recruiter/company contact data via Serper search
- Routes matched jobs to the appropriate resume variant and sends a formatted Telegram alert
- Includes a 35-test eval suite and a Reset Dedup Store utility workflow

**Skills:** multi-source API integration · dedup logic design · LLM ranking · contact enrichment · eval-driven iteration · workflow troubleshooting

---

### Breakout Scanner v3.0
Market signal monitoring workflow in n8n.

- Scans a ticker watchlist on a cron schedule
- Evaluates breakout conditions
- Delivers formatted Telegram alerts when conditions are met

**Skills:** scheduled automation · conditional routing · Telegram alert formatting

---

### Context Knowledge Base (CKB)
Obsidian vault maintained as a personal AI-assisted wiki.

- Cross-linked markdown pages organized by project, lesson type, and reference
- 60+ documented lessons-learned entries across 12+ build sessions
- Reusable prompt library, 30 skill definitions, and AI configuration files
- Git-backed with session logs and handoff documents so AI sessions resume with full context
- YAML frontmatter on all structured pages for consistent searchable metadata

**Skills:** knowledge management · technical documentation · context engineering · Obsidian · Git workflow

---

### Resume Optimization Pipeline
AI-assisted resume production system with role-targeted variants.

- 7 tailored resume variants for different target roles (AI/L&D, QA/Eval, PowerApps, Knowledge Base, Prompt & Automation, Systems Support, Capture Analyst)
- Each variant generated and refined using Claude with ATS keyword optimization
- A custom routing skill matches the right resume to a given job description
- Production files use consistent custom Word styling (centered header, blue accents, Calibri-style typography)

**Skills:** AI-assisted content production · ATS optimization · prompt engineering · document automation

---

### Etsy Business Swarm *(in development)*
4-agent OpenSwarm setup for a digital product business.

- Agents: SEO, Sales, Marketing, Product
- Built on a fork of the OpenSwarm framework
- Generates product copy, brand voice guides, listing text, launch plans, and TikTok scripts

**Skills:** multi-agent framework setup · OpenSwarm · agentic workflow design

---

## Skills Demonstrated

- AI workflow automation (n8n, multi-source pipelines)
- Knowledge management (Obsidian, cross-linked markdown, YAML frontmatter)
- Prompt engineering and context engineering
- Technical documentation (session logs, handoffs, lessons learned, API deploy patterns)
- VPS administration — foundational (Linux, Docker, SSH)
- Zero-trust network access (Twingate setup)
- Local LLM exposure — foundational (Ollama, LiteLLM routing)
- Git-based sync and version control
- Resume optimization pipeline (AI-assisted, ATS-aware, 7 tailored variants)
- Multi-agent framework exposure (OpenSwarm)

---

## Contact

**Ashton Valente-Feliciano**
280467547+ashtonfeliciano@users.noreply.github.com
LinkedIn: linkedin.com/in/ashtonavf
