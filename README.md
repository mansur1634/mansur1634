### Hi, I'm Mansur

Senior software engineer moving into AI engineering. I like building LLM-powered tools that do real, repetitive work - and that keep a person in charge of the decisions that matter.

**What I'm exploring in AI**

- **Agents and tool use** - multi-step workflows with Claude Code, MCP servers and sub-agents that plan, act and report back
- **Retrieval and RAG** - embeddings, vector search, and grounding answers in real documents
- **Evals** - measuring whether an AI feature actually works instead of trusting a demo
- **Human-in-the-loop design** - guardrails, review gates and outputs that stay truthful

**Featured projects**

[**ShortList**](https://github.com/mansur1634/ShortList) - a local, human-in-the-loop AI job-search assistant. It pulls tens of thousands of postings from public ATS APIs, explains how each one matches your resume, tailors the resume without inventing anything, and pre-fills the application form. It never presses Submit.
<br><sub>Python · Flask · Chrome extension (MV3) · pytest · GitHub Actions · Claude Code</sub>

[**ecommerce-agent-team**](https://github.com/mansur1634/ecommerce-agent-team) - a Claude Code multi-agent team that runs an online shop: an Opus head that plans and decides, Sonnet workers that execute, a Haiku helper for small jobs, and an independent QA agent that checks the live pages. Model routing keeps cost down; owner approval gates keep control.
<br><sub>Claude Code sub-agents · skills · brief/report protocol · Python · pytest</sub>

[**llm-eval-skill**](https://github.com/mansur1634/llm-eval-skill) - a Claude Code skill and small Python library that adds regression evals to any LLM feature: golden datasets, deterministic checks, LLM-as-judge where needed, and a CI gate that fails when quality drops.
<br><sub>Python · evals · LLM-as-judge · Anthropic SDK · GitHub Actions</sub>

[**agentic-qa-swarm**](https://github.com/mansur1634/agentic-qa-swarm) - three independent QA agents explore a web app across phone, tablet and desktop emulation; bugs are confirmed by agreement or deterministic re-run and turned into Playwright regression tests. Measured on a demo app with 10 planted bugs: 8/10 found by the live agents, with every miss and false positive documented.
<br><sub>Claude Code sub-agents · Playwright · Python · pytest · GitHub Actions</sub>

[**playwright-test-skill**](https://github.com/mansur1634/playwright-test-skill) - a Claude Code skill that writes a Playwright end-to-end suite for any web UI. It maps the running app from its accessibility tree, writes role-based tests, then proves them: no flakes over 3 repeats, and a planted bug must turn the suite red (3 of 19 demo tests catch it). Screenshots, video, traces and highlighted actions are run-time switches.
<br><sub>Claude Code skills · Playwright · TypeScript · axe accessibility · GitHub Actions</sub>

[**docs-rag-mcp**](https://github.com/mansur1634/docs-rag-mcp) - local RAG over a docs folder, exposed to Claude Code as an MCP server. Compares BM25, embeddings, hybrid fusion and reranking on 50 blind questions: hybrid + rerank lifts hit@5 from 0.80 to 0.94, and answers stay grounded (no unsupported claims; 10/10 refusals on out-of-scope questions). Adds incremental re-indexing and three measured guardrail layers, misses included.
<br><sub>RAG · MCP · fastembed · BM25 · reranking · evals · Python</sub>

**Tech I work with**

Python · TypeScript · Java · Angular · Spring Boot · Flask · LLM APIs (Claude) · Claude Code

**Right now**

Open to AI engineer roles.
