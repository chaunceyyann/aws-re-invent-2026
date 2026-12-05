# Project C2 (Project Code Confidence) — Automated code reasoning

**Type:** Launch (gated preview), announced at Developer Keynote (`KEY001`)
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**Announced:** Monday, November 30, 2026
**Authors:** Marc Brooker (VP & Distinguished Engineer), Soonho Kong (Principal Applied Scientist)

User note, about 8:45 PM Pacific: add Project C2 to the notes to learn what it can do, even if we cannot get access to use it yet.

> Project Code Confidence (Project C2) combines large language models with automated reasoning to find hard-to-find bugs.

These notes come from the November 30, 2026 AWS announcement and same-day keynote reporting. Pricing, supported language lists, quotas, and latency numbers are not published yet.

## What job it does

Frontier coding models and static analyzers miss rare state-ordering bugs. A three-node Paxos round has over 90,000 message orderings before counting retries, duplicates, or dropped packets; neither a human reviewer nor an LLM enumerates all of them.

**Project C2** pairs agentic LLMs with formal theorem provers (such as **Lean**) to prove properties over *all* possible orderings rather than testing one trace at a time. It targets reliability bugs that concentrate in error-handling, failure-recovery, multithreaded, concurrent, and distributed-systems code — from a single library up to a distributed system.

It is **not** a replacement for SAST, linters, or vulnerability scanners. AWS notes these are reliability and data-integrity defects rather than classic attacker-exploited CVEs.

## How the loop works

Press coverage of the Developer Keynote reports that Project C2 runs as a **skill inside your coding tool** (so code stays where it is), taking a link to the code plus one or two sentences on the class of bugs to look for. You do not need to write Lean or formal specs yourself. [ITdaily](https://itdaily.com/news/software/aws-project-c2-bugs-automated-reasoning/), [About Amazon](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss).

1. **Infer intent.** Reads the source code and supporting documentation to model what the system is supposed to do.
2. **Attempt a formal proof.** Uses automated reasoning (including the Lean theorem prover) to prove the implementation matches that intent across all execution orderings.
3. **Separate bad intent from a real bug.** On a mismatch, either the inferred intent is wrong (so it loops to refine the spec) or it has found a bug.
4. **Build a runnable repro test.** Generates a concrete test that triggers the bug against the real codebase, confirming it is real and not a proof artifact.
5. **Rate and fix.** Assigns severity, then develops, tests, and can formally prove the correctness of a patch.

AWS also notes engineering layers underneath the loop — retries, guardrails, and parallelization — to keep proof search compute-efficient.

## What AWS found with it

AWS reported testing Project C2 across **22 popular open-source projects**, finding **over 800 bugs** and sharing reproductions and patches with maintainers. Internally, AWS applies it to **Amazon Aurora**, **Amazon DynamoDB**, and **Amazon EBS**.

Three concrete examples published in the announcement:

| Target | Bug class | What went wrong |
| --- | --- | --- |
| Popular Rust profiling library | Local thread safety (9 bugs on a single machine) | Included a bug that could panic the reporting thread and lose data. |
| Open-source in-memory database | Error-handling / Linux `fsync` retry | After a failed `fsync` sets an error flag blocking writes, a background retry that succeeds clears the flag; on Linux, the second `fsync` only guarantees writes *after* the failure are durable, risking data loss on reboot. |
| Open-source Raft distributed KV store | Distributed TOCTOU (lease revocation) | Leader checked leadership once per batch of expired leases. Losing leadership mid-batch let the deposed leader revoke fresh leases granted by the new leader (e.g., allowing two active payment processors). |

## How it compares to other AWS automated reasoning tools

| Tool | Input | Formal engine | Best fit |
| --- | --- | --- | --- |
| **Project C2** | Source code + docs | Theorem prover (e.g., Lean) + runnable repro tests | Concurrency, race conditions, thread safety, TOCTOU, error-path bugs. |
| **Bedrock Automated Reasoning checks** (`AIM335`) | Natural-language prompts & LLM responses + policy doc | SMT-LIB solver over `BOOL` / `INT` / `NUMBER` / enum variables | Verifying AI answers against business/compliance rules (underwriting, eligibility, prose governance). |
| **Linters / SAST / AWS Continuum** | Source code, dependencies, AWS config graph | Static analysis + sandboxed exploit validation (Continuum) | Style, secrets, CVEs, reachable security vulnerabilities. |

## Access and open gaps

- **Availability:** Gated preview for a limited number of customers; AWS opened a sign-up link in the announcement (requesting an invitation requires an AWS Account ID) and plans to expand access over time.
- **Roadmap:** AWS plans to add more automated reasoning techniques over the coming months, spanning bug finding through regression testing.
- **Not published yet:** Pricing, supported programming language list, repository size limits, proof runtime/latency, and data-handling/retention terms for preview users.

## Read next

1. [Project C2: new AWS technique spots the rare bugs the most advanced models miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss) (Marc Brooker & Soonho Kong, Nov 30, 2026)
2. [AIM335 — Build Provable Zero-Trust Agents with Automated Reasoning checks](./AIM335-zero-trust-agents.md) (for how Bedrock's policy-level Automated Reasoning checks differ)
3. [SiliconANGLE coverage of Developer Keynote launches (Project C2, Kiro Crews, Amplify)](https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/)
