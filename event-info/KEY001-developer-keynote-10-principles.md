# KEY001 — Developer Keynote: 10 principles for building with agents

**Type:** Keynote (75 minutes)
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Monday, November 30, 2026, 7:30 PM – 8:45 PM Pacific
**Where:** The Venetian, Level 2, Ballroom E (also livestreamed)
**Speakers:** Eric Johnson, Marc Brooker, Martin Beeby, Neha Rungta

User note, about 8:50 PM Pacific: the Developer Keynote 10 principles are very good; capture solid notes on them.

> Go from idea to live app in minutes, build agents that work, and trust the code AI writes.

The 10 principles below are transcribed directly from the live keynote slide photo (with principle `08` highlighted on stage). A full keynote transcript is not published yet; the mechanism notes connect each principle to the AWS tools and launches published alongside KEY001 on November 30, 2026.

## The 10 principles at a glance

| # | Principle (from slide) | Core shift | Related KEY001 / 2026 AWS mechanisms |
| --- | --- | --- | --- |
| **01** | **You are the architect, not the typist.** | Own architecture, contracts, invariants, and trade-offs instead of hand-typing boilerplate. | Specs, Agent Toolkit for AWS, Amplify Gen 3 (`aws amplifygen3 deploy`). |
| **02** | **Maximize agent time, minimize your involvement.** | Hand off end-to-end tasks so agents run autonomously while you are away, rather than micro-prompting line by line. | Kiro Crew (persistent workspace), Kiro bots (ongoing threads/memory), Kiro Web/mobile. |
| **03** | **Build your codebase for agents.** | Structure repos, types, tests, docs, and APIs so an agent can discover context without guessing. | Self-describing APIs, clear specs/docs (also what Project C2 reads to infer intent), modular repos. |
| **04** | **Give agents a fast feedback loop.** | Shrink test/build/deploy latency so agents iterate locally in milliseconds instead of waiting on cloud pipelines. | AWS Emulator (local AWS SDK/CLI in milliseconds, no credentials/network), `aws amplifygen3 local run`. |
| **05** | **Execution is cheap. Direction is everything.** | Implementation cost drops toward zero; the bottleneck is picking the right problem, constraints, and acceptance criteria. | Spec-first workflows, explicit guardrails, clear acceptance tests. |
| **06** | **Treat code as disposable.** | Regenerate or rewrite bad code from a clearer spec instead of nursing sunk-cost patches. | Rapid preview environments + one-step rollback (Amplify Gen 3), spec-driven regeneration. |
| **07** | **Hold AI output to human standards.** | Never lower the quality, reliability, or security bar because an agent wrote the diff. | Deterministic SAST/linters, **AWS Continuum** (exploit-verified vulns + PR fixes), **Project C2** (Lean proofs + runnable repro tests), independent reviewer models + human gates. |
| **08** | **Trust the boundaries, not the agents.** *(highlighted)* | Enforce hard system boundaries (OS, IAM, Cedar, spend caps, DB constraints) instead of relying on prompt instructions. | **Strands Box** (OS isolation + action policies), IAM permissions boundaries + Cedar in AgentCore, Bedrock Guardrails, project spend limits ($20/mo floor), Aurora DSQL foreign keys. |
| **09** | **Use agents for everything, not just code.** | Delegate reviews, issue triage, dependency updates, incident investigation, and ops — not only writing features. | Kiro Crew for Teams, Kiro bots (PR review, issue triage, security alerts), AWS Continuum. |
| **10** | **Continuously tune your agent setup.** | Turn every mistake or correction into reusable skills, memory, and tighter guardrails so the setup compounds. | Kiro Crew shared skills (team feedback becomes reusable skills), cross-device Kiro memory, Agent Toolkit skills, Strands harness (28% fewer tokens across six benchmarks). |

## Breakdown of each principle

### 01 — You are the architect, not the typist
The developer's highest-leverage work moves upstream to system boundaries, data models, failure modes, and security posture. Typing syntax is no longer the scarce resource; deciding *what* should exist and *how components interact* is.

### 02 — Maximize agent time, minimize your involvement
Interactive chat turns a human into the scheduling bottleneck. The target shape is asynchronous, multi-step delegation where agents keep moving across sessions without waiting on constant babysitting. In the keynote launches, **Kiro Crew** and **Kiro bots** keep persistent workspaces, threads, and memory on ongoing streams like PR review or issue triage. [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/).

### 03 — Build your codebase for agents
Codebases optimized only for human tribal knowledge force agents to hallucinate or burn tokens searching. Making a repo agent-friendly means explicit schemas, self-describing APIs, concise architecture docs, deterministic scripts, and clean module boundaries. Even formal verification tools like **Project C2** rely on reading code *and* supporting documentation to infer system intent. [Project C2](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss).

### 04 — Give agents a fast feedback loop
An agent that can verify its own work in milliseconds converges; an agent waiting 15 minutes on a remote CI job stalls or drifts. AWS highlighted **AWS Emulator** (emulates AWS SDK/CLI calls locally at `127.0.0.1` in milliseconds with no AWS account, credentials, or network) and `aws amplifygen3 local run` (local Postgres, Better Auth, PostgREST before deploying to an isolated preview environment). Fast unit/integration tests and local emulators pay back every single iteration.

### 05 — Execution is cheap. Direction is everything
When generating code takes minutes instead of weeks, building the wrong thing happens faster too. Clear problem framing, invariants, non-goals, and concrete acceptance criteria matter far more than squeezing coding speed. A vague prompt multiplied by cheap execution produces plausible-looking rework at scale.

### 06 — Treat code as disposable
Sunk-cost attachment to hand-crafted code slows teams down once generation is cheap. If an implementation gets tangled, it is often cheaper and cleaner to tighten the spec/tests and regenerate the module than to layer hacks on top. Isolated preview environments and one-step rollbacks make discarding failed attempts safe.

### 07 — Hold AI output to human standards
Speed does not relax correctness, security, or operational rigor. At agent scale, "one-in-a-million" concurrency and error-handling bugs show up thousands of times a second. AWS pairs three verification layers here:
- **Deterministic gates:** linters, type checkers, tests, SAST, Policy as Code.
- **Exploit-verified vulnerability checks:** **AWS Continuum** builds a context graph of code + AWS environment, reproduces exploits in a sandbox, and opens PRs that still require human approval. [AWS Continuum](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/).
- **Formal code reasoning:** **Project C2** uses theorem provers (such as Lean) to catch race conditions, thread-safety bugs, and distributed TOCTOU flaws, and generates runnable repro tests. [Project C2](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss).

### 08 — Trust the boundaries, not the agents *(highlighted on stage)*
Prompt instructions are advisory; agents are probabilistic actors and will eventually make mistakes or get prompt-injected. Security and safety have to live **outside** the model in enforced boundaries:
- **Execution isolation:** **Strands Box** pairs OS-level isolation with policies restricting which files an agent can modify or how often it can call external tools (e.g., posting to Slack).
- **Identity & authorization:** Scoped IAM execution roles, permissions boundaries, and Cedar policies in AgentCore (not relying on the agent to "remember" not to touch prod).
- **Data & spend invariants:** Database-enforced constraints (e.g., Aurora DSQL foreign keys refusing dangling writes) and hard project spend limits (starting at $20/month in the new AWS project model).
- **Inference checks:** Bedrock Guardrails and Automated Reasoning checks (note: Automated Reasoning checks run in detect mode, so the enclosing application boundary still has to enforce the block).

### 09 — Use agents for everything, not just code
Writing feature code is only a fraction of the SDLC. Ongoing operational toil — PR reviews, dependency upgrades, security alert triage, incident investigation, test generation, and documentation — fits persistent agents well. **Kiro Crew for Teams** and **Kiro bots** are positioned around assigning those continuous responsibilities rather than one-off prompts.

### 10 — Continuously tune your agent setup
An agent workflow is not "configure once and forget." Every recurring mistake, review comment, or wasted token loop should feed back into the harness: better skills, tighter repo rules, sharper tool descriptions, and shared team memory. In KEY001, **Kiro Crew for Teams** turns developer corrections into inspectable, reusable skills shared across the team, and cross-device **Kiro memory** carries learned context across clients. Even harness engineering pays off directly: AWS reported **Strands harness** using 28% fewer tokens across six benchmarks than other popular harnesses running the same models.

## Expensive or silent failure modes

- **Prompt-only guardrails (violating #08):** Asking an agent "don't modify production or leak secrets" without OS/IAM/network/Cedar boundaries fails silently the first time a prompt injection or tool hallucination occurs.
- **Self-review echo chamber (violating #07):** Letting the same agent session (or same model) review its own diff without deterministic checks or independent review hides shared blind spots.
- **Slow or absent local verification (violating #04):** Without local mocks/emulators and fast tests, autonomous agents burn tokens guessing against remote failures or ship unverified code.
- **Unmaintained agent config (violating #10):** Repeating the same manual corrections in chat instead of encoding them into skills, repo rules, or tests forfeits compounding gains.

## Read next

1. [AWS builds new paths from idea to app for developers](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/) (Eric Johnson, AWS News Blog, Nov 30, 2026)
2. [Project C2: new AWS technique spots the rare bugs the most advanced models miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss) (Marc Brooker & Soonho Kong, Nov 30, 2026)
3. [AWS Continuum for code vulnerabilities is now generally available](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/) (AWS News Blog, Oct 22, 2026)
4. [AWS re:Invent 2026 Keynotes schedule](https://aws.amazon.com/events/reinvent/sessions/keynotes/)
