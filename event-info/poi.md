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
