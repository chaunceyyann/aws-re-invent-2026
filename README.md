# AWS re:Invent 2026

Notes from AWS re:Invent 2026 (November 30 – December 4, Las Vegas). Each session note has the recording, a short summary, the transcript, and photos of the slides set next to the part of the talk they came from.

## Sessions

### November 30

- [Advanced Prompt Optimization on Bedrock](<./sesh/Advanced Prompt Optimization on Bedrock/Advanced Prompt Optimization on Bedrock.md>). Chalk talk on Bedrock Advanced Prompt Optimization: scoring a prompt, rewriting it, and comparing up to five models on your own data.
- [EC2 Mac Architecture and Management](<./sesh/EC2 Mac Architecture and Management/EC2 Mac Architecture and Management.md>). Bare-metal Mac hosts, Nitro, image building, SIP and scrubbing, and running a fleet.
- [Building Provably Zero Trust Agents](<./sesh/Building Provably Zero Trust Agents/Building Provably Zero Trust Agents.md>). Workshop on neurosymbolic checks and Dogwood policies for an insurance underwriting agent.
- [Agentic Architecture and Security](<./sesh/Agentic Architecture and Security/Agentic Architecture and Security.md>). One microVM per customer, JumpCloud identity, and AgentCore gateway and policies.

### December 4

- [AWS Supercomputing Pods and HPC Solutions](<./sesh/AWS Supercomputing Pods and HPC Solutions/AWS Supercomputing Pods and HPC Solutions.md>). Dense pods for scientific intelligence and HPC, FSx for Lustre, Slurm, and a hybrid path into GovCloud.
- [Introduction to Network Security Manager](<./sesh/Introduction to Network Security Manager/Introduction to Network Security Manager.md>). The Firewall Manager successor: rules, scopes, deployments, templates, and policy merge, demoed on WAF.
- [Post-Quantum Cryptography Migration Guide](<./sesh/Post-Quantum Cryptography Migration Guide/Post-Quantum Cryptography Migration Guide.md>). A migration framework, crypto agility, and DXC's Crypto Resilience system on AWS.

### From the catalog

- [AIM335 — Build Provable Zero-Trust Agents with Automated Reasoning checks](./event-info/AIM335-zero-trust-agents.md). Level 300 workshop. Monday, November 30, 12:30 PM Pacific, MGM Grand, Level 3, Premier 313. Study notes from the public Automated Reasoning checks docs the abstract describes.
- [AIM452 — Build long-running agents that persist for days on AgentCore](./event-info/AIM452-long-running-agents.md). Level 400 chalk talk. Thursday, December 3, 2:30 PM Pacific, MGM Grand, Boulevard 167. Study notes from the public AgentCore docs the session abstract describes. The talk itself is not published yet.
- [BIZ403 — Agentic Memory: Build AI Agents That Learn from Every Interaction](./event-info/BIZ403-agentic-memory.md). Level 400 chalk talk. Monday, November 30, 8:30 AM Pacific, Caesars Palace, Neopolitan I. Study notes from the public Connect Customer and Bedrock docs the abstract names. The talk itself is not published yet.
- [CMP403 — Automating macOS at scale: AMI build, TCC, and provisioning on EC2 Mac](./event-info/CMP403-macos-image-builder.md). Level 400 chalk talk. Monday, November 30, 10:00 AM Pacific, MGM Grand, Level 3, Room 350. Image Builder scaling limits, EC2 Mac 24-hour minimum billing and fast-scrub throughput, multi-account AZ spread, and no-NAT VPC endpoints.
- [KEY001 — Developer Keynote: 10 principles for building with agents](./event-info/KEY001-developer-keynote-10-principles.md). Monday, November 30, 7:30 PM Pacific, The Venetian, Ballroom E. The 10 agentic engineering principles from the keynote slide, mapped to the November 30 AWS launches (Strands Box, AWS Emulator, Kiro Crew for Teams, Project C2, AWS Continuum, Amplify Gen 3).
- [KEY002 — CEO Keynote: Trust in Depth](./event-info/KEY002-ceo-keynote-trust-in-depth.md). Tuesday, December 1, 8:30 AM Pacific, The Venetian, Ballroom E (Matt Garman). Four-layer agent trust framework (`Scope`, `Know`, `Bound`, `Observe`), top four launches (AWS Context, Amazon Ergo, AWS Greenlight, AWS Continuum), and AI-vs-human watermarking gap notes.
- [SEC204 — Post-quantum readiness at scale with AWS and DXC Technology](./event-info/SEC204-post-quantum-readiness.md). Level 200 breakout. Friday, December 4, 11:30 AM Pacific, Wynn/Encore, Blue Theater. AWS PQC primitives (KMS ML-KEM/ML-DSA, Private CA ML-DSA, ALB CNSA 2.0 policies), CA/B Forum 200→100→47-day cert lifetimes, and NIST IR 8547 vs. CNSA 2.0 timelines.
- [SEC408 — Build a container pipeline that blocks tampered images at the gate](./event-info/SEC408-container-signing-pipeline.md). Level 400 builders' session. Wednesday, December 2, 8:30 AM Pacific, Wynn/Encore. ECR managed signing, AWS Signer + Notation (`COSE_Sign1`), Amazon Inspector SBOMs, and Kyverno admission control on EKS.

## Launches

- [AWS Lambda Web Functions — HTTP-native serverless hosting](./event-info/lambda-web-functions.md). Node.js 24 Arm64 HTTP servers on Lambda with 1–128 concurrent requests/env, active CPU billing, built-in multi-Region routing, and CloudFront OAC.
- [Project C2 (Project Code Confidence) — Automated code reasoning](./event-info/project-c2-automated-code-reasoning.md). Announced Monday, November 30, 2026 (`KEY001` Developer Keynote). Gated preview pairing AI agents with formal theorem provers (such as Lean) to find concurrency, thread-safety, and error-path bugs and generate runnable repro tests.

## Points of interest

- [Research backlog (`event-info/poi.md`)](./event-info/poi.md) — missed sessions and topics queued for later research, plus Nov–Dec 2026 AWS launch updates mapped to each topic.

## Rules

How this notebook is researched and filed: [.cursor/rules/reinvent-notes.mdc](./.cursor/rules/reinvent-notes.mdc). The AIM452 note is the style reference.

## Links

- [Event catalog](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog)
- [Registration](https://registration.awsevents.com/flow/awsevents/reinvent2026/reg)
- Last year: [aws-re-invent-2025](https://github.com/chaunceyyann/aws-re-invent-2025)
