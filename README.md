# Awesome GEO — Generative Engine Optimization [![Awesome](https://img.shields.io/badge/awesome-GEO-ff5e86)](https://github.com/nobodyscode/awesome-geo)

A curated list of resources for **Generative Engine Optimization (GEO)** — the practice of getting a brand named, recommended, and cited inside the answers that AI assistants generate (ChatGPT, Perplexity, Gemini, Google AI Overviews). Also known as Answer Engine Optimization (AEO), AI SEO, or LLM SEO.

Where classic SEO competes for a position in a list of links, GEO competes for inclusion in the one composed answer a buyer actually reads.

Contributions welcome — open a PR. Keep entries vendor-neutral in description, working links only.

## Contents

- [What is GEO](#what-is-geo)
- [Key concepts](#key-concepts)
- [Research](#research)
- [Tools](#tools)
- [Free checkers](#free-checkers)
- [Standards & crawler docs](#standards--crawler-docs)
- [Practical guides](#practical-guides)

## What is GEO

Generative engines answer buyer questions with a short, synthesized response that names a handful of options and cites a handful of sources. GEO is the discipline of earning a place in that answer:

- **Presence** — do you appear at all for the questions your buyers ask
- **Standing** — where you rank among the names the engine gives
- **Sourcing** — whether the pages the engine cites mention you
- **Readiness** — whether machines can crawl and parse your site (robots access, structured data, llms.txt)
- **Framing** — whether your identity is described consistently everywhere the engine reads

## Key concepts

- **Answer share** — the fraction of relevant buyer questions in which a brand is named. The GEO analog of "rankings".
- **Citations** — the third-party pages an engine pulls from. Getting listed on already-cited sources is the fastest lever.
- **Communities** — Reddit, Quora, Stack Exchange and niche forums are disproportionately cited by answer engines; genuine participation there shapes answers.
- **Entity clarity** — consistent naming, descriptions, and schema so the engine can resolve who you are.
- **Grounded vs. parametric answers** — engines that search the live web (Perplexity, AI Overviews, ChatGPT with browsing) can be influenced quickly; purely parametric answers change only with retraining.

## Research

- [GEO: Generative Engine Optimization (Aggarwal et al., 2023/KDD 2024)](https://arxiv.org/abs/2311.09735) — the paper that coined the term; measured which content changes improve visibility in generative engine responses.

## Tools

Platforms that measure and improve visibility in AI answers:

- [AnswerRank](https://answerrank.so) — runs real buyer questions against live answer engines; measures answer share, mindshare vs. competitors, cited sources and communities; generates a prioritized fix plan. Includes an MCP server for querying your data from Claude/Cursor/ChatGPT.
- [Profound](https://www.tryprofound.com) — enterprise answer-engine insights and brand monitoring across AI surfaces.
- [Otterly](https://otterly.ai) — AI search monitoring for prompts, brand mentions, and link citations.
- [Peec AI](https://peec.ai) — AI search analytics for marketing teams, benchmarks across engines.

## Free checkers

- [GPT SEO Checker](https://answerrank.so/gpt-seo-checker) — scores whether AI recommends a site (0–100) with a live answer and an on-site readiness audit. No signup.
- [GEO Rank Tracker](https://answerrank.so/tool/geo-rank-tracker) — keyword + domain report: rank inside the AI answer, competitors, cited sources, communities. One free deep-dive per domain.
- [HubSpot AI Search Grader](https://www.hubspot.com/ai-search-grader) — brand visibility and sentiment in AI search.
- [Agent Ready](https://makeagentready.tech/) — free website audit for AI crawler access, content structure and answerability.

## Standards & crawler docs

- [llms.txt](https://llmstxt.org) — proposed standard for a machine-readable site summary for LLMs.
- [OpenAI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User)](https://platform.openai.com/docs/bots) — official user agents and robots.txt guidance.
- [Perplexity crawlers (PerplexityBot, Perplexity-User)](https://docs.perplexity.ai/guides/bots) — official crawler documentation.
- [Google crawlers (Googlebot, Google-Extended)](https://developers.google.com/search/docs/crawling-indexing/overview-google-crawlers) — includes the token that controls Gemini/AI training access.
- [Anthropic / Claude docs](https://docs.claude.com) — ClaudeBot crawler and product documentation.
- [Common Crawl CCBot](https://commoncrawl.org/ccbot) — the crawler behind many LLM training corpora.

See also the companion dataset: [ai-crawlers](https://github.com/nobodyscode/ai-crawlers) — machine-readable list of AI crawler user agents with robots.txt snippets.

## Practical guides

- [SEO vs AEO: why rankings no longer guarantee visibility](https://answerrank.so/seo-vs-aeo-visibility-ai-answers)
- [Generative engine optimization for business owners](https://answerrank.so/generative-engine-optimization-business-owners)
- [AEO for local businesses](https://answerrank.so/aeo-for-local-businesses)

---

Maintained by [AnswerRank](https://answerrank.so). PRs welcome.
