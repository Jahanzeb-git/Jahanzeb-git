# Hey, I'm Jahanzeb

I build agentic AI and LLM infrastructure — systems that connect models to tools, memory, retrieval, and real-world workflows. Mostly Python, mostly async, increasingly MCP.

## Open source contributions

Work merged into, or proposed against, projects other people run.

### Merged

- **BerriAI/litellm** — co-author on [#41915](https://github.com/BerriAI/litellm/pull/41915) (merged Sep 2026). Model TPM limits were enforced per replica instead of per deployment, so N proxy replicas admitted up to N times the configured limit. My [original PR #40854](https://github.com/BerriAI/litellm/pull/40854) traced it to a local-only cache read that never reached Redis; #41915 carries the fix forward with a direct Redis read and credits me as co-author.

- **serpapi/serpapi-mcp** — [#80](https://github.com/serpapi/serpapi-mcp/pull/80) (merged Nov 2026). SerpApi calls were blocking the event loop. Moved them off it. The maintainer load-tested the change before merging.

- **HarnessRouter/harnessrouter** — [#613](https://github.com/HarnessRouter/harnessrouter/pull/613) (merged Oct 2026). Honour `Idempotency-Key` on `POST /v1/harnesses`, so a retried create replays the original response instead of duplicating the resource.

- **HarnessRouter/harnessrouter** — [#584](https://github.com/HarnessRouter/harnessrouter/pull/584) (merged Oct 2026). Stopped `codex exec` warnings from leaking into the tool-call stream as phantom tool calls.

### Closed without merge

Real work, not accepted upstream.

- **trycua/cua** — [#3798](https://github.com/trycua/cua/pull/3798) (closed Sep 2026). Early PTY output chunks were being dropped for subscribers that attached late to a session.

- **browser-use/browser-use** — [#5777](https://github.com/browser-use/browser-use/pull/5777) (closed Sep 2026). Session-scoped action replay cache, to skip redundant LLM calls when an agent repeats the same action.

### Open

- **opslane/opslane** — [#542](https://github.com/opslane/opslane/pull/542) (open, Oct 2026). Alert when ingestion chunks stay unscrubbed past a threshold.

## CodePilot

[`codepilot-ai`](https://pypi.org/project/codepilot-ai/) — an embeddable autonomous agent runtime for software engineering. Custom tool execution, streaming inference, MCP integration, a terminal multiplexer over Unix domain sockets, and containerised workspaces. MIT licensed, on PyPI.

## What I work on

- Agentic runtimes and custom tool-calling protocols
- MCP clients, tool servers, and orchestration layers
- RAG pipelines, embeddings, and vector retrieval
- Async Python backends for AI applications
- Multi-modal LLM workflows
- Open-weight models and local inference
- Linux runtimes, isolation, and MicroVMs

## Tech stack

Python · FastAPI · asyncio · httpx · Docker · PostgreSQL · Redis · MCP · RAG · vector databases · Go · Linux

## Elsewhere

- LinkedIn — https://linkedin.com/in/2024-jahanzebahmed
- Medium — https://medium.com/@jahanzebahmed.mail
