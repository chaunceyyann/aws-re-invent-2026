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

## Read next

1. [Trust in Depth: Giving agents more autonomy without losing control](https://aws.amazon.com/blogs/machine-learning/trust-in-depth-giving-agents-more-autonomy-without-losing-control/) (Shawn Bice, AWS Machine Learning Blog, Oct 15, 2026)
2. [KEY001 — Developer Keynote: 10 principles for building with agents](./KEY001-developer-keynote-10-principles.md) (see Principle `08`: *Trust the boundaries, not the agents*)
3. [AIM335 — Build Provable Zero-Trust Agents with Automated Reasoning checks](./AIM335-zero-trust-agents.md)
4. [AWS is making a higher standard of security possible](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/) (Dr. Matt Wood, AWS News Blog, Dec 1, 2026 — Continuum for agents, supply chain, threats, and threat modeling)
