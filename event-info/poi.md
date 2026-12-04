# Points of interest — research backlog

Running list of AWS re:Invent 2026 sessions and topics to research later (not full session notes).

## Thursday, December 3, 2026 — missed sessions to research

User note (Dec 3, 6:56 PM Pacific): did not attend these seven sessions; logged here to research the underlying architectures and topics later.

### Deep technical / production patterns (Level 300–400)

- **`IND403` — Build a Video Semantic Layer for AI Agents on AWS** *(Workshop, Level 400, 120 min, Thu Dec 3, 8:00 AM PT, Caesars Forum Forum 110; James Wu, Amit Kalawat)*
  - **Research topics:** Building a video semantic layer for agents (multimodal embeddings → hybrid search → knowledge/entity graph) on Amazon Bedrock and Bedrock AgentCore so agents can query, enrich, and reason over unstructured video rather than human-oriented transcripts/tags.
- **`HMC406` — How Amazon Robotics runs AWS Outposts across hundreds of fulfillment centers** *(Code talk, Level 400, 60 min, Thu Dec 3, 8:30 AM PT, MGM Grand Boulevard 159; Ian Cottingham, Gabe Gagliano)*
  - **Research topics:** Multi-tenant isolation on shared AWS Outposts, resource quotas across competing workloads, team onboarding model, Outposts ↔ parent AWS Region failover patterns, HA through hardware/network failures, and early degradation monitoring.
- **`AIM367` — Innovating with agentic AI inside Amazon, powered by AgentCore** *(Breakout, Level 300, 60 min, Thu Dec 3, 1:00 PM PT, Venetian Ballroom F Red Theater; Mihir Patel, Amanda Lester, Yash Parikh)*
  - **Research topics:** How Amazon runs thousands of internal agents on Bedrock AgentCore — eliminating custom orchestration code, failure modes at scale, and design patterns separating demo agents from production agents.
- **`COM313` — Agentic commerce in production: multi-agent orchestration on AgentCore** *(Breakout, Level 300, 60 min, Thu Dec 3, 4:00 PM PT, MGM Grand Grand 117; Ricardo Ceci, Matias Kreder)*
  - **Research topics:** Multi-agent orchestration on Bedrock AgentCore + Strands Agents (orchestrator + regulated wellness advisor + checkout commerce agent for Shopify): orchestration topology (HTTP orchestrator + A2A specialist runtimes), intent routing & handoffs, shared vs. isolated memory, per-agent action boundaries & guardrails, and latency/token-cost multiplication.

### Partner / ecosystem patterns (Level 100–200, sponsored lightning talks)

- **`AIM268-S` — Setting up the Right AI Architecture: Bringing Together Agents, Teams, and Context (sponsored by Notion)** *(Lightning talk, Level 200, 20 min, Thu Dec 3, 12:30 PM PT, Venetian Expo Global Impact Theater; Ian McClanan)*
  - **Research topics:** Four recurring enterprise AI architecture patterns connecting agents, knowledge/context sources, and team workflows, plus common integration pitfalls.
- **`AIM291-S` — Architecting Intelligent Omni-Channel Communication Workflows with Twilio + AWS (sponsored by Twilio)** *(Lightning talk, Level 200, 20 min, Thu Dec 3, 2:00 PM PT, Venetian Expo Builder Theater; Sudheer Chekka, Safdar Jaffari)*
  - **Research topics:** Twilio Agent Connect + Amazon Bedrock integration patterns for low-latency, context-aware omni-channel engagement AI (voice/SMS/chat) and operational scaling playbook.
- **`BIZ110-S` — Uncover the Opportunity. Build the AI Agent. Scale It Live. (sponsored by NiCE)** *(Lightning talk, Level 100, 20 min, Thu Dec 3, 11:00 AM PT, Venetian Expo Global Impact Theater; George Downey IV)*
  - **Research topics:** Using CX data + Agentic Analytics to spot automation candidates, then turning recommendations into live agents with NiCE, AWS Quick Business, Amazon Bedrock, and Amazon Lex.

## Fresh AWS updates (Nov–Dec 2026) that change how to build these

- **Video semantic layer (`IND403`):**
  - **Amazon S3 Vectors hybrid search (Nov 16) + 40 KB filterable metadata (Nov 20):** Single `QueryVectors` call now combines vector similarity + BM25 full-text search via Reciprocal Rank Fusion (~100 ms frequent / subsecond infrequent, up to 90% lower cost than standalone vector DBs), and filterable metadata jumped from 2 KB → **40 KB per vector** (timestamps, entities, permissions). [Hybrid search](https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search/), [40 KB metadata](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-vectors-raises-filterable-metadata-40kb-per-vector/).
  - **Amazon S3 Files & EFS outside-VPC mount (Nov 29):** AgentCore Runtime microVMs and Lambda can mount S3 Files directly in the same Region without VPC config (off by default, IAM-gated, no extra charge) for shared media/artifact handoffs. [S3 Files What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/).
- **Production & multi-agent AgentCore (`AIM367`, `COM313`):**
  - **Strands Box on AgentCore Runtime (Dec 1):** Per-session microVM + OS/Dogwood policy sandbox (`box.toml`, `policy.dw`) checking every file, command, HTTP, and MCP call locally and in prod, with credentials injected by AgentCore Gateway/Identity. [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/).
  - **Per-agent/session cost visibility (Preview) + 10× cheaper evaluations (Dec 1):** AgentCore Observability breaks down estimated cost by session, trace, and span (inference, compute, memory, gateway, tools) with CloudWatch alarms + AWS Agent Registry fleet rollups (`us-west-2`, `us-east-1`, `us-east-2`); built-in AgentCore Evaluations dropped **10×** (custom **3×**). [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/).
  - **Third-party guardrails in AgentCore Policy (GA, Dec 1):** Bring existing licenses (Lakera Guard, Netskope, Rubrik, SentinelOne, Zscaler; CrowdStrike coming) enforced outside agent code alongside Bedrock Guardrails / AWS Greenlight. [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/).
  - **AWS WAF AI Security Managed Rule Group (Dec 1):** Blocks malformed **MCP and A2A** messages and checks for prompt injection/jailbreaks/PII via Bedrock Guardrails — directly guards multi-agent A2A endpoints. [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/).
  - **AgentCore Harness Strands defaults, lifecycle hooks (Nov 19) & 1-click connectors (Preview, Nov 29):** Auto prompt caching, proactive context summarization, deterministic Lambda/SNS lifecycle hooks before consequential actions (e.g., refunds/checkout), plus admin-approved connectors (GitHub, Atlassian, Stripe, PagerDuty, Linear, Zapier, public MCP) without custom Gateway plumbing. [Harness blog](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-adds-strands-harness-defaults-built-in-tools-and-lifecycle-hooks/), [Connectors What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/).
- **Enterprise AI architecture & context (`AIM268-S`):**
  - **AWS Context (GA, Dec 1):** Live, IAM-inheriting organization context graph queried over MCP (free creation/storage for supported AWS data services); corrections made by one agent/expert propagate to others. Also pair with **Aurora PostgreSQL database branching & data groups** (1,000+ isolated tenant groups/cluster) and **Athena powered by DuckDB** (2× faster, up to 50% cheaper). [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/).
- **CX, Quick Business & omni-channel agents (`BIZ110-S`, `AIM291-S`):**
  - **Amazon Quick → `AWS Quick` (Nov 9) + Proactive capabilities (Preview, Nov 30):** Rebranded enterprise AI workspace (HIPAA, FedRAMP, SOC 2, ISO 27001); now watches changes across email, meetings, chat, docs, and dashboards to draft prioritized follow-ups requiring human approval. [Rename](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick/), [Proactive preview](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-proactive-capabilities/).
  - **Amazon Ergo (GA, Dec 1):** 400+ output tok/s at `$1/M input, $0.03/M cached, $3/M output` (2,200 tok/s Turbo preview) directly lowers multi-agent and real-time voice/chat latency & cost. [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/).
- **Outposts operations (`HMC406`):**
  - **AWS Transform direct migration to AWS Outposts (Nov 17):** Continuous block-level replication straight from on-prem, another Outpost, or another AZ/Region into Outpost subnets without detouring through the parent Region; keeps snapshots local when S3 on Outposts is present. [What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-outposts-migration/).

