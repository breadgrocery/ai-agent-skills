---
name: source-grounded-decisions
description: "Use when tasks involve source-sensitive decisions: current or versioned APIs, frameworks, SDKs, CLIs, component libraries, MCP-covered domains, project documentation, official docs, products, policies, releases, pricing, public facts, laws, regulations, or any claim that may be stale or tool-specific."
---

# Source Grounded Decisions

## Overview

For source-sensitive work, choose sources before deciding.

Source-sensitive work includes framework/API/SDK usage, component props, CLI flags, config keys, product behavior, releases, pricing, policy, legal, or any claim likely to be current, versioned, official, or project-specific.

## Trigger

Use this skill when the task names or implies:

- a framework, SDK, API, CLI, component library, cloud service, database, protocol, config format, MCP-covered domain, or official documentation;
- a current best practice, supported version, migration path, release, product fact, pricing, policy, law, or regulation;
- local project docs, checked-in examples, or site-specific `llms.txt` may contain the answer.

Do not force lookup for stable generic programming concepts with no current tool, API, version, external fact, or MCP overlap.

## Source Contract

For source-sensitive work, use the highest available source in this order:

1. Relevant MCP server, tool, resource, or resource template.
2. Local project docs, repository instructions, checked-in references, or local examples.
3. `llmstxthub` as discovery for authoritative `llms.txt` or `llms-full.txt`.
4. The target official site's `/llms.txt` or `/llms-full.txt`.
5. Specific official docs, release notes, specs, changelogs, vendor docs, or standards.
6. Search results, only when higher sources are unavailable or insufficient.

Do not collapse the ladder. A known official docs URL is still layer 5 unless the user explicitly provided that URL.

## Skip Rules

Each skipped layer needs a concrete reason, such as:

- no domain-overlapping MCP is available;
- local docs do not answer this task;
- `llmstxthub` is unavailable, has no target entry, or is insufficient;
- the target site has no `/llms.txt` or `/llms-full.txt`;
- discovery found the specific official page to use;
- the user explicitly provided the URL to use;
- the user forbids network or external lookup;
- the task is stable and not source-sensitive.

If a relevant MCP exists, inspect it before using web docs or memory. Treat installed MCPs as user intent: domain overlap is enough to check.

Treat prompt-provided project rules, local docs, and checked-in examples as local context. External docs may verify syntax, but they do not override project-specific constraints.

If no MCP or local source answers, try `llmstxthub` before target-site `/llms.txt`; try target-site `/llms.txt` or `/llms-full.txt` before a specific official docs page.

If the environment has no way to query `llmstxthub`, record that as unavailable instead of pretending it was checked.

If the user explicitly provides an official URL, use it after relevant MCP/local checks; do not delay it behind generic discovery.

## Output Contract

Before acting, keep an auditable source path:

```text
MCP -> local -> llmstxthub -> /llms -> official docs -> search
```

For concise user answers, do not dump bookkeeping. Mention the sources actually used and any non-obvious skipped layer. If a conclusion is inferred rather than directly stated by a source, label it as an inference.

If the user forbids lookup or no source can be checked, either ask to verify or clearly label the answer as unverified and potentially stale. Do not mark it verified.

## Failure Patterns

Stop before proceeding if you are about to:

- write API-dependent code from memory;
- use web docs before a relevant MCP;
- jump from no MCP/local source directly to a known official docs page;
- skip `llmstxthub` or `/llms.txt` without a concrete reason;
- treat a passing build as proof that the API usage is current or recommended.
