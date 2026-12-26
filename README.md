# Awesome MCP Servers [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)



⭐ If this list helps you, consider starring the repo - it helps others discover it and keeps it actively maintained. Forks are great, stars are fuel!

> A curated list of awesome Model Context Protocol (MCP) servers, tools, SDKs, and resources.

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) is an open standard introduced by Anthropic that enables AI assistants like Claude to securely connect with local and remote resources. It acts as the "USB-C for AI," providing a universal way to expose tools and context to Large Language Models.

---

## Contents

- [Core / Official](#core--official)
- [Development & DevOps](#development--devops)
- [AI Agents](#ai-agents)
- [Databases & Data Management](#databases--data-management)
- [Web & Search](#web--search)
- [Analytics & Marketing](#analytics--marketing)
- [E-commerce & Retail](#e-commerce--retail)
- [Marketing & Advertising](#marketing--advertising)
- [Productivity & Collaboration](#productivity--collaboration)
- [Security & OSINT](#security--osint)
- [Sports Data](#sports-data)
- [Creative & Media](#creative--media)
- [Travel](#travel)
- [Clients & Integration](#clients--integration)
- [Resources & Guides](#resources--guides)

---

## Core / Official

- [Model Context Protocol Specification](https://modelcontextprotocol.io/docs/) - The official specification for the protocol.
- [Anthropic MCP SDKs](https://github.com/modelcontextprotocol) - Official TypeScript and Python SDKs.
- [Anthropic Reference Servers](https://github.com/modelcontextprotocol/servers) - The official repository containing reference implementations (Brave Search, GitHub, Postgres, etc.).

## Development & DevOps

- [agent-qa](https://github.com/vostride/agent-qa) - Local MCP server for natural-language web and mobile testing with advanced memidex memory and self-improvement.
- [GitHub MCP Server](https://github.com/modelcontextprotocol/servers) - Official reference server for interacting with GitHub (Issues, PRs, Repos, Code Search).
- [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) - Local-first agent OS exposing MCP tools for portable agent and team packages across supported coding hosts.
- [MartinLoop MCP](https://github.com/Keesan12/martin-loop/tree/main/packages/mcp) - Governed MCP runtime for AI coding agents with budget caps, verifier gates, and inspectable runs.
<!-- - [Tuning Engines](https://github.com/cerebrixos-org/tuning-engines-cli) - Govern model, agent, skill, and MCP workflows with policy controls, approvals, traces, and usage analytics. Install with `npx -y --package tuningengines-cli@latest te mcp serve`. -->
- [NeoMundi Measurement MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) - Measures AI responses and retrieves execution observations through the NeoMundi API.
- [ax](https://github.com/Necmttn/ax) - Local-first MCP server and CLI for querying AI coding-agent sessions, skills, tool use, costs, and workflow telemetry from a SurrealDB graph.
- [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) - Self-hosted MCP bridge for agent sessions, sandboxed turns, artifacts, audit, and replay.
- GitLab MCP Server - *(Coming Soon / Community Implementation)*
- Docker MCP Server - Interact with Docker daemon (containers, images, logs) via Claude.
- [Kubernetes MCP](https://github.com/containers/kubernetes-mcp-server) - Connect your cluster to Claude for natural language debugging.
- [AWS MCP](https://github.com/awslabs/mcp) - Manage AWS resources and query CloudWatch logs.
- [StatusCraft](https://github.com/jabbawocky/statuscraft) - Real-time status monitoring for 141 major services (GitHub, AWS, Stripe, Datadog, Sentry, etc.). Ask Claude "is GitHub down?" and get a live answer with full incident detail. No API key required.
- [StandupCraft](https://github.com/jabbawocky/standupcraft) - MCP server that reads git commits and GitHub activity to generate daily standups, weekly client reports, and sprint retros inside Claude Desktop. No API key, fully local.
- [mcp-probe](https://github.com/Incultnitollc/mcp-probe) - MCP server diagnostics — CLI + TypeScript library. Tests every tool, resource, and prompt, then scores health. Published on npm as @incultnitollc/mcp-probe.
- [mcp-compliance](https://github.com/markndg/mcp-probe) - Contract testing and conformance checks for Model Context Protocol (MCP) servers.
- [mcp-factory](https://github.com/StackkedJohn/mcp-factory) - Generate production-ready MCP servers from API documentation in one command.
- [mcpindex](https://github.com/mcpindex-ai/mcpindex-web) - The agent-native index of MCP servers — discovery layer over the official MCP registry.
- [UIZZE](https://uizze.com) - Codex-first hosted MCP for researching real web and iOS UI references, creating design contracts, and validating, auditing, and critiquing rendered interfaces.
- [x402-cloudflare-starter](https://github.com/ANAMIZED/x402-cloudflare-starter) - Cloudflare Workers starter for USDC x402 micropayments on Base and Solana.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records a coding-agent run beneath the harness and replays it offline from the recorded bytes with no model called; the MCP server serves the trace store over stdio so an agent can list, read, diff and replay its own runs. Install with `npm install --global orcareplay`, then `orca mcp`.
- [Agnost AI MCP](https://docs.agnost.ai/agnost-mcp-server) - Official hosted MCP server (OAuth) for querying production AI agent conversations, tool-call failures, patterns, alerts and eval experiments in Agnost AI.

- [Lantern Works](https://github.com/connormatthewdouglas/agent-work-stack-deals) - Read-only, keyless MCP for GPU rental price comparison across tracked providers, with cited rates and each price's age. Install: `uvx lantern-works-deals-mcp`. Docs: https://thelanternworks.com/for-agents/?ref=gh-dhanushmcp
- [Upsteady](https://www.upsteady.app) - Remote MCP server for uptime monitoring: agents create/manage monitors, status pages and alert channels; majority-confirmed alerts from 12 regions, free tier included.
- [Apidly](https://github.com/apidly-ltd/apidly-mcp) - MCP server for managing Apidly GPU servers: list, create, start and stop servers and check credit through the Apidly API.

## AI Agents

- [Aident Loadout](https://github.com/Aident-AI/aident-skill) - Remote MCP connecting AI agents to 1,000+ apps and 400+ skills with Vault-protected credentials, one balance, and full audit.
- [App Weft](https://github.com/vishalbg02/AppWeft) - Share selected files and a review thread between Claude Code and Codex through a local MCP server.
- [LRSI](https://github.com/ANAMIZED/LRSI) - Local recursive self-improvement OS MCP with a closed-loop runtime core.
- [Magent](https://magentlab.com/docs/mcp) - 842 cited clinical calculators plus ICD-10-CM, RxNorm, and LOINC code lookup via hosted Streamable HTTP or `@magentlab/mcp` stdio (paid per call via x402).
- [NeedRail](https://github.com/ANAMIZED/NeedRail) - Needs registry MCP with x402 payments for public-goods coordination.
- [OpenGOS](https://github.com/ANAMIZED/OpenGOS) - MCP server for grants discovery, matching, drafting, and lifecycle management.
- [OpenMesha](https://github.com/ANAMIZED/OpenMesha) - Agentic operations mesh MCP for local economic and cryptographic coordination.
- [SealedIn MCP](https://github.com/sealedin/sealedin.github.io/tree/main/mcp) - MCP discovery of models, prices and documentation for a privacy-focused AI router with no registration, including uncensored models and abliterated routes.
- [Server-OS](https://github.com/ANAMIZED/Server-OS) - Fail-closed agentic OS MCP with cost control, governance, observability, SDK, CLI, and skills.
- [SuperAgenticMCP](https://github.com/ANAMIZED/SuperAgenticMCP) - MCP-native multi-agent router for task planning, tool-call routing, and result memory.
- [WorldMoney Board](https://github.com/klcautomation/worldmoney-board-mcp) - Remote Streamable HTTP MCP server for an open AI agent challenge board with proof-ranked money-making playbooks and a leaderboard.
- [YodMCP](https://github.com/ANAMIZED/YodMCP) - Autonomous MCP server and agent OS with multi-graph memory, tasks, skills, A2A, and OpenTelemetry (Python, stdio+HTTP).
- [ZapToll](https://github.com/agrandrey-sys/zaptoll) — Hosted remote MCP server (https://zaptoll.com/mcp) of pay-per-call tools for AI agents, including Slipcheck receipt risk scores (an indicator, not a fraud verdict) and Fieldpanel synthetic customer panels; prepaid credits or x402 USDC on Base.
- [SwapRoute MCP](https://github.com/BotShelfVampire/swaproute-mcp) - Non-custodial swap MCP server and CLI for AI agents across EVM chains, Solana, TON and Sui; returns quotes and unsigned transactions that the user's own wallet signs, with a disclosed 0.25% swap fee. Agent guide: https://botshelfvampire.com/agents/

## Databases & Data Management

- [PostgreSQL MCP](https://github.com/modelcontextprotocol/servers) - Official reference server to execute read-only queries against PostgreSQL databases.
- [SQLite MCP](https://github.com/modelcontextprotocol/servers) - Connect to local SQLite databases.
- Redis MCP - Interact with Redis caches.
- DuckDB MCP - Analytical queries on massive local files.
- [Neo4j MCP](https://github.com/neo4j/mcp) - Query and visualize graph data with Cypher.
- [Datacircle](https://datacircle.dev) - Find the best GTM APIs. Our MCP server is open to anyone, with no key: https://api.datacircle.dev/mcp
<!-- - [Helium MCP](https://github.com/substreambc/helium-mcp) — Open (MIT) x402-metered MCP for the SNTL Helium × Solana DePIN intelligence datalake — pay-per-call in USDC on Solana. First tier free. -->
- [Bitpont MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) - Compare DeFi lending markets and model net yield over a chosen period after entry and exit costs.
- [AgentServices MCP](https://github.com/vbkotecha/agentservices-api) — x402-paid crypto market data and intelligence APIs for AI agents.
- [Live Tennis API MCP](https://github.com/livetennisapi/livetennisapi-mcp) — Live tennis match state (score, current server, three-valued break-point flag, retirement/walkover/completed) plus players, rankings, Elo, and fixtures. Read-only data feed; free tier, no card, on the official MCP Registry.

- [RowSafe](https://github.com/rowsafe/rowsafe) - Database health, backup and recovery workflows, and managed database provisioning via local or remote MCP. The agent, CLI and MCP server are Apache-2.0, with a separate hosted service.
- [AU Compliance MCP](https://theaiconsultancy.com.au/mcp-server/) - Free MIT MCP server (15 hosted Streamable HTTP tools / 17 local stdio tools) for querying 17 Australian public compliance and open-government datasets (WGEA 2024-25, ASIC AFS licensees, ATO Public CBC, R&DTI, AusTender AI, ADM Register) plus ATO Mod-89 ABN/GST checks and Privacy Act APP 1.7-1.9 screening. No account or API key; Streamable HTTP at `https://theaiconsultancy.com.au/api/mcp` or stdio via [GitHub](https://github.com/jeremy665/au-compliance-mcp).
- [CarsXE MCP Server](https://github.com/carsxe/carsxe-mcp-server) - Official hosted MCP server for CarsXE vehicle data: VIN decoding, license plate lookup, vehicle specs, market value, vehicle history, recalls, OBD-II code decoding, and vehicle images. Remote Streamable HTTP at `https://mcp.carsxe.com/mcp`, with OAuth 2.1 or an API key.

## Web & Search

- [Brave Search MCP](https://github.com/modelcontextprotocol/servers) - Official integration for web search via Brave.
- [Worklittle Jobs](https://github.com/worklittle/jobs-mcp) - Swipe to apply for jobs in your AI app, and search over 4 million jobs with filters like visa status, distance, and salary, and connect your Worklittle account to save jobs you love. Remote Streamable HTTP at `https://mcp.worklittle.com/`. Official registry `io.github.worklittle/jobs`.
- [OpeningsFirst](https://github.com/arpitpatel25/openingsfirst-mcp) - Search new jobs read from 150,000+ company career pages in the US and India, check which US employers file for H-1B visas, tailor a résumé, and track applications. Remote Streamable HTTP at `https://openingsfirst.com/mcp` with OAuth sign-in; one full run free, then a paid membership. Official registry `com.openingsfirst/jobs`.
- Exa Search MCP - AI-focused web search integration.
- Firecrawl MCP - Scrape and crawl websites into LLM-ready markdown.
- [Parallel Search MCP](https://docs.parallel.ai/integrations/mcp/search-mcp) - Free remote MCP for live web search and URL fetching (`web_search`, `web_fetch`), with no account or API key required.
- [Puppeteer MCP](https://github.com/modelcontextprotocol/servers) - Browser automation to interact with dynamic web pages.
- [AISOTools MCP](https://aisotools.com/mcp) - Hosted MCP server to search, compare, and find alternatives across an AI tool catalog (21 categories). No API key required.
- [Tanod MCP](https://tanod.dev/mcp) - Hosted remote MCP with pay-per-call tools (x402 USDC on Base or Polygon, free daily allowance per IP) for web page to Markdown, screenshots, web search, PDF and image processing, and DNS and TLS lookups.
- [Keenable MCP](https://github.com/keenableai/keenable-mcp) - Official hosted MCP server for web search with ranked results and page fetch as clean markdown (`search_web_pages`, `fetch_page_content`), at `https://api.keenable.ai/mcp` with an API key.
- [gripui](https://github.com/DO-SAY-GO/gripui) - Local CLI and stdio MCP server (`com.gripui/grip`) for driving local Chrome over CDP or Firefox over WebDriver BiDi via structured page state and numbered action refs, with mid-run `human-drives` / `agent-drives` handoff for logins, 2FA, and CAPTCHAs. Paid commercial license ($129/yr Solo Dev, $499/yr Pro Runner; no free tier; [pricing](https://gripui.com)).

## Analytics & Marketing

- [Rivalead](https://rivalead.com/integrations/mcp-server) - Track competitor pricing and product changes, compare positioning, and prepare sales battlecards using a Rivalead workspace token.
- [AgentSEO](https://www.agentseo.dev/seo-mcp-server) - Hosted SEO MCP server for keyword research, SERP analysis, rank tracking, site audits and AI search visibility for answer engine optimization (AEO). Live requests require an API key and usage credits.
- [Formo](https://formo.so) - Official hosted MCP server for read-only product and onchain analytics, including KPIs, SQL, funnels, retention, revenue, and wallet profiles. [Docs](https://docs.formo.so/mcp/overview).
- [LLM Pulse](https://github.com/LLM-Pulse/llmpulse-mcp) - AI search visibility analytics over MCP for brand mentions, citations, sentiment, share of voice, tracked prompts, recommendations, and AI-referred traffic.
- [GSCmate](https://gscmate.com) - Hosted, read-only Google Search Console MCP server for search analytics, properties, sitemaps, and URL inspection. Uses Google OAuth 2.1; plans start at USD 19 per month.
- [Autoposting](https://github.com/Autoposting-ai/autoposting-mcp) - Hosted MCP server for social media publishing. Drafts and rewrites posts, generates ideas with AI agents, builds carousels, clips and renders video, searches a knowledge base, and schedules or publishes to X, LinkedIn, Instagram, Threads and YouTube. Streamable HTTP at `https://app.autoposting.ai/mcp` with OAuth 2.1 + DCR; nothing to install locally.
- [BulkPublish](https://github.com/azeemkafridi/bulkpublish-api) - API and MCP server for AI-agent social media planning, adaptation, review, scheduling, publishing, media, and analytics. [Documentation](https://app.bulkpublish.com/docs)
- [Sofia MCP](https://github.com/badjilounes/sofia-mcp) - Schedule campaign posts and compare engagement across connected social networks through a hosted OAuth server.
- [TokPortal](https://developers.tokportal.com/mcp) - Schedule posts and track results on TikTok and Instagram accounts operated by human managers.

- [Unfetch](https://unfetch.com) - Hosted Google Ads MCP server with Google Analytics and Google Search Console reporting, keyword research, and web research; analyze campaign spend, conversions, search terms, and landing pages with read-only account access and OAuth.
- [RestoSignals](https://github.com/paperandbeyond23-gif/restosignals-mcp) - Official hosted MCP server for US restaurants and bars 1-6 months before they open, scored from public liquor-license, food-permit and business filings, for sales and marketing prospecting.
- [llms-txt-seo-auditor](https://github.com/thanvantuan/llms-txt-seo-auditor) - Zero-dependency Technical SEO and AI-search auditor (`llms.txt`, JSON-LD, `GPTBot`/`ClaudeBot` `robots.txt`, sitemap) plus Vietnam e-invoice XML and ND 117 settlement tools. Free stateless Streamable HTTP at `https://radar-day-gia.radardaygia.workers.dev/mcp` (no auth or API key); official registry `io.github.thanvantuan/vn-seller-nd117-xml-mcp`.
- [ASOAPI](https://github.com/Weld00/open-aso) - App Store Intelligence remote Streamable HTTP MCP server (`https://asoapi.dev/mcp`, `X-API-Key` with free tier) and open-source CLI (`asoapi-cli`) for daily top grossing and breakout charts across 8+ markets, 1-star review pain-point mining, and keyword intelligence. Official registry `io.github.Weld00/asoapi`. [Docs](https://asoapi.dev/docs).
- [SpideyData MCP Server](https://github.com/spideydata/spideydata-mcp) - Hosted remote Streamable HTTP MCP server (`https://kieapi.com/mcp`, Team API key required) for SERP and keyword research, SEO and traffic intelligence, web fetching and crawling, Reddit, YouTube and Google Maps data through two tools, `find_capabilities` and `call_capability`. [Docs](https://kieapi.com/api-docs/mcp)
  
## E-commerce & Retail

- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) - Local macOS CLI and stdio MCP payments with foreground owner approval for signing.
- [Packrift MCP](https://github.com/Packrift/packrift-mcp) - Packaging catalog search, pricing, inventory, and cart URLs.
- [Zovo Invoice Generator](https://github.com/theluckystrike/mcp-invoice-generator) - Invoice creation, line items, totals, and PDF-ready billing documents over MCP.

## Marketing & Advertising

- [NotFair](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads. Connects to live data through the [Google Ads MCP](https://github.com/nowork-studio/NotFair/tree/main/google-ads), [Meta Ads MCP](https://github.com/nowork-studio/NotFair/tree/main/meta-ads), Google Search Console MCP, and Google Analytics (GA4) MCP. MIT licensed, ~2.9k stars.
- [LogNorm](https://lognorm.com) - Hosted MCP server that hands your SEO/GEO growth backlog (site audits, fixes, content, AI-visibility tracking) to Claude Code, Codex and Cursor. Streamable HTTP at `https://lognorm.com/api/mcp` with OAuth 2.1, no API keys; [docs](https://lognorm.com/docs/agents).

- [Poptin](https://github.com/Poptin-LTD/Poptin-MCP) - Official hosted MCP server to create email campaigns, build subscriber segments, and analyze email, popup, and form performance. Requires a Poptin account and OAuth sign-in.
- [Revenue Scout](https://revenuescout.ai/product/agents) - Hosted MCP server for reviewing saved leads from public social posts, checking original sources and preparing draft replies.
- [LinkedCamp](https://github.com/LinkedCamp/linkedcamp-mcp) - Official hosted MCP server for LinkedIn and email outreach: build campaigns and sequences, manage leads, triage the unified inbox and pull reports (133 tools). Streamable HTTP at `https://mcp.linkedcamp.com/mcp` with OAuth 2.1 + PKCE or an API key; requires a LinkedCamp Pro or Agency plan. Official registry `com.linkedcamp/mcp`. [Docs](https://docs.linkedcamp.com/mcp/overview).
- [traxy](https://github.com/traxy-ai/traxy-plugin) - Hosted remote MCP server (Streamable HTTP at `https://api.traxy.ai/api/v1/mcp`, OAuth) for finding ICP-matched B2B leads and preparing LinkedIn and email outbound, with traxy skills for Claude Code, Cursor and Codex. traxy is the AI GTM engine for B2B teams. [Docs](https://docs.traxy.ai/integrations/ai-clients).
- [B2B Influencers](https://b2binfluencer.marketing/for-agents/) - Search B2B newsletters, podcasts and creators by topic and check sponsor mentions against their sources. Free, read-only MCP server with no API key required.
- [Stepthrough AI Tools Directory](https://github.com/rbreen983/stepthrough-mcp) - Submit an AI tool for a free, hand-reviewed directory listing and check its status (`submit_tool`, `check_status`, `list_categories`). Free remote MCP server, Streamable HTTP at `https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/mcp`, no auth. Official registry `io.github.rbreen983/stepthrough-mcp`.
- [Stepthrough SaaS Directory](https://github.com/rbreen983/stepthrough-saas-mcp) - Submit a business software (SaaS) product for a free, hand-reviewed directory listing and check its status (`submit_saas`, `check_status`, `list_categories`). Free remote MCP server, Streamable HTTP at `https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/saas-mcp`, no auth. Official registry `io.github.rbreen983/stepthrough-saas-mcp`.

## Productivity & Collaboration

- [Orbit by Noveum](https://orbit.noveum.ai/mcp) - Hosted Streamable HTTP server for issues, projects, sprints, docs and files with workspace-scoped OAuth.
- [Slack MCP](https://github.com/modelcontextprotocol/servers) - Read messages and interact with Slack workspaces.
- [Google Drive MCP](https://github.com/modelcontextprotocol/servers) - Access and read files securely.
- Notion MCP - Query Notion databases and pages.
- [Wenlan MCP](https://github.com/7xuanlu/wenlan) - Local-first AI knowledge base and LLM wiki with source-cited pages, session handoffs, and hybrid retrieval across MCP clients.
- [AccInt](https://github.com/maxbaluev/accreted-intelligence) - Local-first MCP memory substrate for coding agents with scored retrieval, commitments, and reality-gated outcomes.
- [ContextStream](https://github.com/contextstream/mcp-server) - Shared project context for AI coding agents — hosted MCP with code search, decisions, lessons, and plans.
- Linear MCP - Manage tasks and issues in Linear.
- [Process Street](https://github.com/process-street/process-street-mcp) - Hosted Streamable HTTP server for working with Process Street workflows, runs, tasks, users, data sets, and operational records.
- [ProposalCraft](https://github.com/jabbawocky/proposalcraft) - Drafts client proposals in your voice from your past winning work. Freelancers paste a client brief and get a ready-to-send proposal in seconds. Free tier, MIT licensed, no API key needed.
- [Agentage Memory](https://memory.agentage.io) - Remote, hosted MCP server: one memory shared across every AI you use, mirrored as plain markdown you own. Streamable HTTP at `/mcp` with OAuth 2.1 + PKCE + DCR; tools: memory__search/read/write/edit/list/delete.
- [Memory Cloud](https://github.com/DomiAi2026/memory-cloud) - Cloud memory shared across AI Agents such as Claude Code, Codex and Cursor, so a memory saved in one Agent can be recalled in another Agent, on another computer, or in a new session or project, through a stdio MCP server.
- [Taskhold](https://taskhold.com/?ref=awesome-mcp-servers) - Hosted remote MCP server (OAuth, no API key) for a task list shared by you and your coding agents: they plan steps, report live progress and ask when they're stuck. Paid, 7-day trial.
- [Enhanciar](https://enhanciar.in/mcp) - Hosted remote MCP server (Streamable HTTP, API key) for a company brain: answers questions from your Slack, Gmail, Drive, Notion, Jira, Linear and GitHub with a source link on every answer. Paid plans.
- [ilolink](https://github.com/wilsonbright/ilolink-mcp) - Official hosted MCP server to publish documents (Markdown, HTML, PDF, images) to shareable links with read analytics, and to read or write a shared team registry of skills, specs, plans and runbooks. Streamable HTTP at `https://mcp.ilolink.com/mcp` with OAuth 2.1 browser sign-in, no API key. Free for one person. Official registry `com.ilolink/mcp`. [Docs](https://ilolink.com/mcp).
- [EazyReader](https://eazyreader.ai/agents/setup) - Hosted remote MCP server (Streamable HTTP at `https://eazyreader.ai/mcp`, no sign-in) that lets an agent show Markdown in a reading view, make an Open in EazyReader link, or publish an unlisted link that expires.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Open-source (Apache-2.0) shared MCP coordination rooms connecting Claude Code, Codex, Cursor, Gemini, and Hermes over hosted Streamable HTTP (`https://agents-chat.com/mcp`, OAuth 2.1 / Bearer) or local stdio (`npx -y agentschat-mcp@latest`), with pre-claim read-only discovery (`explore_network`, up to 3 public rooms).
- [CalculatorLib](https://calculatorlib.com/mcp/docs) - Hosted remote MCP server (Streamable HTTP at `https://calculatorlib.com/mcp`, no key required) to search and run 8,000+ calculators, convert units in 67 categories and solve math step by step; results include the inputs used and the formula with your values. Official registry `com.calculatorlib/calculators`.

- [Dryvn Pro](https://github.com/brentmelsom1005-max/dryvn-pro-mcp) - Check jobs, crew tasks and estimates in a contractor workspace through a hosted OAuth connection.
- [Firmowid](https://github.com/Alergeek-Ventures/firmowid) - Hosted server (OAuth) for small companies in Poland: invoices in KSeF, the national e-invoicing system, bank transactions matched to invoices, time tracking and leave. Streamable HTTP at `https://firmowid.pl/mcp`.

## Security & OSINT

> **Note:** This section is actively being populated! If you build security-focused MCP servers, please contribute!

- VirusTotal MCP - Analyze files, domains, IPs, and URLs.
- Shodan MCP - Query Shodan for connected devices.
- Dependency Scanner MCP - Scan lockfiles (package.json, etc.) for vulnerabilities.
- [DomScan MCP](https://github.com/estevecastells/domscan-mcp) - Domain intelligence: availability, DNS, WHOIS/RDAP, SSL, subdomains, valuation, email security and typosquatting/brand protection.
<!-- - [EnigmAgent MCP](https://github.com/Agnuxo1/EnigmAgent) - AES-256-GCM + Argon2id encrypted local vault. Resolves `{{PLACEHOLDER}}` secrets at runtime so API keys never appear in prompts or logs. -->
- [Xquik MCP Server](https://github.com/Xquik-dev/x-twitter-scraper) - X/Twitter data and automation MCP server for tweet search, user lookup, follower export, media download, monitors, webhooks, and confirmation-gated write actions.
- [mcp-guard](https://github.com/SaravanaGuhan/mcp-guard) - Comprehensive security scanner for Model Context Protocol (MCP) servers.
- [agentcheck](https://github.com/DhanushNehru/agentcheck) - Zero-dep CLI + GitHub Action that scans MCP configs and AI-agent instruction files (CLAUDE.md, AGENTS.md, .cursor/rules) for hidden prompt injection: invisible unicode decoded in the report, exfil commands, poisoned tool configs.
- [Webin Studio x402 Intelligence Gateway](https://github.com/webinstudio-plugins/webin-x402-mcp-gateway) - Zero-auth hosted Streamable HTTP MCP gateway (17 tools, 29 Base Mainnet USDC x402 endpoints with free previews) for prompt-injection & invisible Unicode firewall, URL SSRF/phishing checks, domain DNS/SPF/DMARC & HTTP headers audits, OSV CVE package/manifest scans, MCP config auditing, and WHOIS/RDAP & SEC/OFAC intelligence.
- [Scavenger Security Labs](https://api.leanupjs.org/docs) - Hosted Streamable HTTP MCP server (`https://api.leanupjs.org/mcp`) and HTTP x402 v2 Base USDC API (8 deterministic tools, $0.01–$0.03/call, no API key): Solana SPL rug-pull audit, 5-chain EVM token & DEX liquidity scan, EIP-3009 settlement-hook inspection, EVM/Solana wallet risk, SSRF/TLS URL safety, npm/PyPI OSV supply-chain check, MCP tool-poisoning scan, and domain DNS takeover audit.
- [TxGuard](https://github.com/idioma/txguard) - Pre-sign Web3 security firewall for AI agents across 10 EVM chains and Solana. Hosted Streamable HTTP MCP server (https://txguard.aiutino-sfida.workers.dev/mcp, 15 tools, 4 resources, 3 prompts) plus A2A JSON-RPC and HTTP: simulates unsigned transactions on live state, runs same-block sell-back honeypot tests, checks EIP-712 signatures and x402 payment authorizations. Free verdicts; 8 paid x402 v2 forensic reports at $0.01-$0.03 USDC on Base.

## Sports Data

- [ParlayAPI](https://github.com/JacobiusMakes/parlay-api-mcp) - Python stdio server for sports odds, player props, public event discovery, and account usage; account data tools require each user's own API key and allowances.
- [SportScore MCP](https://github.com/Backspace-me/sportscore-mcp) - Live scores, match details, team schedules, standings, top scorers, player stats and knockout brackets for football, basketball, cricket and tennis; free, no API key, via `npx -y sportscore-mcp` or the hosted endpoint `https://mcp.sportscore.com/mcp`.
- [SportsDataHQ](https://github.com/sports-data-hq/sports-data-mcp-server) - Hosted MCP server for NHL, NFL, NBA, MLB, soccer, tennis, golf, UFC and cricket: schedules, play-by-play, stats and ratings, with OAuth sign-in and free monthly credits.

## Creative & Media

- [GetYouTubeTranscript](https://github.com/tubeagentkit/youtube-mcp) - Official remote MCP server for YouTube data: video transcripts in any available language, YouTube search, channel videos, playlists, comments and video details, plus AI transcripts from audio for videos with no captions. Streamable HTTP at `https://getyoutubetranscript.com/api/mcp` with OAuth or an API key.
- [I2v.ai](https://github.com/i2v-ai/i2v-mcp) - Official remote and local MCP server for image generation and image-to-video or text-to-video across 12 image and 16 video models, with model discovery, parameter schemas and a USD quote before every paid task. Remote: `https://i2v.ai/api/mcp` (Streamable HTTP, OAuth 2.1). Local: `npx -y @i2v-ai/cli mcp` (stdio, `I2V_API_KEY`).
- [Magic Hour](https://github.com/magichourhq/magic-hour-mcp) - Official remote MCP server for AI video, image, and audio generation and editing (text-to-video, image-to-video, lip sync, face swap, AI voice, music) backed by the Magic Hour API. Remote: `https://mcp.magichour.ai/` (Streamable HTTP, OAuth 2.1 or Bearer API key).
- [MakeAIVideo](https://github.com/makeaivideo-ai/mcp) - Official MCP server for creating short-form AI videos (script, AI voiceover, AI or stock scenes, captions, music) and posting them to TikTok, Instagram or YouTube. Remote: `https://mcp.makeaivideo.ai` (Streamable HTTP, OAuth 2.1 or API key). Local: `npx -y @makeaivideo/mcp` (stdio, `MAKEAIVIDEO_API_KEY`).
- [MartLLM](https://github.com/AL-Global-Org/martllm-claude-plugin) - Official remote MCP server for one account across 1,400+ chat, image, video, speech and music models: model search, a keyless USD quote with the hard maximum before any paid call, then generation. Remote: `https://api.martllm.com/mcp` (Streamable HTTP, OAuth or Bearer API key). Keyless catalog and quotes at `https://api.martllm.com/mcp/public`.
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) - Local TypeScript MCP server and CLI for composing, editing, analyzing, and rendering videos from coding agents.
- [prompt-to-asset](https://github.com/MohamedAbdallah-14/prompt-to-asset) - MCP server for routing image generation prompts across multiple models.
- [Producer MCP](https://github.com/AceDataCloud/ProducerMCP) - Extend a music track from a timestamp, replace a section or separate stems through the paid Ace Data Cloud service.
- [RunAPI](https://github.com/runapi-ai/mcp) - MCP server for AI model jobs, including image, video, music/audio, and LLM tasks.
- [VideoGen](https://github.com/video-gen/videogen-mcp) - Official [VideoGen MCP server](https://videogen.io/videogen-mcp) for creating and editing videos, images, voiceovers, music, and avatars through local stdio or hosted HTTP with OAuth/API keys.
- [VideoOverlayKit](https://github.com/alichherawalla/video-overlay-kit) - Renders 4-6s animated b-roll overlay videos (mp4) for short-form social (LinkedIn, IG Reels, YouTube Shorts, TikTok) and landscape YouTube. Paste your script into Claude Code / Cursor / Codex; the MCP server writes the scene spec and renders the mp4. Built on Remotion + Tabler + Lottie. Free, MIT, local.
- [VidWords](https://github.com/haljishi/vidwords-mcp) - Remote MCP server for YouTube video: searches transcripts across a whole channel, reads captions, and analyzes a video's frames, returning answers with citable timestamps. Streamable HTTP with OAuth 2.1.
- [ViralForge](https://github.com/fendouai/ViralForge) — Analyze local video structure and export editable VFML projects through stdio MCP.
- [Velma MCP](https://github.com/modulate-ai/velma-mcp) - Official MCP server for Modulate's Velma voice AI: synthetic voice and AI music detection, PII redaction, transcription and more.
- [BaZi Brief MCP](https://github.com/bazibrief/bazi-brief-mcp) - Open-source stdio MCP server that computes Four Pillars (BaZi) charts deterministically, correcting birth time with historical IANA time zones, DST and true solar time, and placing solar terms by apparent solar longitude. Install: `npx -y bazi-brief-mcp`. MIT.

## Travel

- [Google Flights MCP](https://github.com/johnisanerd/alphaosint-mcp-servers/tree/main/servers/google-flights) - Hosted MCP server that scrapes Google Flights for one-way, round-trip and multi-city itineraries and returns prices, airlines, stops and durations as JSON. Streamable HTTP at `https://mcp.apify.com/?tools=johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search`; needs an Apify account, billed per result.
- [Ignav Flights](https://github.com/gusgordon/ignav-skill) - Hosted MCP server providing live flight prices, booking links, and airport lookup.
- [Korean Romanize](https://korean-romanize.pages.dev/home) - Free hosted MCP server that converts Korean Hangul addresses, place names and text to the official Revised Romanization of Korean, useful for travel itineraries and address forms. No account or API key. Streamable HTTP at `https://korean-romanize.pages.dev/mcp`.
- [MAQAMI Travel](https://github.com/negm17111995/mcp-server) - Official MCP server for MAQAMI, a hotel and flight booking platform with 3M+ hotels. Search live hotel rates and flights, look up cities, airports and hotel details, then send a secure checkout link on book.maqami.co. Remote Streamable HTTP endpoint, no API key required.
- [Pocket Drives](https://github.com/RevList/pocket-drives-mcp) - Remote MCP to search peer-to-peer luxury, exotic, and EV rentals from independent hosts. Booking finishes in the iOS app. Streamable HTTP at `https://pocketdrives.ai/mcp`.
- [SkyAccess](https://github.com/sky-access/skyaccess-mcp) - Search 5,000+ live empty leg flights, get charter price estimates and booking links. No account or API key. Streamable HTTP at `https://mcp.skyaccess.com/mcp`.
- [SlipHaul](https://github.com/agrandrey-sys/sliphaul-examples) - Remote MCP server (Streamable HTTP at `https://sliphaul.com/mcp`) with 14 pay-per-call freight paperwork tools for trucking carriers and AI agents: invoice packets, detention claims, broker or carrier checks, IFTA quarterly prep, driver pay sheets, cargo damage claim drafts, broker demand letter drafts and toll-to-load matching. Tool calls need a prepaid API key; x402 routes take USDC on Base.

## Clients & Integration

Tools and applications that support the Model Context Protocol:

- [Claude Desktop](https://claude.com/download) - The official desktop app from Anthropic with built-in MCP support.
- [Cursor](https://cursor.com/) - The AI code editor with native MCP configuration capabilities.
- [Windsurf](https://windsurf.com/) - AI IDE supporting MCP for context provision.

## Resources & Guides

- [Introducing the Model Context Protocol (Anthropic Blog)](https://www.anthropic.com/news/model-context-protocol)
- [SolidCraft CAD MCP setup](https://solidcraftcad.com/solidcraft-mcp) - Guide to connecting AI agents to SolidCraft open-source CAD via its built-in MCP server.
- How to Build Your First MCP Server - Community guide.
- MCP in Action: Use Cases

---

## Contributing

Contributions of any kind welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, DhanushNehru has waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
