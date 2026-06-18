---
name: source-grounded-decisions
description: "Use when tasks involve source-sensitive decisions: current or versioned APIs, frameworks, SDKs, CLIs, component libraries, MCP-covered domains, project documentation, official docs, products, policies, releases, pricing, public facts, laws, regulations, or any claim that may be stale or tool-specific."
---

# Source Grounded Decisions

## Overview

Do not rely on pretrained memory for source-sensitive decisions.

Source-sensitive decisions include API usage, framework patterns, SDK behavior, CLI flags, component props, configuration formats, product facts, policies, releases, pricing, and any claim that may have changed or may be documented in local or official sources.

Core rule:

```text
No source-grounded decision without source confirmation.
```

## The Iron Law

If a task is source-sensitive, confirm the highest-priority available source before deciding, coding, recommending, or asserting.

If a relevant MCP exists and you have not checked it, stop. You may not:

- Write or modify API-dependent code.
- Recommend a framework or SDK pattern.
- Claim that an interface, method, prop, option, endpoint, or component exists.
- Choose a migration path or best practice.
- Assert current product, policy, release, pricing, legal, or public factual information.

## MCP Usefulness Inference

Treat installed MCP servers as a strong signal of user intent.

If a MCP server's domain overlaps with the task, assume it is useful until proven otherwise. Check it before using lower-priority sources. Do not skip it because you think you already know the answer.

Domain overlap is enough to inspect the MCP. Exact name matching is not required.

Examples:

- HeroUI MCP available and the task involves HeroUI, React components, UI implementation, or component props: check HeroUI MCP first.
- Postman MCP available and the task involves API collections, requests, tests, examples, or documentation: check Postman MCP first.
- OpenAI docs tooling available and the task involves OpenAI APIs, models, SDKs, or product behavior: check official OpenAI docs tooling first.

## Source Priority Ladder

Use this order by default:

1. Relevant MCP server, MCP tool, MCP resource, or MCP resource template.
2. Local project documentation, repository instructions, checked-in references, and local examples.
3. `llmstxthub` as a discovery index for authoritative `llms.txt` entries.
4. Target official website `/llms.txt` or `/llms-full.txt`.
5. Official documentation, release notes, specifications, changelogs, vendor docs, or standards bodies.
6. Search engine results, only when higher-priority sources are unavailable or insufficient.

Search is fallback, not the default source of truth.

## Required Workflow

1. Decide whether the task is source-sensitive.
2. Inspect available MCP tools and resources for domain overlap.
3. Use relevant MCP sources first when present.
4. Check local project docs before external discovery when repository context matters.
5. If no suitable MCP or local source exists, use `llmstxthub`, the target site's `/llms.txt`, or the target site's `/llms-full.txt` to find official docs.
6. Use official docs before general search.
7. Base the decision on the highest-priority source that answers the question.
8. If the source supports only an inference, say it is an inference.
9. Then act: write code, make the recommendation, or answer the factual question.

## When Lookup Is Required

Lookup is required when the task involves:

- A named framework, SDK, API, CLI, component library, cloud service, database, protocol, configuration format, or MCP-covered domain.
- Current best practices, supported versions, migration paths, product behavior, product availability, pricing, releases, policies, laws, or regulations.
- Interfaces that are easy to hallucinate: props, methods, options, flags, endpoints, schemas, event names, config keys, model names, or package names.
- Context that hints documentation exists but has not been read.

Lookup is usually not required for stable generic programming concepts that do not depend on a specific current tool, API, version, or external fact.

## Common Rationalizations

| Rationalization | Reality |
| --- | --- |
| "I already know this API." | Pretrained memory may be stale. Check the source. |
| "This probably has not changed." | Probability is not evidence for source-sensitive work. |
| "I will write first and fix it if it fails." | Source confirmation must happen before the decision. |
| "The context is probably enough." | If context points to a source, read the source. |
| "Search is faster than MCP." | Relevant MCP has priority because it reflects user intent. |
| "The MCP might be unrelated." | Domain overlap is enough to inspect before skipping. |
| "The official docs are too much work." | Use MCP, `llms.txt`, or targeted official docs before relying on memory. |
| "The user did not explicitly ask me to browse." | Source-sensitive work requires source confirmation unless the user forbids it. |
| "The code compiled, so the API must be right." | Compilation does not prove best practice, current guidance, or semantic correctness. |

## Red Flags

Stop and check sources if you think:

- "I remember the syntax."
- "This library probably still works this way."
- "I can infer the current API from older examples."
- "The MCP is probably unnecessary."
- "I will search instead of checking the MCP."
- "I will answer first and verify later."
- "The docs are implied by the context, so I do not need to open them."

All of these mean: check the source ladder before proceeding.

## Verification Checklist

Before finalizing source-sensitive work, confirm:

- The task was classified as source-sensitive or stable.
- Relevant MCP servers, tools, resources, or templates were inspected.
- Any domain-overlapping MCP was used before lower-priority sources.
- Local project docs were checked when repository behavior mattered.
- Official or `llms.txt`-discovered sources were used before search.
- Claims about APIs, versions, products, policies, or facts are grounded in the highest-priority available source.
- Inferences are labeled as inferences.
- The final answer does not present memory-based guesses as verified facts.
