# GitHub Workflow Intelligence Sweep

Date: 2026-03-23

## Scope

- Starred repos analyzed: 263
- Followed accounts analyzed: 34
- Repos across followed accounts analyzed: 3,058
- Unique repos scored after dedupe: 3,301
- Starred repos owned by people/orgs you follow: 20

This was a breadth-first sweep across your stars and every public repo from every GitHub account you follow, followed by a deeper clone-and-test pass on the repos most likely to improve your actual workflow.

The raw inventory and appendices live here:

- `raw/`
- `analysis/inventory_analysis.md`
- `analysis/category_shortlists.md`
- `analysis/followed_profiles_top_repos.md`
- `clones/`

## Executive Take

Your graph is already pointing in a coherent direction. The highest-value frontier for you is not "one more model wrapper" or "one more starter kit". It is:

1. Stateful agent transport instead of PTY scraping.
2. Better context packing and retrieval for repo-scale work.
3. Local browser sidecars and browser APIs for sophisticated automation.
4. Domain MCPs for analytics and marketing workflows.
5. Statefulness, logging, and conformance as first-class product features.

If I were upgrading your stack for speed and sophistication right now, I would anchor it on:

- `acpx` for agent-to-agent session transport evaluation.
- `llm` plus `files-to-prompt` for context packaging, plugins, and logged experiments.
- `summarize` for URL/media intelligence and browser-side summarization.
- `emulate` for local vendor API emulation in CI and sandboxed environments.
- `steel-browser` or a similar browser service pattern for advanced web agents.
- `google-analytics-mcp` as the first analytics MCP worth trusting.

## High-Signal People In Your Follow Graph

These are the accounts whose repos most strongly map to "ship sophisticated stuff faster":

- `simonw`: the best signal in your graph for small, composable, docs-first AI/dev tools. The pattern is "single-purpose CLI + plugins + SQLite + excellent docs".
- `steipete`: strong signal for operator-first agent UX, local tool glue, and desktop/browser surfaces.
- `steel-dev`: strong signal for browser sessions, stateful automation, and web-agent infrastructure.
- `addyosmani`: still one of the strongest signals for web performance, frontend discipline, and practical platform literacy.
- `karpathy`: strong signal for simplification, model intuition, and research/teaching repos that clarify underlying mechanics.
- `googleanalytics`, `google-marketing-solutions`, `stape-io`, `sahava`, `juliencoquet`: clear analytics/measurement implementation cluster, not just theory.

## Karpathy, Properly Weighted

Karpathy was already present in the raw follow crawl, but I underweighted him in the first synthesis. That was a miss.

His repos matter here for a different reason than the MCP/browser/tooling repos. They are not mostly about your day-to-day harness workflow. They are about giving you better taste in how to simplify, scope, and automate serious technical work.

The most relevant Karpathy repos for your goal are:

- `karpathy/autoresearch`: probably the most important one for your stated ambition. It turns research improvement into an agent loop around a small, real training setup. The key pattern is "agent edits one file, human edits the program/skill". That is exactly the kind of constrained autonomy that tends to work in practice.
- `karpathy/nanochat`: strong signal for a minimal but real experimental harness. It is a better reference for "compact serious system" than many larger AI repos.
- `karpathy/nanoGPT`: historically important, but now more useful as a baseline than as your forward path.
- `karpathy/llm.c`, `llama2.c`, `minbpe`, `micrograd`: excellent for sharpening your intuitions about what parts of a system truly need complexity and which do not.

What to steal from Karpathy:

- Reduce the editable surface area for agents.
- Keep the core loop small enough to reason about.
- Put the complexity dial in one or two places, not twenty.
- Use real workloads, not toy abstractions, for agent experimentation.
- Prefer educational clarity when it improves system understanding.

The main limit of the Karpathy cluster is that it is more valuable for research taste and systems minimalism than for immediate product-shipping acceleration. But that still makes it very helpful for you.

## What Your GitHub Taste Says About Your Direction

Your stars and follows cluster into five themes:

- Agent workflow and MCP infrastructure.
- Browser automation and web-agent systems.
- Analytics, GTM, GA4, consent, and measurement tooling.
- Frontend/product engineering with a strong performance/DX bias.
- Small composable utilities over giant frameworks.

That is a very good shape if the goal is "state of the art while still shipping". It means you should bias toward glueable systems and thin vertical tools, not giant all-in-one platforms.

## Patterns Worth Stealing

### 1. Treat agent workflows as a protocol problem

The strongest workflow repo in the deep dive was `openclaw/acpx`.

The key idea is that agent orchestration should move off terminal scraping and onto a structured session transport. `acpx` is explicit that it wants to be the smallest useful ACP client, not a giant orchestration framework. See [acpx/AGENTS.md](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/acpx/AGENTS.md#L27) and [acpx/conformance/README.md](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/acpx/conformance/README.md#L1).

What to copy:

- Named persistent sessions per repo.
- Queueing instead of "one terminal per task".
- Structured permission/auth policies.
- Protocol conformance suites, not just integration tests.
- Separate user docs, contributor docs, skill docs, and vision docs.

Why this matters for you:

- It is the cleanest path from "clever prompting" to reliable multi-agent execution.
- It matches the direction of your existing harness-heavy workflow instead of fighting it.

Validation:

- `pnpm install` succeeded.
- `pnpm exec tsx src/cli.ts --help` succeeded.
- `pnpm test` passed: 253 tests, 0 failures.

### 2. Make context engineering boring and reliable

`simonw/llm` and `simonw/files-to-prompt` are not flashy, but they are the kind of tools that compound.

`llm` is strong because it combines a stable CLI, plugin architecture, key management, embeddings, tool support, and logged runs. Its setup docs explicitly support `uv tool install`, `uvx`, and plugin composition. See [llm/docs/setup.md](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/llm/docs/setup.md#L3).

`files-to-prompt` is powerful because it turns messy repo context into deterministic input with almost no ceremony. The tool is tiny, but it solves a real bottleneck cleanly.

What to copy:

- Prefer tiny composable CLIs over heavyweight "context platforms".
- Log prompts/responses to SQLite or equivalent.
- Install extra capabilities as plugins, not branches in core logic.
- Make prompt-packing deterministic and scriptable.

Validation:

- `uv run --with . python -m llm --help` succeeded.
- `uv run --with . files-to-prompt ...` succeeded and produced line-numbered promptable output immediately.

### 3. Use local sidecars for browser and media power

`steipete/summarize` is one of the strongest "workflow sophistication" repos in the sweep.

The standout pattern is not just summarization. It is the architecture: CLI plus browser extension plus localhost daemon plus optional media toolchain. The browser stays lightweight while heavy extraction happens in a local service. See [summarize/README.md](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/summarize/README.md#L23).

What to copy:

- Browser UI as thin control surface.
- Local daemon for heavy work, caching, OCR, transcription, and streaming.
- Graceful degradation when local tools are missing.
- One tool that handles URLs, files, audio, video, PDFs, and stdin.

Why this matters for you:

- This is exactly the kind of architecture that makes a workflow feel "state of the art" instead of brittle.
- It is a better template for research assistants, audit tools, and media-aware automation than most MCP-only repos.

Validation:

- `pnpm install` succeeded.
- CLI came up successfully with a rich command surface via `pnpm exec tsx src/cli.ts --help`.

### 4. Emulate vendor APIs locally instead of mocking them badly

`vercel-labs/emulate` is a very important repo for your workflow future.

The concept is excellent: stateful local drop-in replacements for GitHub, Vercel, and Google APIs for CI and no-network sandboxes. This is a major unlock for agentic systems and testability.

What to copy:

- Local production-like emulators instead of shallow mocks.
- Seedable API state.
- Workspace-level builds when packages depend on internal packages.

Important nuance:

- Running `pnpm --filter emulate build` failed because the leaf package expected its internal workspace packages to already be built.
- Running the root `pnpm build` succeeded, and `node packages/emulate/dist/index.js list` then worked.

This is not a dealbreaker. It is actually a good lesson: if you adopt this pattern, document the correct build entrypoint and treat workspace build order as part of the product surface.

### 5. Browser automation is becoming infrastructure, not a script

`steel-dev/steel-browser` is architecturally important even if you do not adopt that exact repo.

The architecture doc is the key artifact here. Steel models browser automation as a sessionful service with CDP, plugins, file storage, and isolation boundaries, not as a pile of scripts. See [steel-browser/docs/ARCHITECTURE.md](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/steel-browser/docs/ARCHITECTURE.md#L5).

What to copy:

- Session service, not raw browser instances.
- Plugin hooks around browser lifecycle.
- Explicit file handling and session-scoped storage.
- API-first browser actions with schema validation.

Why this matters for you:

- This is the right mental model if you want robust scraping, authenticated workflows, and "live web agents" instead of toy browser automation.

I did not do a full runtime proof here because the repo is heavier and its highest-value paths are cloud/deploy-oriented, but it belongs in your watchlist.

### 6. Domain MCPs should be thin, vertical, and testable

The best domain MCP in the deep dive was `googleanalytics/google-analytics-mcp`.

It is focused, has a tight tool surface, and actually passed tests locally. Its `pyproject.toml` is straightforward, the README defines the tool contract, and the repo does not try to be more than it is. See [google-analytics-mcp/pyproject.toml](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/google-analytics-mcp/pyproject.toml#L1).

Validation:

- `uv run --with pytest --with . pytest -q` passed: 2 tests, 0 failures.

That makes it a credible base pattern for "thin domain MCP around a stable vendor API".

### 7. Not every promising repo is operationally ready

`stape-io/google-tag-manager-mcp-server` is strategically relevant, but it is not clean enough to trust blindly right now.

The repo presents a useful GTM MCP surface and Cloudflare Worker deployment model, but the local build currently fails with an SDK mismatch between `@modelcontextprotocol/sdk` and `agents`. The relevant dependency declaration is in [package.json](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/google-tag-manager-mcp-server/package.json#L29), and the class setup that trips the typing mismatch is in [src/index.ts](/Users/rajeev/Code/research/github-sweep-2026-03-23/clones/google-tag-manager-mcp-server/src/index.ts#L12).

Validation:

- `pnpm install && pnpm run build` failed with TypeScript errors caused by version skew.

This is still useful research because it tells us the idea is good, but the repo is not yet a "drop into your stack tomorrow" choice.

## Best Repos To Adopt Now

These are the most actionable right now, weighted by leverage and actual local evidence:

1. `openclaw/acpx`
2. `simonw/llm`
3. `simonw/files-to-prompt`
4. `steipete/summarize`
5. `vercel-labs/emulate`
6. `googleanalytics/google-analytics-mcp`

## Lower-Yield Follows

Nothing in your follows is totally useless, but a few accounts look low-yield relative to your specific goal of improving workflow sophistication and shipping velocity.

- `rj2301`: only one public repo with no visible traction. Not enough public surface area to learn much from yet.
- `jamessexton-io`: very small public footprint and no strong repo-level signal yet.
- `jamiegleave`: similarly small public footprint and no obvious workflow, agent, browser, or analytics pattern to study.
- `OpenShot`: respectable project, but not especially aligned with the workflow/agent/browser/analytics direction that dominates the rest of your graph.
- `Bukashk0zzz`: current public repo surface looks mostly incidental rather than strategically useful for your present goals.

These are not "bad follows". They just do not seem to be where your next 10x workflow improvements are likely to come from.

## Lower-Yield Stars

Again, these are not worthless. They just look low-signal compared to the best of the set.

- `JayFarei/MiroFish`: low-value duplicate signal because it is a fork of a much more visible upstream (`666ghj/MiroFish`).
- `askgvt-bot/uiclaw`: extremely early and very specific to an OpenClaw UI niche; interesting, but not yet a strong reusable pattern source.
- `blackopsrepl/sabbatic`: feels historically interesting rather than useful for your current workflow direction.
- `preetsuthar17/loftlyy`: more inspiration/content artifact than a workflow or systems repo.
- `RomainVialard/FirebaseApp`: narrow, specific binding with low relevance unless you are directly doing Apps Script plus Firebase work.

There are also several stars that are conceptually useful but should not get much of your time because a better adjacent repo already exists. `karpathy/nanoGPT` is the cleanest example: still valuable, but `nanochat` and `autoresearch` are a much better use of attention now.

## Best Repos To Watch Closely

These are strategically important but need more runtime work, cloud creds, or maturity checks:

- `steel-dev/steel-browser`
- `browserbase/stagehand`
- `firecrawl/firecrawl`
- `coollabsio/coolify`
- `stape-io/google-tag-manager-mcp-server`
- `restackio/*`

## Second Pass: All Followed Repos With 300+ Stars

I re-checked every followed-account repo with at least `300` stars. There are `179` of them.

The first report already covered a lot of the center of gravity, but these were the most important underrepresented repos that deserved explicit incorporation:

### Simon Willison cluster

- `simonw/datasette`: not just a data publishing tool, but a model for API-first software that is still radically inspectable and scriptable.
- `simonw/sqlite-utils`: one of the best examples in your graph of "thin CLI with deep leverage".
- `simonw/shot-scraper`: strong pattern for turning browser automation into repeatable CLI and GitHub Actions workflows.
- `simonw/showboat`: especially relevant to your proof-heavy workflow; executable demo documents are a very strong pattern.

What this adds to the thesis:

- More evidence that Simon's ecosystem is not just about LLMs. It is about composable, inspectable tools with durable file formats and excellent docs.

### Steipete cluster

- `steipete/gogcli`: genuinely high-value if you want serious local Google Workspace automation from the terminal.
- `steipete/mcporter`: one of the better "MCP as code execution/runtime layer" repos in your graph.
- `steipete/Peekaboo`: much stronger than a generic "computer use" toy; it is a serious macOS automation surface.
- `steipete/agent-scripts` and `macos-automator-mcp`: useful because they reinforce a pointer-based guardrail model and local OS automation as first-class workflow primitives.

What this adds:

- Steipete is not just interesting for UX polish. He is building real local operator tooling around MCPs, macOS automation, and Google Workspace automation.

### TanStack cluster

- `TanStack/query`
- `TanStack/router`
- `TanStack/form`
- `TanStack/cli`

These matter because they represent one of the strongest frontend-engineering quality clusters in your follow graph. If you want to ship sophisticated product surfaces faster, TanStack is one of the most practical sources of patterns for type-safe data flow, routing, forms, and agent-friendly CLI scaffolding.

What this adds:

- Your graph does not only point toward AI agents. It also points toward better frontend foundations for serious apps.

### Addy Osmani cluster

- `addyosmani/critical`
- `addyosmani/web-quality-skills`
- `addyosmani/puppeteer-webperf`
- `addyosmani/essential-js-design-patterns`

These are not new-hotness agent repos, but they are still very useful. They bring performance, quality, and web-discipline signal into a graph that could otherwise overfit on agent hype.

What this adds:

- To ship sophisticated things faster, you need quality and performance taste, not just more automation.

### Other useful 300+ star repos that were underweighted

- `googleanalytics/ga-dev-tools`: valuable for concrete Analytics API examples, not just MCP.
- `steel-dev/awesome-web-agents`: useful as a landscape map, though less valuable than a concrete implementation repo.
- `coleam00/context-engineering-intro`: strong signal for structured context engineering workflows, though more template-like than foundational.
- `intellectronica/ruler`: worth watching as a single-source-of-truth instruction distribution layer for multiple coding agents.
- `Dicklesworthstone/mcp_agent_mail`, `agentic_coding_flywheel_setup`, `coding_agent_session_search`: useful ideas, but noisier and less proven than the very top-tier picks.

## Refined Read On The 300+ Star Filter

After the second pass, my view is:

- The best "adopt now" repos are still `acpx`, `llm`, `files-to-prompt`, `summarize`, `emulate`, and `google-analytics-mcp`.
- The most important additions from the missed `300+` set are `datasette`, `sqlite-utils`, `shot-scraper`, `showboat`, `gogcli`, `mcporter`, `Peekaboo`, `TanStack/query`, `TanStack/router`, `TanStack/form`, `TanStack/cli`, `critical`, and `web-quality-skills`.
- Karpathy now clearly sits in the "research taste and constrained autonomy" pillar rather than the "workflow plumbing" pillar.

## Best Ideas To Steal, Even If You Never Adopt The Repo

- `acpx`: conformance tests for agent protocol behavior.
- `llm`: plugins plus logging plus embeddings in one CLI.
- `files-to-prompt`: deterministic context packing.
- `summarize`: browser extension paired with localhost daemon.
- `emulate`: seeded local vendor APIs for CI and sandboxes.
- `steel-browser`: browser automation as a sessionful API service.
- `google-analytics-mcp`: thin domain MCPs that do one thing well.

## The State-Of-The-Art Stack I’d Build For You

If the goal is "ship more sophisticated things, faster", I would assemble your workflow like this:

- Context layer: `qmd` plus `files-to-prompt` plus repo-local research packs.
- Model/router layer: `llm` for pluginable CLI access and logged experiments.
- Agent transport layer: evaluate `acpx` for structured multi-agent sessions.
- Browser layer: Playwright CLI for proof; Steel/Stagehand-style service for persistent browser state.
- Research layer: `summarize` for URL, PDF, YouTube, and media extraction.
- Sandbox layer: `emulate` for GitHub/Vercel/Google flows in CI or no-network runs.
- Analytics layer: `google-analytics-mcp` first; GTM MCP only after the build/runtime surface stabilizes.

## Immediate Recommendations

### This week

- Install and actively use `llm` and `files-to-prompt`.
- Run a serious pilot of `acpx` on one repo where you already delegate work between tools or agents.
- Use `summarize` as your default "URL to actionable context" tool.

### Next two weeks

- Add a local research-pack workflow to your repos modeled after Simon Willison and `docs-sweep`.
- Pilot `emulate` in one CI or sandbox-heavy repo where GitHub/Vercel/Google behavior matters.
- Stand up one analytics assistant flow using `google-analytics-mcp`.

### After that

- Decide whether you want a browser-service architecture in your stack.
- If yes, evaluate `steel-browser` or a similar pattern for authenticated automation, long-lived sessions, and agent-friendly browser APIs.

## Fork Shortlist

I did not fork anything yet because blind forking would create account noise before we know what you want to operationalize. If you want me to fork a proven shortlist next, I would start with:

- `openclaw/acpx`
- `vercel-labs/emulate`
- `googleanalytics/google-analytics-mcp`
- `steipete/summarize`

## What I Would Ignore Or Deprioritize

- Huge generic "awesome" lists unless they produce a concrete tool or pattern.
- Repos that are mostly marketing wrappers around existing agent stacks.
- Domain MCPs without tests, without a clear tool contract, or with obvious dependency skew.
- Browser agent repos that require lots of cloud setup before they demonstrate a local developer win.

## Bottom Line

The strongest move for you is not chasing every new agent repo. It is consolidating around a tighter architecture:

- structured sessions
- deterministic context packing
- local sidecars for heavy browser/media work
- domain MCPs for workflows you actually run
- conformance and logs as part of the product

Your graph already contains that answer. The job now is to operationalize it.
