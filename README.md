# ai-stack-verdicts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/SajithKSwami/ai-stack-verdicts/issues)

**90+ AI tooling repos evaluated with actual verdicts — what I installed, what I skipped, and the reasoning behind each. No vibes, no affiliate links, no "awesome" lists.**

Every curated list tells you what exists. Almost none tell you what to *do*. This is a decision log, not a directory: every Claude Code skill, agent framework, and AI tool repo I've evaluated for my own production stack, with a verdict and the reasoning that produced it.

I'm a talent acquisition practitioner with 19 years in recruiting who builds AI-powered workflows — a job-application pipeline, a knowledge-graph wiki, agent harnesses, content systems. I don't have an infrastructure team. Every install has to earn its maintenance cost. That constraint is the filter, and it's why a 104K-star repo can get a SKIP while a 109-star one gets a STRONG INSTALL.

---

## The verdict system

| Verdict | Meaning |
|---|---|
| ✅ **INSTALLED** | Running in my stack today, in active use |
| 🟢 **INSTALL** | Approved — clear fit, queued for setup |
| 📌 **ADD** | Bookmark it — high-signal reference, no install needed |
| 🟡 **EVALUATE** | Promising but unproven for my workflow — testing or holding |
| 📚 **REFERENCE** | Read it, learn from it, don't install it |
| ❌ **SKIP** | Evaluated and rejected — with the reason stated |

A SKIP is not "this repo is bad." Several SKIPs below are excellent projects. SKIP means: *for a solo practitioner running a Claude Code-centric, JavaScript-first stack, this doesn't earn its install cost.* Your constraints may differ — that's why the reasoning is included, so you can re-run the verdict against your own situation.

## How I evaluate

Five signals, applied in order:

1. **Runtime fit** — Does it live inside my existing stack (Claude Code, Node.js, Markdown, Obsidian), or does it demand a parallel runtime, a daemon, or three databases?
2. **Redundancy check** — Do I already have this capability? The most common SKIP reason is overlap with something already installed.
3. **Maintenance signal** — Created and last pushed the same day? Fork-heavy star ratio (people grabbing templates, not using a tool)? Monetization funnel in the README? All red flags.
4. **Extraction value** — Even if the full framework is too heavy, are there portable skills, commands, or patterns worth mining?
5. **Install cost vs. leverage** — A skill that can't execute in my environment is worse than no skill: it's noise in the agent's context.

## Patterns that predict a SKIP

After 90+ evaluations, these showed up again and again:

- **The same-day drop** — created and last pushed within hours, thousands of stars. A launch, not a tool.
- **The fork-heavy ratio** — far more forks than usage signals. People are copying a template to resell, not depending on software.
- **The funnel repo** — README pitches a paid community or agency playbook. The stars measure marketing, not utility.
- **The replacer** — it doesn't extend your harness, it replaces it. Switching costs are invisible until you're stuck.
- **The hardware gate** — useless without a GPU, a vendor cloud, or an enterprise deployment you don't run.
- **The wrong-runtime tax** — a Python framework in a JavaScript stack (or vice versa) adds cross-language friction for marginal gain.

---

## ✅ Installed — running in my stack

| Repo | What it is | Why it earned its place |
|---|---|---|
| [career-ops](https://github.com/santifer/career-ops) | AI job-application pipeline — portal scanning (Greenhouse/Ashby/Lever), JD scoring, cover-letter generation | The backbone of my daily job-search workflow. Forked and heavily extended. |
| [claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase) | Production-tested Claude Code infrastructure — auto-activating skills via hooks, dev-docs system | Ported the skill-activation hook + skill-rules.json. My prompts now auto-suggest relevant skills. |
| [claudian](https://github.com/YishenTu/claudian) | Obsidian plugin that auto-saves Claude sessions as wiki notes | Running in my vault. Zero-effort session capture. |
| [lenny-skills](https://github.com/RefoundAI/lenny-skills) | 86 PM skills distilled from Lenny's Podcast — hiring, research, strategy, 25 thinking models | Hiring and user-research frameworks map directly onto talent acquisition work. All 86 active. |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | 45 marketing skills — copywriting, social, SEO, CRO, content strategy | `/social`, `/copywriting`, `/community-marketing` are in weekly rotation for LinkedIn and coaching. |
| [markitdown](https://github.com/microsoft/markitdown) | Converts PDF, Word, Excel, audio, HTML → Markdown for LLMs | CVs and job postings go in, clean Markdown comes out. Microsoft-maintained, 126K stars for a reason. |
| [skills (mattpocock)](https://github.com/mattpocock/skills) | Reusable Claude Code skills by Matt Pocock | `/grill-me`, `/caveman`, `/handoff`, `/zoom-out` all earn their keep. The CONTEXT.md pattern is quietly excellent. |
| [obsidian-skills](https://github.com/kepano/obsidian-skills) | 5 Obsidian-native agent skills — by Obsidian's creator | Claude now speaks proper Obsidian syntax in my vault instead of generic Markdown. Authoritative source. |
| [repomix](https://github.com/yamadashy/repomix) | Packs a whole codebase into one AI-optimized file | ~70% token reduction. Standard prep step before any large refactor. |
| [skills (slavingia)](https://github.com/slavingia/skills) | 10 bootstrapper skills from *The Minimalist Entrepreneur* | Validation, pricing, first-customers frameworks for my RaaS practice. |
| [cve-mcp-server](https://github.com/mukul975/cve-mcp-server) | MCP server with 27 security tools (NVD, EPSS, CISA KEV, OSV) | Connected as MCP. 8+ tools work with zero API keys. Dependency audits on my own repos. |
| [awesome-architecture](https://github.com/study8677/awesome-architecture) | 22-chapter system design guide + 25 blueprints (RAG, agents, inference) | Saved to my wiki. Informs RAG and agent-pipeline design decisions. |

## 🟢 Install — approved, queued for setup

| Repo | What it is | Why it made the cut |
|---|---|---|
| [Kwipu](https://github.com/benmaster82/Kwipu) | Local Graph RAG for Obsidian/Markdown vaults — entity triples, hybrid retrieval, MCP server | **Strongest install of the batch at only ~109 stars.** Turns my vault into a queryable knowledge graph, fully local via Ollama, with anti-hallucination citations. Star count ≠ fit. |
| [claude-hud](https://github.com/jarrodwatts/claude-hud) | Claude Code statusline — live context %, token tracking, active agents, git state | Direct quality-of-life upgrade, especially for multi-agent runs. Native statusline API, no tmux. |
| [flowforge-skill](https://github.com/wentong2022-arch/flowforge-skill) | Natural language → editable draw.io diagrams, 11 layout algorithms | Architecture and pipeline diagrams without wrestling Lucidchart. No API key, pure XML generation. |
| [compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 37 skills + 51 agents for planning, review, debugging, knowledge capture | `/ce-compound` (capture learnings) aligns directly with my wiki system; `/ce-code-review` complements existing review hooks. |
| [reactor](https://github.com/keugenek/reactor) | LinkedIn post performance predictor — GO/WAIT/IMPROVE verdicts, no LLM calls | Runs as an MCP server, so I can score posts before publishing without leaving the terminal. Direct fit for my content workflow. |
| [pandoc](https://github.com/jgm/pandoc) | Universal document converter — Markdown ↔ docx/PDF/HTML/EPUB and 60+ formats | The missing half of MarkItDown: that converts *into* Markdown, Pandoc converts *out*. CVs, wiki exports, batch docs. |

## 📌 Add — bookmark, no install needed

| Repo | What it is | Why it's worth keeping |
|---|---|---|
| [gstack](https://github.com/garrytan/gstack) | Garry Tan's (YC CEO) full Claude Code setup — 23 role-based commands (`/review`, `/ship`, `/cso`, `/office-hours`) | **I skipped this twice before adding it.** One of the most-starred Claude Code repos in existence, pushed daily, battle-tested by a massive community. The lesson: re-evaluate when the evidence changes. Mining `/careful`, `/freeze`, `/guard` and the GBrain memory pattern. |
| [all-agentic-architectures](https://github.com/FareedKhan-dev/all-agentic-architectures) | 35 agentic patterns (Reflexion, LATS, GraphRAG, MemGPT) with a 17-task benchmark leaderboard | Real benchmark runs across 35 architectures = a principled basis for choosing a pattern instead of cargo-culting one. Rare staying power. |
| [architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) | Claude.ai skill — plain English → dark-themed HTML/SVG architecture diagrams with PNG/PDF export | Polished, shareable diagrams in seconds. Recurring need for system-design interviews and stakeholder docs. |
| [mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) | Microsoft's official MCP curriculum, aligned to the current spec, 6 languages | The canonical reference. MCP moves fast; this will stay maintained as it evolves. |
| [stop-slop](https://github.com/hardikpandya/stop-slop) | Claude skill that strips "AI tells" from prose — banned phrases, structural clichés, scoring rubric | The biggest risk in AI-assisted content is reading as AI-generated. This is the corrective layer before anything ships publicly. |
| [awesome-harness-engineering](https://github.com/walkinglabs/awesome-harness-engineering) | Curated reading list on harness engineering — shaping environments so agents work reliably | High signal because the core entries are first-party Anthropic/OpenAI/Thoughtworks essays. Zero install risk. |
| [12-Factor AgentOps](https://12factoragentops.com) | 12-principle checklist for running agent-built software reliably | Free, framework-agnostic, riffs on the 12-Factor App. A checklist, not a dependency. |

## 🟡 Evaluate — promising, unproven for my stack

| Repo | What it is | Where I landed |
|---|---|---|
| [asm (agent-skill-manager)](https://github.com/luongnv89/asm) | CLI package manager for agent skills across 19+ platforms — security auditing, duplicate detection | The security-audit and dedupe features could surface redundant or risky skills in a large setup. Trying via `npx` before any global install. |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Persistent memory for Claude Code — hooks capture sessions into SQLite + vector DB | Additive, but risks duplicate memory injection alongside my existing memory MCP. Holding until I've stress-tested what I have. |
| [Auto-Company](https://github.com/MaxMiksa/Auto-Company) | 24/7 autonomous multi-agent system with 14 expert-persona agents | Full framework is too heavy, but the 30+ skills in `.claude/skills/` may have portable value. Selective mining, not adoption. |
| [CodeBurn](https://github.com/getagentseal/codeburn) | Token/cost tracking across 18 AI coding tools | Worth running to see where the budget actually goes across projects. |
| [mem0](https://github.com/mem0ai/mem0) | Persistent memory layer for AI agents | Current memory MCP covers the need. Revisit if I want a standalone memory API. |
| [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) | PDF → structured Markdown/JSON with reading-order preservation, table detection, OCR | Strong MarkItDown alternative if I hit table-extraction limits. Java core is heavy; Node SDK exists. |
| [BillionMail](https://github.com/Billionmail/BillionMail) | Self-hosted email server + marketing + newsletter in Go, 8-min Docker deploy | Strong Mailchimp alternative for outreach without per-email costs. AGPLv3 is fine for personal use. |
| [Patter](https://github.com/PatterAI/Patter) | Visual pipeline builder for chaining AI agents | Interesting, low priority. Revisit for multi-agent news aggregation work. |
| [mm-ctx](https://vlm-run.github.io/mm/) | UNIX CLI (find/grep/cat) extended to images, video, audio, PDFs | Useful if my pipelines need multimodal ingestion. Beta and niche — parked. |
| [exercisedb-api](https://github.com/ExerciseDB/exercisedb-api) | API for 11,000+ exercises with media and instructions | Interesting dataset; no current project needs it. |

## 📚 Reference — read, learn, don't install

| Repo | What it is | What it's good for |
|---|---|---|
| [awesome-claude-skills (travisvn)](https://github.com/travisvn/awesome-claude-skills) | Curated index of official + community Claude skills, 13K+ stars | **My primary discovery source.** Check here before writing any skill from scratch. |
| [awesome-claude-skills (ComposioHQ)](https://github.com/ComposioHQ/awesome-claude-skills) | 1,000+ production-ready skills incl. 78 SaaS integrations | Second discovery library. The SaaS integration skills are worth scanning; not a bulk install. |
| [agent-framework](https://github.com/microsoft/agent-framework) | Microsoft's production multi-agent framework — orchestration, observability, checkpointing | Enterprise-grade orchestration reference for when a project outgrows Claude Code's built-ins. |
| [ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | Microsoft's 18-lesson AI agent curriculum | Best onboarding material to hand someone new to agents. |
| [ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 503-lesson AI/ML curriculum, math to production | Good learning roadmap. Installing all 503 skill artifacts would wreck context performance — read it, don't install it. |
| [learn-harness-engineering](https://walkinglabs.github.io/learn-harness-engineering/en/) | Course on building reliable agent harnesses, with copy-ready templates | The AGENTS.md and progress-tracking templates directly informed how I structure project CLAUDE.md files. |
| [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | 100-line software engineering agent, bash-only, >74% on SWE-bench | The best existing proof that simple beats complex for coding agents. |
| [prompt-in-context-learning](https://github.com/EgoAlpha/prompt-in-context-learning) | Large in-context-learning and prompting research repo | Source material for improving agent prompts systematically. |
| [SkillOpt](https://github.com/microsoft/SkillOpt) | Microsoft's optimizer that "trains" reusable natural-language skills for frozen LLMs | Fascinating concept — data-driven prompt refinement without weight updates. Revisit to tune my own skill prompts. |
| [synapse-ai](https://github.com/synapseorch-ai/synapse-ai) | Multi-agent workflow platform — DAG pipelines, 14+ providers, human-in-the-loop | Bookmark for if I ever need standalone orchestration with a visual UI. |

## ⏳ In the queue

| Repo | What it is |
|---|---|
| [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators) | Curated list of tools for orchestrating AI coding agents — not yet evaluated |

## ❌ Skip — evaluated and rejected

Reminder: many of these are *good projects*. SKIP means they don't earn their install cost in my stack. The reason tells you whether your verdict should differ.

| Repo | What it is | Why I skipped it |
|---|---|---|
| [OpenHands](https://github.com/OpenHands/OpenHands) | Full autonomous software-engineering agent platform (ex-OpenDevin), 76K★ | It replaces Claude Code rather than extending it. Switching costs > benefits. |
| [aider](https://github.com/Aider-AI/aider) | AI pair programming in the terminal, git-native, 46K★ | Mature and excellent — and fully redundant with my existing harness. |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Autonomous AI agent platform | Too heavy. My pipeline already does the job with far more control. |
| [Spec Kit](https://github.com/github/spec-kit) | GitHub's official spec-driven development toolkit | The most authoritative entry in its category — and still redundant with my planning commands. Authority ≠ need. |
| [Taskmaster](https://github.com/eyaltoledano/claude-task-master) | PRD → dependency-ordered tasks for AI coding, 27K★ | Well-made, Trendshift-featured — built for software teams, not a solo operator. |
| [get-shit-done](https://github.com/gsd-build/get-shit-done) | Meta-prompting workflow, 6 commands, structured docs | Overlaps with `/dev-docs` + `/handoff` I already run. The fork fragmentation was a secondary red flag. |
| [ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | 15 marketing skills with parallel subagents | Created and last pushed the same day; unusually fork-heavy ratio. A template drop aimed at the "sell AI audits" crowd, not a maintained tool. |
| [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | AI-search-optimization skill suite, 13 sub-skills | Built for agencies selling SEO audits — the README pitches a paid community. Star count measures the sales funnel, not usage. A one-off prompt gets 80% of the value. |
| [show-me-the-money](https://github.com/iamzifei/show-me-the-money) | 25-skill "autonomous solo-founder business OS" | A packaged playbook of prompts, not infrastructure. Nothing to integrate, extend, or rely on. |
| [auth.md](https://github.com/workos/auth.md) | WorkOS protocol for agentic registration via AUTH.md files | A vendor play, not a neutral standard. Adoption is a WorkOS business-development problem; waiting to see if it becomes real. |
| [Agentic Context Engine](https://github.com/kayba-ai/agentic-context-engine) | Persistent learning loop for agents — "Skillbook" from execution traces | Python SDK in a JavaScript-first stack: cross-language friction for what is essentially prompt engineering with persistence. |
| [hermes-agent](https://github.com/NousResearch/hermes-agent) | Self-improving personal agent living in Telegram/Discord/Slack | Redundant with Claude Code + memory MCP. Revisit only if I want messaging-platform triggers. |
| [NVIDIA skills](https://github.com/NVIDIA/skills) | 100+ official NVIDIA-verified agent skills | Useless without NVIDIA hardware or NIM endpoints. Skills that can't execute are worse than no skills — pure context noise. |
| [cosmos-framework](https://github.com/NVIDIA/cosmos-framework) | NVIDIA training/inference framework for world models | ML training infrastructure requiring multi-GPU setups. Not a tooling decision, a datacenter decision. |
| [lobehub](https://github.com/lobehub/lobehub) | Agent orchestration web platform, 10K+ plugins, 78K★ | Heavyweight web platform, not CLI tooling — and a non-commercial license limits future use. |
| [dify](https://github.com/langgenius/dify) | Visual LLM app platform — workflows, RAG, agents, 143K★ | No-code app building is not my constraint. Revisit only for client-facing tools. |
| [scale-agentex](https://github.com/scaleapi/scale-agentex) | Scale AI's agent framework across 5 capability levels | Requires Temporal + three databases to run locally. Built for teams shipping agent products. |
| [Fabro](https://github.com/fabro-sh/fabro) | "Dark software factory" — agents as deterministic workflow graphs | Heavy, serious, and the wrong workload for a solo practitioner. |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | Multi-model agent harness with parallel team orchestration | Impressive engineering, but it replaces Claude Code's flow and offers no portable commands to extract. |
| [agent-skills (addyosmani)](https://github.com/addyosmani/agent-skills) | 24 engineering skills + 7 lifecycle commands, pure Markdown | The cleanest repo of its kind — and still fully overlapping with what I run. The hardest kind of skip: quality without need. |
| [a-list-of-claude-code-agents](https://github.com/hesreallyhim/a-list-of-claude-code-agents) | 6 community Claude Code agent prompts | All six overlap with agents already installed. Nothing to extract. |
| [caveman (JuliusBrussee)](https://github.com/JuliusBrussee/caveman) | Token compression skill, 4 levels, ~65% reduction | Already run `/caveman` from mattpocock/skills. More levels ≠ more value until the original proves insufficient. |
| [cc-switch](https://github.com/farion1231/cc-switch) | Desktop GUI unifying 5 AI coding CLIs, provider switching | Desktop GUI in a CLI-native workflow. Config management is already solved via settings + hooks. |
| [obsidian-mind](https://github.com/breferrari/obsidian-mind) | Obsidian vault giving agents persistent memory — 1:1s, brag docs, incident response | Built around an engineering-manager workflow (1:1s, org notes) that I don't run. Scaffolding for someone else's job. |
| [Kept](https://github.com/egroup-labs/kept) | Local-first archiver for AI chat history → Obsidian vault | Personal chat archiving doesn't compound. My session-capture plugin already covers the real need. |
| [claw-code](https://github.com/instructkr/claw-code) | Open-source AI coding tool | Redundant with Claude Code. |
| [openclaw](https://github.com/openclaw/openclaw) | Open-source agent framework | Redundant with existing harness. |
| [AGENTS.md (repo)](https://github.com/agentsmd/agents.md) | The spec + marketing site for the AGENTS.md standard | I already use the standard. The repo is the spec's website — nothing to install. |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | Tools to make writing sound more human | Solving the opposite of my problem — and stop-slop won the category anyway. |
| [linkedin-post-writing-skill](https://github.com/marian-kamenistak/linkedin-post-writing-skill) | LinkedIn post drafting skill | `/social` from marketingskills covers the same job with better context. |
| [elementsix-skills](https://github.com/elementsix/elementsix-skills) | AI agent skills library | Direct category loser to marketingskills — broader scope, bigger community won. |
| [ai-knowledge-graph](https://github.com/robert-mcdermott/ai-knowledge-graph) | AI knowledge-graph builder | My wiki + Kwipu already cover knowledge management. |
| [book-writer-flow](https://github.com/patchy631/ai-engineering-hub/tree/main/book-writer-flow) | AI book-writing workflow | My manuscript is already written. No current need. |
| [finetune-studio](https://github.com/patchy631/ai-engineering-hub/tree/main/finetune-studio-mcp-app) | Hugging Face fine-tuning studio MCP app | No fine-tuning work planned. |
| [audiobook_maker](https://github.com/JarodMica/audiobook_maker) | Desktop text→audiobook app, multiple TTS engines | Requires an 8GB+ NVIDIA GPU; standalone desktop app with nothing to extract. |
| [whisper](https://github.com/openai/whisper) | OpenAI's speech recognition system | I already run Whisper locally for ad-hoc transcription; no pipeline-level need to integrate the repo. |
| [code-maat](https://github.com/adamtornhill/code-maat) | VCS-history mining for coupling, churn, hotspots | Solid ideas, but a dated Clojure/Java JAR. Lighter tools exist if the need arises. |
| [osv-scanner](https://github.com/google/osv-scanner) | Google's dependency vulnerability scanner | Wrong scale for my projects; the CVE MCP server covers audit needs. |
| [perplexity_search](https://github.com/tom-doerr/perplexity_search) | Python CLI wrapper for Perplexity API | Requires a paid API key, no MCP integration, and web search is already solved. |
| [vim_codex](https://github.com/tom-doerr/vim_codex) | Vim plugin for OpenAI Codex | The underlying API is deprecated. |
| [prism-desktop](https://github.com/lasselian/prism-desktop) | Home Assistant desktop client | Smart-home tooling; no overlap with anything I run. |
| [MiroFish](https://github.com/666ghj/MiroFish) | Miro-like visual data tool | No fit with a TA/coaching workflow. |
| [feynman](https://github.com/getcompanion-ai/feynman) | AI concept-simplification tool | Low priority; explaining things is what the base model already does. |
| [fli](https://github.com/punitarani/fli) | CLI file manager | Not a problem I have. |
| [magika](https://github.com/google/magika) | Google's AI file-type identification | No current use case. |
| [IBM Plex](https://github.com/IBM/plex) | IBM's open-source font family | It's a font. A nice font. Still a font. |
| [os-tutorial](https://github.com/cfenollosa/os-tutorial) | Build a toy OS from scratch in C + assembly, 30K★ | A genuinely great repo with zero relevance to my work. The easiest kind of skip. |
| [tensorflow](https://github.com/tensorflow/tensorflow) | Google's end-to-end ML framework, 190K★ | A framework choice, not a stack enhancement. Existing ML skills cover my needs. |
| [Dopamine](https://github.com/google/dopamine) | Google's reinforcement-learning research framework | For RL researchers training agents in simulators. Not my world. |
| [stock-screener](https://github.com/xang1234/stock-screener) | Python stock screener | Off-domain entirely. |
| [ViMax](https://github.com/HKUDS/ViMax) | Agentic video generation (director/screenwriter/producer agents) | Off-domain for a TA/coaching workflow. |
| [OpenWA](https://github.com/rmyndharis/OpenWA) | Self-hosted WhatsApp API gateway | Skipped for now — but flagged for revisit if I automate community notifications. |
| [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | Broad GenAI demo showcase | A showcase, not a tooling library. |

---

## Contributing

This is one practitioner's decision log, so the verdicts are mine — but the evaluations get better with more eyes.

- **Disagree with a verdict?** Open an issue and make the case. If the evidence changes my mind, the verdict changes (see gstack — skipped twice, then added).
- **Want a repo evaluated?** Open an issue with the link and a sentence on why it's interesting.
- **Found a dead link or a repo that's been abandoned since evaluation?** PRs welcome.

## About

I'm **Sajithkumar Swaminathan** — 19 years in talent acquisition, now building AI-powered recruiting and career tooling. I write about the intersection of AI capability and human work.

- LinkedIn: [linkedin.com/in/sajithkswami](https://linkedin.com/in/sajithkswami)
- Substack: *Career Clarity with Sajithkumar*
- GitHub: [@SajithKSwami](https://github.com/SajithKSwami)

## License

[MIT](LICENSE) — use the list, fork it, build on it. Attribution appreciated.

*Last updated: June 2026. Verdicts reflect my stack and constraints at evaluation time — re-run them against yours.*
