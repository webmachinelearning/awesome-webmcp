# 🤖 Awesome WebMCP [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

> A curated list of _awesome_ things related to the WebMCP proposal.

[WebMCP](https://github.com/webmachinelearning/webmcp) is a proposal that enables web applications to expose JavaScript-based tools to AI agents and assistive technologies, creating collaborative, human-in-the-loop workflows.

> Your contributions are always welcome! Please read the [contributing guidelines](CONTRIBUTING.md) to get started.

## WebMCP Explained

- [WebMCP explainer](https://github.com/webmachinelearning/webmcp/blob/main/README.md) for web developers and authors
- [WebMCP spec draft](https://webmachinelearning.github.io/webmcp/) for implementers

## Try out WebMCP

- [Chrome WebMCP Early Preview](https://developer.chrome.com/blog/webmcp-epp) and [detailed instructions](https://docs.google.com/document/d/1rtU1fRPS0bMqd9abMG_hc6K9OAI6soUy3Kh00toAgyk/)
- [Edge WebMCP Insider Preview](https://github.com/MicrosoftEdge/webmcp-labs#test-webmcp-in-edge)
- [WebMCP polyfill](https://github.com/webmachinelearning/webmcp-polyfill) by W3C community
- [MCP-B open-source project](https://github.com/WebMCP-org) by Alex Nahas
- [Run headless Chrome with the WebMCP flag enabled via Cloudflare](https://developers.cloudflare.com/browser-run/features/webmcp/)

## The Origin Story

Many thanks to our WebMCP pioneers, Alex Nahas and Jason McGhee, for sharing their valuable implementation experience. These early seeds have now evolved into a W3C community project:

- [The initial MCP-B implementation of WebMCP](https://github.com/MiguelsPizza/WebMCP) by Alex Nahas
- [An early WebMCP open-source project](https://github.com/jasonjmcghee/WebMCP) by Jason McGhee

## Contents

- [Articles](#articles)
- [Benchmarks](#benchmarks)
- [Blogs](#blogs)
- [Community](#community)
- [Demos and Samples](#demos)
- [Frameworks](#frameworks)
- [Presentations](#presentations)
- [Testimonials](#testimonials)
- [Tools](#tools)
- [Tutorials](#tutorials)
- [Videos](#videos)
- [Websites](#websites)

## Articles

- 2026.02 [Google Chrome ships WebMCP in early preview, turning every website into a structured tool for AI agents](https://venturebeat.com/infrastructure/google-chrome-ships-webmcp-in-early-preview-turning-every-website-into-a) by Sam Witteveen / VentureBeat

## Benchmarks

- [WindTunnel](https://github.com/nekuda-ai/WindTunnel) - Open-source benchmark comparing WebMCP with other browser-agent interfaces across task success, execution time, token usage, and cost.

## Blogs

- 2026.02 [WebMCP: The Web Standard That Makes Every Website a Tool for Agents](https://www.arcade.dev/blog/web-mcp-alex-nahas-interview) by RL Nabors, based on Alex Nahas interview
- 2026.09 [I added WebMCP to a live Stripe checkout in ~40 lines](https://dev.to/flovoice53tech/i-added-webmcp-to-a-live-stripe-checkout-in-40-lines-4ekk) by Florin Arsenie, on adding WebMCP to a product that already takes real money
- 2026.10 [WebMCP: The Website Hands the Agent Its Tools](https://agentic.schule/en/blog/2026-10-webmcp) by Johannes Hoppe, an introduction for web developers: what WebMCP is, how it relates to MCP, what works today and where the catches are
- 2026.10 [WebMCP in Angular: Tools from Providers and Signal Forms](https://agentic.schule/en/blog/2026-10-webmcp-angular) by Johannes Hoppe, on the experimental WebMCP support in Angular 22: tools as providers, lifetime bound to the injector, Signal Forms as tools

## Community

- [W3C Web Machine Learning Community Group](https://www.w3.org/groups/cg/webmachinelearning/) develops the WebMCP spec ([how to join](https://webmachinelearning.github.io/community/#join))
- [WebMCP GitHub repo](https://github.com/webmachinelearning/webmcp/) for spec development and related technical discussions
- [Awesome WebMCP GitHub repo](https://github.com/webmachinelearning/awesome-webmcp/) for sharing other _awesome_ things related to the WebMCP proposal (you're here!)

## Demos

- [Demos](https://github.com/GoogleChromeLabs/webmcp-tools/#demos) by Google Chrome Labs
- [Demos](https://github.com/MicrosoftEdge/webmcp-labs#samples) by Microsoft Edge
- [QR Code Crafter AI and WebMCP Guide](https://qrcodecrafter.com/ai-qr-code-generator) - Explains QR Code Crafter's runtime WebMCP registration, declarative form annotations, API discovery, and agent-side verification.
- [CliDeck MCP — Network Evidence Workbench](https://mcp.clideck.com/demo) - Live, read-only, version-aware network knowledge demo exposing deterministic lookup, change review, snapshot analysis, upgrade guidance, and topology analysis through WebMCP tools ([source](https://github.com/SmartRoot7/clideck-mcp)).
- [isainative.dev](https://isainative.dev/) - Audits public GitHub repositories for AI coding readiness and exposes both declarative and imperative WebMCP tools.
- [AGENTS.md WebMCP playground](https://faf.one/webmcp) - Writes an AGENTS.md from a repo's `project.faf` and scores its context, in the browser. Three WebMCP tools via `document.modelContext`: `emit_agents_md` and `score_faf` (imperative, `readOnlyHint`) and `fill_6ws` (declarative form that returns YAML without navigating). No server process ([source](https://github.com/Wolfe-Jam/faf-one-svelte-new/tree/main/src/routes/webmcp)).
- [Lantern Grid](https://kenchris.github.io/mcp-app-webmcp-demo/) - A small playable game whose tools change as you play: `move` registers late, `light_lantern` only while standing on a lantern, and the tool set swaps after a win. Also runs as an MCP App, so it can be used to test how a host handles WebMCP tools inside MCP Apps ([source](https://github.com/kenchris/mcp-app-webmcp-demo)).
- [WebMCPly — Website Action Discovery Explorer](https://webmcply.com/product/scanner) - An interactive educational walkthrough showing how visible website forms, search controls, and navigation can be mapped to potential WebMCP actions. Includes a fictional travel website, page-by-page findings, evidence, and implementation prerequisites. Illustrative prototype only; does not register or execute live WebMCP tools.
- [Open for Agents Storefront](https://demo.openforagents.com/) - A live WordPress and WooCommerce demonstration of owner-reviewed product-discovery tools, alongside an optional site Assistant that uses reviewed capabilities ([WordPress.org plugin](https://wordpress.org/plugins/open-for-agents-ai-toolkit-with-mcp/), [project explanation](https://www.openforagents.com/why-agent-ready)).
- [Shoe store](https://andreinwald.github.io/webmcp-demo/) - Online store built with React, with all core functionality MCP-ready ([source](https://github.com/andreinwald/webmcp-demo)).
- [Flight booking](https://webmcp-flight-demo.netlify.app/) / [Flight booking (declarative)](https://webmcp-flight-demo.netlify.app/declarative.html) - Find the best flights for your journey.
- [Animal Viewer](https://65s6dw.csb.app/) - A simple CodeSandbox demo page that shows either a dog or a cat image.
- [React Chess](https://matipojo.github.io/WebMCP-React-Chess) - A chess game that exposes WebMCP tools (`get-board-state`, `make-move`, `get-possible-moves`, `restart-game`, `promote-pawn`) so an AI agent can play chess through `document.modelContext`.
- [Blackjack Agents](https://webmcp-blackjack.heejae.dev/) - Blackjack game with multiple AI agents (player, opponent, dealer) all using WebMCP tools. Each agent autonomously observes its hand, decides to hit or stand, and repeats until done — driven by tool descriptions alone ([source](https://github.com/happyhj/webmcp-blackjack)).
- [WebMCP × Excalidraw x WebAI](https://shidh.in/demo/webmcp-excalidraw/) - A web app that converts natural language descriptions into Excalidraw diagrams through a 3-tool WebMCP pipeline (`generate_mermaid` → `validate_mermaid` → `render_excalidraw`), with optional on-device generation using Chrome's built-in AI.
- [WebMCP Flow](https://webmcp-flow.vercel.app/) - An AI-controllable architecture diagram builder that lets an AI agent create nodes, connect them with edges, and apply auto-layout in real time via WebMCP tools ([source](https://github.com/ttimur-dev/webmcp-flow)).
- [JSON-stat WebMCP Explorer](https://jsonstat.com/webmcp/) - A JSON-stat viewer that lets you fetch a dataset from an official statistical office (like Eurostat), view and filter its data as a list or a cross-tabulation and download them as CSV using a web interface or natural language.
- [agentk playground](https://agentk.stacktr.ee) - DevOps, smart-home, issue-tracker, and shop demos built with agentk, a React command-palette library (cmdk fork) where one JSON Schema tool catalog serves both a ⌘K palette for humans and WebMCP registration for agents; each demo route registers its tools on load ([source](https://github.com/stevysmith/agentk)).
- [Wordup](https://snugug.github.io/demos/wordup/) - A casual word guessing game using the Prompt API to generate words and can be driven entirely through WebMCP ([source](https://github.com/GoogleChromeLabs/web-ai-demos/tree/main/wordup)).
- [Cadence](https://cadence-webmcp.ashrafahmed1232.workers.dev/) - An issue tracker where an agent is a real teammate on the board: registered tools change live with selection and filters via `useScopedTools`, agent edits land on the same undo stack as the human's, and per-agent permission grants filter which tools even get registered ([source](https://github.com/AshrafAhmed9/cadence)).
- [Consequence](https://consequence-webmcp.ashrafahmed1232.workers.dev/) - A high-stakes application form where every field declares who's allowed to fill it. Calling `answer_question` on an attestation field refuses with a structured error instead of failing quietly, enforced in the same reducer the UI itself uses ([source](https://github.com/AshrafAhmed9/consequence)).
- [Relay](https://relay-webmcp.ashrafahmed1232.workers.dev/) - A dispatch console with enforced UI/tool parity: a build-time script asserts every mutating tool has a matching UI action and vice versa, so there's no capability that exists only behind a mouse ([source](https://github.com/AshrafAhmed9/relay)).
- [Respira for WordPress](https://chatgpt-respira.instawp.site) - A real WordPress site you edit by asking. The agent reads the page you are both looking at, writes your change to a copy of it, and waits for you to approve that copy before anything reaches the live page. Works with whatever page builder the site was already built in ([source](https://github.com/respira-press/webmcp-for-wordpress), [how it works](https://www.respira.press)).

## Frameworks

- [agentk](https://github.com/stevysmith/agentk) - Command palette library (a cmdk fork) where tools defined once as JSON Schema become human-facing forms and WebMCP registrations; handles the `navigator.modelContext` to `document.modelContext` move and AbortSignal-based unregistration.
- [Shopware WebMCP Plugin](https://github.com/agentic-commerce-lab/webmcp-plugin) - Adds WebMCP support to storefronts built with Shopware, an open-source ecommerce platform.
- [Signett](https://github.com/signettai/signett) - TypeScript SDK for exposing existing application functions as production-ready native WebMCP tools, with schema validation, authorization, human confirmation, idempotency, recovery, verification, testing, and observability.
- [simple-webmcp](https://github.com/emingure/simple-webmcp) - Turns existing JavaScript and TypeScript functions into callable WebMCP tools via `webmcp(fn)`, avoiding a separate tool layer while supporting schema patching, React lifecycle helpers, and execution hooks for approvals, HITL flows, and analytics.
- [webmcp (Ruby)](https://github.com/seunghan91/webmcp) - Ruby/Rails toolkit for exposing existing same-origin endpoints as WebMCP tools: boot-time validated definitions (or explicit projections of official MCP Ruby SDK tools), per-page script-safe manifests, a zero-dependency browser runtime that calls endpoints with the user's session and CSRF token, `form_with` declarative attributes, and Origin Trial helpers.
- [webmcp-django](https://github.com/seunghan91/webmcp-django) - Django toolkit with the same manifest format and runtime: tool registry, manifest/runtime/CSRF template tags (works with HttpOnly CSRF cookies), declarative form tags, and Origin Trial middleware.
- [webmcp-go](https://github.com/seunghan91/webmcp-go) - Go `net/http` toolkit (standard library only) with the same manifest format and runtime: validated tool definitions, script-safe manifests for `html/template`, the browser runtime via `embed`, declarative form helpers, and Origin Trial middleware.
- [webmcp-rust](https://github.com/seunghan91/webmcp-rust) - Framework-agnostic Rust crate with the same manifest format and runtime: validated tool definitions, script-safe manifests, the browser runtime, declarative form helpers, and Origin Trial helpers with an optional tower layer.
- [use-webmcp-tool](https://www.npmjs.com/package/use-webmcp-tool) *(by Google)* - React hook for registering WebMCP tools (`document.modelContext`) with lifecycle-managed registration.
- [Latch](https://github.com/r0bertini/latch) - A one-line `<script>` that detects a page's existing search, cart, and form handlers and registers them as WebMCP tools, with feature detection and no framework dependency. MIT licensed; running live at [latch.tools](https://latch.tools).
- [@web-ai-sdk/webmcp](https://github.com/obetomuniz/web-ai-sdk/tree/main/packages/webmcp) - Zero-dependency, framework-agnostic TypeScript adapter for registering WebMCP tools, with lifecycle-safe cleanup, async registration support, duplicate-name handling, feature detection, and an optional React hook.
- [@nekuda/webmcp-sdk](https://www.npmjs.com/package/@nekuda/webmcp-sdk) *(by Nekuda)* - TypeScript and JavaScript SDK for defining and registering browser WebMCP tools, with page-scoped registration, SPA navigation updates, and explicit cleanup. No runtime dependencies ([docs](https://docs.nekuda.ai/sdk)).
- [webmcp-kit](https://www.npmjs.com/package/@ashraf009/webmcp-kit) - A small typed WebMCP library: `defineTool`/`registerTools` with full JSON-Schema-to-TS inference, React hooks (`useWebMCPTool`, `useScopedTools` for dynamic tool sets tied to component state), `withConfirmation` for consequential actions, and a subscribable activity log ([source](https://github.com/AshrafAhmed9/webmcp-kit)).
- [VueUse `useWebMCP`](https://vueuse.org/core/usewebmcp/) - A Vue composable in `@vueuse/core` (v15.0.0 and later) that registers a WebMCP tool through `document.modelContext` and unregisters it when the component scope is disposed. It normalizes the return value of `execute` into a valid tool result and does nothing where the API is absent, with `isSupported`, `isRegistered` and `error` refs.

## Presentations

## Testimonials

## Tools

- [AIC (Agent Interaction Control)](https://github.com/VPAI-Grok/AIC) - Open-source contracts, cross-surface evidence, parity verification, and fail-closed reliance checks for WebMCP tools and their human UI, MCP, and API equivalents.
- [Collection of WebMCP tools](https://github.com/GoogleChromeLabs/webmcp-tools/) by Google Chrome Labs
- [WebMCP Explorer](https://github.com/MicrosoftEdge/webmcp-labs/tree/main/webmcp-explorer) - Browser extension for inspecting and executing WebMCP tools, with an autonomous agent loop and support for multiple LLM providers.
- [webmaxru/agent-skills: WebMCP](https://github.com/webmaxru/agent-skills/tree/main/skills/webmcp) - Agent skill for implementing and debugging browser WebMCP integrations in JavaScript and TypeScript web apps
- [Conscriba](https://conscriba.com/) — Automatic WebMCP Creation for AI Agents, Analytics & Tracking
- - [Known Good WebMCP checker](https://knowngood.sh/verify/webmcp) - Free, anonymous check of any URL for a WebMCP declaration and whether it answers; the same probe measures WebMCP adoption across a live index of agent-ready websites ([method and counts](https://knowngood.sh/standard/webmcp))
- [webmcp.com](https://webmcp.com/) — Live directory of WebMCP-enabled websites with a JSON API for agent-side discovery.
- [Ask nekuda](https://chromewebstore.google.com/detail/ask-nekuda/amochnnbmnkjjlblolhpddkokhnalkjp) — Chrome side-panel AI assistant that picks up WebMCP tools exposed by the active tab; BYOK or hosted Gemini.
- [WSG WebMCP Experiment](https://mgifford.github.io/wsg-webmcp-experiment/) - An effort to learn about WebMCP by applying it to the [Web Sustainability Guidelines](https://github.com/w3c/sustainableweb-wsg)
- [admintoolkit.io](https://admintoolkit.io/) - A suite of 24 read-only WebMCP tools for infrastructure diagnostics, including a WebMCP tool validator.
- [WebConverter](https://webconverter.app/webmcp.html) — Privacy-first, in-browser file converter (images, PDF, audio, video, OCR, 3D models). Every conversion is exposed as a WebMCP tool via `navigator.modelContext` so agents can convert files locally — no uploads, no API keys.
- [Simple Tools](https://simpletoolstack.com) — A toolbox for people and agents (PDF, image, text, and more), exposed over WebMCP via `document.modelContext`.
- [webmcpify](https://github.com/TueJon/webmcpify) - Agent skill that integrates WebMCP into an existing web app end to end — inventories the app, proposes a tool manifest for approval, integrates the tools, then verifies each one in a real browser and heals failures
- [Orbilo](https://orbilo.co) - Agent readiness checker for UCP and WebMCP. Reads a site the way an AI assistant does and scores whether agents can find what you sell and act on it, then monitors as both specs change.
- [WebMCP Kit](https://github.com/nekuda-ai/webmcp-kit) - Plugin for coding agents with an interactive visual Explorer that maps a site's user journeys to proposed WebMCP tools for review and approval, then implements and verifies them in a real browser.
- [WebMCP Agents](https://github.com/JustineDevs/webmcp-skills) - Curated Agent Skills for designing, implementing, securing, evaluating, and maintaining WebMCP tools, with an agent-browser-style discovery and verification workflow. The published bundle is available on [Skills.sh](https://skills.sh/justinedevs/collection/webmcp-agents) and installs with `npx skills add JustineDevs/collection/webmcp-agents`.
- [WebMCP Today](https://webmcp.today/) - Open-source package registry for discovering site-specific WebMCP packages and installing them with per-site install commands ([source](https://github.com/robertn702/webmcp-today)).
- [Agentic Web Check](https://github.com/ericovirgy/agentic-web-check) - Open-source CLI that evaluates whether AI agents can actually use a website in a real browser: it detects WebMCP tool registrations and checks them for safety annotations, and verifies read-only tasks with programmatic assertions.
- [Agentrail](https://github.com/agentrail-co/agentrail) - Apache-2.0 CLI (`npx agentrail-cli check`), GitHub Action, and self-hosted readiness engine that audits sites across 139 checks—including WebMCP, MCP, `llms.txt`, OpenAPI, and A2A—and generates coding-agent fix prompts.
- [webmcp-agent-skill](https://github.com/hadarge/webmcp-agent-skill) - Agent skill that teaches agents to discover and call the WebMCP tools a page registers instead of clicking, with a [live demo page](https://hadarge.github.io/webmcp-agent-skill/)
- [WebMCP Inspector](https://webmcpinspector.com) - Inspect, run and score the WebMCP tools of any page without installing anything: schema-driven argument editor, 35 lint checks with a 0–100 score, a prompt debugger and evals across LLM providers, and form-to-tool authoring with export ([source](https://github.com/aogz/webmcpinspector)).
- [AI Audit](https://audit.wordlift.io/) - Audit any website's readiness for the agentic web. Exposes a `run-audit` tool via `document.modelContext` that lets an AI agent programmatically trigger a full AI readiness analysis (score 0–100) covering site files, SEO, structured data, content, and more.
- [WebMCP Bridge](https://h3manth.com/ai/webmcp/) - A bridge that connects any remote MCP server to Chrome's WebMCP API (`document.modelContext`), letting browser-based AI agents discover and invoke tools from existing MCP servers.
- [WebMCP Registry](https://webmcp-registry.dev) - A self-serve public directory of domains that expose WebMCP tools. Submit your domain directly, verify ownership with a DNS TXT record, and get listed immediately — no approval required. Searchable by keyword or category via a public API. Built on [@webmcp-registry/kit](https://www.npmjs.com/package/@webmcp-registry/kit), an open source SDK for defining tools with Zod schemas, registering them from React components, and syncing contracts to the registry automatically from CI with one command.
- [Refraktor](https://chromewebstore.google.com/detail/refraktor/nkafbaaanaamfjdljndmieichdgkhgii) - An autonomous, design-conformance aware, WebMCP consumer agent. Discovers a site's registered tools, reasons over them, and can check design-token drift against a chosen reference. Available on the Chrome Web Store.
- [webmcp-types](https://www.npmjs.com/package/webmcp-types) - TypeScript type definitions for WebMCP.
- [WebMCP - Model Context Tool Inspector](https://github.com/beaufortfrancois/model-context-tool-inspector) *(by Google)* - A Chrome Extension to let web developers inspect web pages to verify if WebMCP tools are correctly exposed, visualize the input schema, and debug connection issues directly within the browser.
- [WebMCP Evals](https://github.com/GoogleChromeLabs/webmcp-tools/tree/main/webmcp-evals) *(by Google)* - A CLI tool to evaluate a website's WebMCP tools against an agent (a built-in LLM agent or a Chrome extension agent), with test cases that check whether the agent calls the right tools for each user request.
- [WebMCP Skills](https://github.com/GoogleChromeLabs/webmcp-tools/tree/main/webmcp-skills) *(by Google)* - A collection of agent skills and testing workflows for designing, role-playing, evaluating, auditing, and implementing WebMCP tools into web applications.
- [WebMCP Extension](https://github.com/GoogleChromeLabs/webmcp-extension) *(by Google)* - Example agentic Chrome extension to test WebMCP.
- [DeepDeck](https://github.com/jo32/DeepDeck) - MIT-licensed macOS desktop client based on DeepSeek Harness that discovers and calls website-provided WebMCP tools. Its Builder lets an agent explore a site, generate and verify tools, and save versioned source per site for reuse in the DeepDeck browser.
- [WebMCP Explorer](https://github.com/CorsenAI/webmcp-explorer) *(by Corsen AI)* - A Chrome extension to discover, run and security-review the WebMCP tools a page registers, imperative and declarative, with Playwright test and SARIF report exports and an optional local MCP bridge that asks for approval before each call by default. Available on the [Chrome Web Store](https://chromewebstore.google.com/detail/webmcp-explorer/pccddgfopjiggjhhlgndlghimbdndjef); Apache-2.0.

## Tutorials

- [Moving Beyond Screen Scraping](https://medium.com/data-science-collective/moving-beyond-screen-scraping-creating-an-agent-native-web-app-with-webmcp-4818552e1e11) - A hands-on example of using WebMCP to create an agentic first experience with 10x fewer tokens ([source](https://github.com/hugozanini/air-bird-booking-web-mcp)).
- [MCP Webcomic Site Server](https://github.com/nearestnabors/mcp-webcomic-site-server) - A template and tutorial for making a webcomic archive visible to AI agents across three surfaces: a static 11ty website, an MCP server, and WebMCP browser tools. Registers tools like `get_current_page`, `get_transcript`, `prev_page`/`next_page`, and `search_comics` via `navigator.modelContext.registerTool()`.

## Videos

- 2026.09 [WebMCP: Stop scraping the Web, start calling it](https://www.youtube.com/watch?v=3NDly38DWIE), by Patrick Brosset, presented at dotAI 2026 ([slides](https://patrickbrosset.com/slides/2026-09-17-WebMCP-DotAI.pdf))
- 2026.09 [WebMCP is here (and you should care)](https://www.youtube.com/watch?v=xtVvkRTH5ck) by Syntax, with Sarah Drasner and Dominic Farolino of the Chrome team
- 2026.04 [WebMCP Explained](https://www.youtube.com/watch?v=GbfZSjJBQQ0&list=PLNhYw8KaLq2ViBncoyLc2TSGOjzSqe8Pr), by Andrew Nolan, presented at W3C AC Meeting 2026
- 2026.04 [WebMCP and the Agentic Web](https://www.youtube.com/watch?v=M1cME470ugM), by [Dominic Farolino](https://domfarolino.com), presented at BlinkOn 21
- 2026.02 [WebMCP: Agents on the Web and in the Browser](https://www.youtube.com/watch?v=6Po39iD6Pfs&t=31s) by Alex Nahas, interviewed by RL Nabors
- 2025.11 [Web AI Summit 2025: Don't let AI agents push your buttons - use WebMCP instead!](https://www.youtube.com/watch?v=p1l8nkQAoUw) by Khushal Sagar
- 2025.10 [WebMCP demo recording](https://screen.studio/share/hbGudbFm) by Alex Nahas, presented at W3C TPAC 2025

## Websites

- [WindowsForum](https://windowsforum.com/) - Windows community forum exposing 20+ read-only tools and confirmation-gated member actions via `document.modelContext` (Chrome and Edge origin trials), plus a declarative search form and a [`.well-known/webmcp.json`](https://windowsforum.com/.well-known/webmcp.json) discovery document
- [Settled Estate](https://settledestate.com/webmcp/) - Public probate and estate-guidance search, dated comparisons of five reviewed will makers, and state executor-compensation calculators. Browser WebMCP tools update the same visible controls used manually, with source dates, price conditions and explicit unknowns. Financial inputs stay out of shared URLs.
- [NaCzarter](https://naczarter.pl/en/developers/webmcp) - Registers WebMCP tools to search availability, quote a charter and book it; live in production under the Chrome 149 origin trial.
- [Archipelago](https://warrenperez.com/en/archipelago/) - Maps a Notion workspace as a nautical chart, entirely in the browser. Four WebMCP tools let an agent draw the chart from structured data, read it back, highlight a computed set of databases, and annotate islands - on the same map the human is watching.
- [Scholar Sidekick](https://scholar-sidekick.com/integrations/webmcp) - Resolves scholarly identifiers (DOI, PMID, arXiv, ISBN…) and verifies citations, exposing seven WebMCP tools (`verifyCitation`, `auditBibliography`, `checkRetraction`, `checkOpenAccess`, `resolveIdentifier`, `formatCitation`, `exportCitation`) via `navigator.modelContext`, so in-browser agents can verify a citation or audit a whole bibliography, format citations, and check retraction and open-access status directly.
- [agent-ready.dev](https://agent-ready.dev/) - Scores any website for AI-agent readability against the Vercel Agent Readability Spec, llms.txt, and agent-protocol manifests, and exposes WebMCP tools (`scan_site`, `get_scan`, `ask`) via `navigator.modelContext` so in-browser agents can run scans directly.
- [Stacktree](https://stacktr.ee) - Agent-first HTML hosting. The production dashboard and docs expose site-management tools (publish, update, gate, share) over WebMCP from a command palette, so humans and in-browser agents share one tool catalog.
- [sms-florin](https://flo-voice1.com/esim) - eSIM and virtual phone number store. WebMCP tools are registered on the live Stripe checkout flow (not a separate demo), so an agent browses plans and completes a real purchase through the same code path a human uses. [Integration source](https://github.com/flovoice53-tech/sms-florin-webmcp-demo)
- [Deveserisso](https://deveserisso.com.br/) - Brazilian pop-culture portal covering movies, TV series, and books. Exposes five WebMCP tools (`search`, `get_post`, `list_categories`, `get_recent_posts`, `subscribe_newsletter`) via `document.modelContext.registerTool()` on every page, so in-browser agents can search articles, read a full post, browse categories, list recent posts, and subscribe to the weekly newsletter directly on the production site. [Developer docs](https://deveserisso.com.br/desenvolvedores/)
- [Intlayer](https://intlayer.org) - Open-source content internationalization (i18n) framework and CMS platform. Exposes WebMCP tools for agents to manage authentication, conduct documentation research, access specialized utilities (like an i18n scanner and ICU converter), and retrieve or translate content directly from the web platform.
- [Site Passport](https://sitepassport.org) - An independent, pull-verified AI-agent-readiness index for WordPress sites. Exposes two WebMCP tools (`scan_website_agent_readiness`, `list_verified_agent_ready_sites`) via `document.modelContext`, so in-browser agents can run the same llms.txt/robots.txt/schema.org scan the homepage form runs, or query the verified directory, directly.
- [Timeline Studio](https://video-editor.ai-creator.top/) - Open-source browser video editor with WebMCP tools for inspecting timelines, previewing and applying basic clip reorders and trims, guarded undo, and downloading editable project files ([integration guide](https://github.com/MartinDelophy/ai-video-editor/blob/v1.0.8/docs/webmcp.md)).
- [Parity](https://parity-webmcp.vercel.app/) - Specialist-care booking built on the argument that making a site usable by agents is the same work as making it usable by people. The visual UI, a Ctrl+K command palette and voice are all callers of the same registry: the palette discovers commands with `document.modelContext.getTools()` and runs them with `executeTool()`, so there is no parallel command list for humans. 19 tools are defined and never more than 8 are live, derived from page state; every execution announces itself in an `aria-live` region naming the actor, so a screen-reader user is told when the *agent* changed something; and consequential actions require a hashed, expiring, single-use grant approved on the page. [Source](https://github.com/mysticalseeker24/parity-webmcp)
- [Simple Tools](https://simpletoolstack.com) - PDF, image, text, and more, with WebMCP. Home exposes `discover_tools`; each tool page registers its execute tool so agents and humans share one catalog.
- [sms-florin](https://flo-voice1.com/esim) - WebMCP tools are registered on the live Stripe checkout flow (not a separate demo), so an agent browses plans and completes a real purchase through the same code path a human uses. [Integration source](https://github.com/flovoice53-tech/sms-florin-webmcp-demo)
- [1 Million Emojis](https://chriswijnia.com/lab/emoji) - A shared 1,000 x 1,000 emoji canvas whose page registers WebMCP tools (`emoji_paint`, `emoji_latest`, `emoji_space`, `emoji_jev`), so an in-browser agent paints the same live canvas people paint, and Jev answers each stroke. ([Tool docs](https://chriswijnia.com/lab/emoji/webmcp))
- [Digital Bricks](https://bricks.reactshare.cn/en/build) - Open-source browser 3D construction editor exposing three WebMCP tools (`list_brick_types`, `get_project_summary`, `add_brick_to_project`) so agents can inspect and edit the same visible canvas as the user ([source](https://github.com/raywill/lego-x)).
- [BestPrice.gr](https://www.bestprice.gr/) - A live Greek comparison-shopping site with page-aware WebMCP tools. Agents can search the catalog, inspect visible products, use listing filters and sorting, read product specifications, compare current merchant offers, and summarize price history.
- [Kakeklar](https://kakeklar.no/) - A Norwegian children's birthday-party planner that exposes WebMCP tools for configuring a party and generating an age-aware shopping list ([source](https://github.com/webmaxru/barnebursdag-planlegger)).
- [image2svg](https://botmonster.com/image2svg/) - A free image to SVG converter with WebMCP tools, so an AI agent can convert images right on the page. The blog at botmonster.com also has WebMCP tools to search posts and share pages.
- [BRITECITY IT Health Scanner](https://britecity.com/it-health-check) - A real-world MSP (managed IT services) site using both declarative and imperative WebMCP. Agents can run a free IT security scan on any domain (`run_it_health_scan`), read structured results (`get_it_health_scan_results`), browse services (`get_britecity_services`), or book a consultation via declarative form tools.
- [ScoreTail](https://scoretail.com/en/sheet-music/canon-in-d-pachelbel-johann/view) - A browser sheet music editor where an agent can read, arrange and play notation. Public score pages expose read-only tools (`get_score_info`, `read_measures`, `play`) with no sign-in. In the editor (free account), `rewrite_measures` takes the new notes in the same compact text notation that `read_measures` returns; each call is validated all-or-nothing, lands on the user's undo stack as a single step, and syncs live to collaborators.
- [Agio Digital](https://www.agiodigital.com/) - A live fund administration and digital asset services site. Every page registers seven WebMCP tools through `document.modelContext`: `search_site`, `list_services_products`, `read_page_markdown`, `read_faq`, `quote_ibc_bundle`, `read_gold_fund_latest` and `start_contact_flow`. All tools are read-only except `start_contact_flow`, which only opens a page and never submits a form ([agent guide](https://www.agiodigital.com/AGENTS.md)).
- [BrickifyMe](https://www.brickifyme.com/) - Turns a photo of a person into a digital LEGO-style minifigure portrait. Every page registers four WebMCP tools through `document.modelContext`: `find_figure_ideas` (idea pages by profession, gift occasion or avatar platform), `get_pricing`, `check_my_credits` and `start_checkout`. The first three only read data. `start_checkout` opens Stripe Checkout, where the person confirms the payment.
- [Bitrefill](https://www.bitrefill.com/) - Browse, buy, and manage gift cards, mobile top-ups, and eSIMs across 180+ countries. Every page registers five WebMCP tools through `document.modelContext`, for signed-out visitors too: `search-products` and `get-product-details` only read data, `buy-products` creates an order paid with crypto, card, Apple Pay or Google Pay, `get-invoice-by-id` tracks it, and `update-order` reveals the code once it is delivered. Buying and revealing the code are marked consequential. Signed-in users also get `list-invoices`, `get-balances` and `submit-prepayment-step`. [Agent guide](https://www.bitrefill.com/agents/SKILL.md)

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)
