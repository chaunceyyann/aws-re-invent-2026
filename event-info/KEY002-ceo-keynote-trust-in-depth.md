# KEY002 — CEO Keynote: Trust in Depth

**Type:** Keynote (135 minutes)
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Tuesday, December 1, 2026, 8:30 AM – 10:45 AM Pacific
**Where:** The Venetian, Level 2, Ballroom E (also livestreamed)
**Speakers:** Matt Garman (CEO, AWS), with guest speakers listed in the catalog (Barbara Karuth-Zelle, Allianz SE; Tony Xu, DoorDash)

From the livestream screenshot at 10:05 AM Pacific: Matt Garman on stage presenting **Trust in depth** — four stacked layers (`Scope — Before it runs`, `Know — At development`, `Bound — While it runs`, `Observe — After each run`). Visible live caption: `"... the agent's reasoning, so that they hold. Even if your agent ..."`

> Where Defense in Depth limits what can go wrong, this expands what you can safely allow. AWS calls it Trust in Depth.

The full keynote recording is not published yet. These notes combine the live keynote slide with AWS's published [Trust in Depth](https://aws.amazon.com/blogs/machine-learning/trust-in-depth-giving-agents-more-autonomy-without-losing-control/) framework.

## Why four layers instead of "human approves everything"

Agents pick tools and step order at runtime, so a test that passes today does not guarantee tomorrow's path. Putting a human in the loop for every action breaks down under volume: review fatigue sets in and agents sit idle.

**Trust in Depth** separates two kinds of rules:
- **Precise rules** ("only a manager can approve access," "block sign-in before sharing the mailbox") → enforce deterministically and verify with **automated reasoning** over all reachable paths.
- **Judgment rules** ("keep a friendly tone," ambiguous escalations) → constrain access/actions, evaluate behavior after the run, and route genuine ambiguity to a person.

The core rule echoed in the live caption: **enforcement has to sit outside the agent's reasoning** so the boundary still holds if the agent is buggy, manipulated, or hit with a prompt injection. An agent cannot disable a control it does not run.

## The four layers

| Layer (slide) | Timing (slide) | Question it answers | AWS mechanisms |
| --- | --- | --- | --- |
| **1. Scope** | Before it runs | What job does the agent own, which tools/data/services may it reach, what must it never do, and what stays human? | **Kiro** (spec-driven requirements + automated reasoning over specs + property-based tests), **Strands**, **Policies in Bedrock AgentCore** (plain-language rules checked by automated reasoning for over-broad grants or contradictions before activation). |
| **2. Know** | At development *(AWS blog also labels this "at deployment")* | Which agents exist, who authorized each one, and what identity does it carry on every action? | **AWS Agent Registry** (approved catalog of agents, MCP servers, tools, and skills with admin approval workflows), **AgentCore Identity** (per-agent identity verified on every request — no orphaned actions). |
| **3. Bound** | While it runs | Do the agent's tool calls and outputs stay inside limits across the *sequence* of steps? | **AgentCore Policy + AgentCore Gateway** (deterministic enforcement outside the agent, including **temporal policies** that check prior steps in the session), **Bedrock Guardrails + Automated Reasoning checks** (content/PII filtering + formal verification of outputs), **Strands Box** (open-source OS/filesystem/credential sandbox consistent from local dev to prod). |
| **4. Observe** | After each run | Can you reconstruct what the agent did, why, and feed failures back into tests? | **Amazon CloudWatch Omni** (end-to-end traces of model calls, tool calls, and policy decisions on a timeline + built-in evaluators scoring correctness, faithfulness, and tool choice; failed traces become regression datasets). |

## Concrete example: employee offboarding (temporal policy in action)

AWS's published walkthrough shows why single-step permissions are not enough:
- **Goal:** Offboard a departing employee — revoke access, transfer mailbox to successor, reclaim license — without destroying emails under legal hold.
- **Scope:** Agent gets 6 specific tools (block sign-in, check legal holds, place hold, convert mailbox, grant successor access, change license) and **no** account-delete tool. Temporal policies require `sign-in blocked` before `convert mailbox`, and `legal hold checked` before `change license`.
- **Know:** Every change executes under the agent's own identity.
- **Bound:** When the agent tries to convert the mailbox first, **AgentCore Gateway** blocks the call until sign-in is blocked; when it tries to swap the license, the gateway blocks again until legal holds are checked and applied.
- **Observe:** Full trace proves sign-in was blocked first, mailbox transferred, and legal-hold evidence remained intact — without a human approving every click.

## Where this breaks (failure modes)

- **Inherited excess permissions in Scope:** Giving an agent an admin role for one step lets it inherit access across the whole environment; tools can also bundle unintended capabilities.
- **Single-step checks without sequence awareness:** An agent can execute 10 individually permitted tool calls in an unsafe order (e.g., reclaiming a license before checking legal hold) unless temporal policies evaluate session history.
- **Green ops dashboards hiding bad outcomes:** Zero HTTP errors and low latency do not mean the agent picked the right tool or answered faithfully — you need trace-level evaluators, not just infra metrics.
- **Confusing evaluators with proofs:** Model-based evaluators in CloudWatch Omni provide evidence on fuzzy qualities, not mathematical guarantees.

## Related session today

- **AIM2216** — *Trust in Depth: Giving agents more freedom without losing control* (Tuesday, December 1, 2026, 3:00 PM Pacific; breakout, not livestreamed, replay expected later).

## Top 4 launches to track (work & personal projects)

User note, about 10:57 AM Pacific: **AWS Context**, **Amazon Ergo**, **AWS Greenlight**, and **AWS Continuum** stood out as the four best announcements for both work and personal projects.

| Launch | Status (Dec 1, 2026) | Job it does | Headline numbers & Regions |
| --- | --- | --- | --- |
| **AWS Context** | **GA** (Ontologies, Snowflake/Databricks, Glue lineage in preview; Context for code early 2027) | Builds a shared **context graph** over existing data/docs so agents agree on terms, formulas, and rules via MCP tools. | **Free** graph creation & storage for supported AWS data services. GA in `us-east-1`, `us-west-2`, `eu-west-1`. |
| **Amazon Ergo** | **GA** on Bedrock + open weights (Turbo mode in limited preview) | Fast, low-cost frontier open-weights MoE model for software engineering and long-horizon agentic tasks. | **1.1T total / 55B active**, **1M context / 128K output**, **400+ tok/s** (Turbo: 2,200 tok/s on Trainium3SR), **$1/M input, $0.03/M cached, $3/M output**. US & Global cross-Region inference (not China). |
| **AWS Greenlight** | **Preview** | Automated-reasoning governance service: drafts & verifies agent rules, then enforces them deterministically outside the agent. | Kiro power + **Claude Code & Codex plugins**; deploys to **AgentCore Gateway** and **Strands Box**. 7 Regions (`us-east-1`, `us-east-2`, `us-west-2`, `eu-central-1`, `eu-west-1`, `eu-north-1`, `ap-southeast-2`). Pricing/GA TBD. |
| **AWS Continuum** | Code vulns & threat modeling **GA**; software supply chain **Preview**; threats & agents **Gated Preview** | Autonomous multi-model security across the SDLC: validates exploitability in a sandbox, blocks bad packages, discovers shadow agents, opens tested PR fixes. | Shares findings with Security Hub; **Continuum for agents** scans AWS, Azure, and GCP with read-only sensorless discovery. |

### 1. AWS Context — shared context graph for agents

- **Mechanism:** Connects to data where it already lives (Glue Data Catalog, S3, S3 Tables, Redshift, Aurora, RDS, DynamoDB, Athena, SharePoint, Google Drive, Confluence, Salesforce) and maps business definitions, calculations, and policies into a queryable graph. Agents call it through **MCP tools** (AgentCore, AWS Quick, Strands, Claude Code, Kiro).
- **Governance & compounding learning:** Agents inherit existing **IAM permissions**, and every answer traces back to its certified source. Curation policies with human review gate graph updates. When an analyst or agent resolves an ambiguity (e.g., two plant IDs mapping to the same part), the fix updates the graph for every other agent.
- **Pricing & limits:** No extra charge to create and store context graphs for eligible first-party AWS services (Aurora, RDS, DynamoDB, Athena, Redshift, S3 Tables). Currently GA in only 3 Regions (`us-east-1`, `us-west-2`, `eu-west-1`). **Context for code** is not live yet (coming early 2027).
- **Work vs. personal fit:** At work, stops SRE/ops/finance agents from returning conflicting metrics across tables without breaking IAM isolation; for personal projects, free graph storage on AWS data stores + MCP gives coding/personal agents structured project context without building a custom RAG pipeline. [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/), [About Amazon](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation).

### 2. Amazon Ergo — fast, low-cost open-weights agentic model

- **Mechanism:** Open-weights MoE transformer (**1.1T total / 55B active parameters**, **1M token context**, **128K max output**) co-designed with **Trainium3** for software engineering and multi-step agent loops. Runs day-one on **vLLM / SGLang**, fine-tunes on **SageMaker AI**, and works with **Claude Code, Codex, OpenCode, and Kiro**.
- **Speed, cost, & benchmarks:** Over **400 output tok/s** on Bedrock at **$1/M input**, **$0.03/M cached input**, and **$3/M output** (Turbo mode on Trainium3SR reaches **2,200 tok/s**, limited preview, pricing TBD). Public benchmarks: DeepSWE `74.2%`, FrontierSWE v2 `31.5%`, Terminal-Bench 4.0 `46.2%`, AutomationBench-AA `70.0`. On Amazon's held-out AI SWE evals, averaged 14.3 min and $1.41/task (50% faster / 10% cheaper than Kimi K3.1 Pro; 3.5× faster at 1/10th cost vs. Opus 5.5).
- **Enterprise posture:** On Bedrock, runs on Nitro with zero data retention, zero operator access, no training on customer prompts/outputs, and AWS IP indemnity on GA outputs. US cross-Region inference keeps data inside `us-east-1`, `us-east-2`, `us-west-1`, and `us-west-2`.
- **Work vs. personal fit:** At work, $0.03/M cached input + ZDR + IP indemnity + Bedrock smart routing makes high-step SRE/CI agents affordable, and open weights allow self-hosting or domain fine-tuning; for personal projects, 400+ tok/s with a 1M context window at $1/$3 is a high-speed daily driver for coding agents. [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo), [What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/).

### 3. AWS Greenlight — provable guardrails enforced outside the agent

- **Mechanism:** Operationalizes Trust in Depth's **Scope** and **Bound** layers. Drafts deterministic rules from procedures/regulations, infers unwritten rules from agent traces, starts each agent from a safe default (only approved tools and network access), and uses **automated reasoning** to detect rule gaps, conflicts, and privilege-escalation access combinations before activation.
- **Enforcement & developer flow:** Approved policies deploy to **Bedrock AgentCore Gateway** and **Strands Box**, enforcing every action deterministically outside the model even if the agent is buggy or prompt-injected. Available in preview as a **Kiro power** and **Claude Code / Codex plugins** in 7 Regions (`us-east-1`, `us-east-2`, `us-west-2`, `eu-central-1`, `eu-west-1`, `eu-north-1`, `ap-southeast-2`).
- **Limits / silent failure modes:** Enforces only actions routed through the enforcement engine. Proves adherence to the *modeled* rules, not whether the agent's business answer is smart — e.g., a rule blocking refunds over $200 will miss two $150 refunds on the same order unless per-order aggregation is explicitly modeled. Multi-agent delegated authority proofs remain an open hard problem. Pricing and GA date are not published yet.
- **Work vs. personal fit:** At work, directly bridges regulated compliance/SRE guardrails into machine-checked policies instead of prompt wishes; for personal projects, the Claude Code / Codex / Kiro integration with Strands Box lets autonomous coding agents run locally without risking unintended file or cloud mutations. [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/), [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/).

### 4. AWS Continuum — autonomous, exploit-verified security across the SDLC

- **Mechanism:** Multi-model security service building a context graph of your code repos + AWS environment (Config, network reachability, blast radius). Treats generated fixes as hypotheses — attempts to exploit the vulnerability in an isolated sandbox to verify both reachability and the patch before opening a PR (human still approves/merges). Shares findings natively with **AWS Security Hub**.
- **December 1 expansions:**
  - **Threat modeling (GA):** Reviews design docs and source code early so architecture risks are caught before prod.
  - **Code vulnerabilities in OpenAI Daybreak (GA):** Brings findings + proof-of-concept evidence straight into Codex for tested PR fixes.
  - **Software supply chain (Preview):** Checks package installs across build environments and CI/CD pipelines, blocking malicious packages before they enter builds (backed by 195,000+ AWS-contributed OpenSSF malicious package reports).
  - **Threats (Gated Preview):** Investigates GuardDuty alerts with environment context and runs pre-authorized containment (e.g., isolating an EC2 instance or ending a session).
  - **Agents (Gated Preview):** Sensorless, read-only discovery of AI agents across **AWS, Azure, and GCP** (including shadow agents outside AWS Agent Registry), recording model, framework, tools, and identity — paired with new **AWS WAF** LLM/MCP/A2A endpoint discovery and AI Security managed rules.
- **Work vs. personal fit:** At work (especially SRE / image-building / CI pipelines), **Continuum for software supply chain** guards build environments against fast agent-installed malicious packages, **Continuum for code vulnerabilities** eliminates unreachable scanner noise via sandbox proof, and **Continuum for agents** inventories shadow agents across clouds; for personal projects, design-doc threat modeling + verified fix PRs give AppSec coverage without a dedicated security team. [AWS News Blog (Dec 1)](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/), [Continuum GA (Oct 22)](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/).

## Missing from the keynote: AI vs. human watermarking (artwork & code)

User note, about 10:59 AM Pacific: hoped to see AI-vs-human contribution watermarking for both **coding** and **artwork creation**, did not see it from AWS, and is considering building something in-house.

### What AWS actually has today (and why it falls short)

- **Media only, narrow coverage:** Bedrock embeds **invisible pixel watermarks + C2PA Content Credentials** on legacy image/video models (`Titan Image Generator G1`, `Nova Canvas`, `Nova Reel`) and **audio watermarks** on `Amazon Nova 2 Sonic` and `Nova 2.5 Sonic`. However, **Nova Canvas reached end of life on September 30, 2026**, and Bedrock's Watermark Detection API remains in public preview in `us-east-1` and `us-west-2` only (JPG/PNG up to 18 MB). [Watermarking in Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/watermarking.html), [Nova Canvas EOL](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-canvas.html).
- **No code watermarking on Bedrock:** None of Bedrock's text/coding models (including Amazon Ergo) apply a code watermark. Bedrock's own docs state that a watermark does not prove who created or edited content, and a missing watermark does not prove human authorship.

### What frontier labs do (artwork vs. code)

- **Artwork / media uses two layers together:**
  1. **C2PA Content Credentials** (cryptographically signed X.509 manifest inside the file container) — interoperable across OpenAI, Adobe, Google, and AWS; records model, platform, and **chained human edits**. *Silent failure mode:* standard image libraries like Pillow discard the JUMBF container on save without warning. [AWS Builder Center](https://builder.aws.com/content/3J2QIlumF63nkqwxf5RVdcPp52x/bedrock-signs-your-ai-images-pillow-unsigns-them).
  2. **Invisible media watermarks** (e.g., **Google DeepMind SynthID**, which **OpenAI also adopted** alongside C2PA for ChatGPT/Codex/API images) — survives crops, compression, and screenshots that strip C2PA metadata, but only gives a probabilistic "AI signal present" bit, not a human-vs-AI edit ratio. [OpenAI Content Provenance](https://openai.com/index/advancing-content-provenance/).
- **Code has no reliable invisible watermark:** Statistical token watermarks break immediately under formatters (`prettier`, `gofmt`, `black`), variable renames, refactoring, or short diffs because code syntax has low entropy.

### What you can build yourself

| Domain | Layer 1: AI vs. human attribution | Layer 2: Tamper-evidence & survival |
| --- | --- | --- |
| **Artwork creation** | Sign **C2PA manifests** at every handoff using open-source `c2patool` / `c2pa-rs` / `c2pa-python` backed by an **AWS KMS** or **ACM Private CA** X.509 cert: tag AI-generated base assets (`trainedAlgorithmicMedia` + model ID), then append signed ingredient/edit assertions when a human edits/composites in Photoshop or your export pipeline. | Keep pixel watermarks (provider SynthID or open-source robust watermarking) **and** store perceptual hashes (`pHash`) + signed manifests in **DynamoDB + S3 Object Lock** so screenshots/re-encodes that strip C2PA still map back to the original chain of custody. Never save assets through Pillow/ImageMagick without preserving or re-signing the C2PA manifest. |
| **Coding** | Track **line-level AI vs. human provenance** in Git Notes (`refs/notes/ai`) via open-standard **`git-ai`** (works across Cursor, Claude Code, Copilot, Windsurf) plus standardized commit trailers (`Generated-by`, `Co-authored-by`, `Assisted-by`, human `Signed-off-by`). | Sign commits (Git SSH/GPG) and attach signed **in-toto / SLSA** attestations (via AWS KMS / Signer) binding the exact diff hash, agent session/CloudWatch trace ID, and human approver. *Caveat:* cryptographic signatures prove **who declared what for this exact diff**, not whether someone copied code out-of-band from a personal browser tab — pair with sanctioned enterprise coding tools/gateways. |

## Read next

1. [Trust in Depth: Giving agents more autonomy without losing control](https://aws.amazon.com/blogs/machine-learning/trust-in-depth-giving-agents-more-autonomy-without-losing-control/) (Shawn Bice, AWS Machine Learning Blog, Oct 15, 2026)
2. [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) (AWS News Blog, Dec 1, 2026 — Amazon Ergo, AWS Greenlight, Bedrock smart routing)
3. [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) (Amazon Frontier Model Research, Dec 1, 2026)
4. [AWS Context is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/) and [AWS Context free graph creation](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) (Dec 1, 2026)
5. [AWS Greenlight (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) (Dec 1, 2026)
6. [AWS is making a higher standard of security possible](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/) (Dr. Matt Wood, AWS News Blog, Dec 1, 2026 — Continuum expansions & AWS Assurance)
7. [KEY001 — Developer Keynote: 10 principles for building with agents](./KEY001-developer-keynote-10-principles.md)
8. [AIM335 — Build Provable Zero-Trust Agents with Automated Reasoning checks](./AIM335-zero-trust-agents.md)
