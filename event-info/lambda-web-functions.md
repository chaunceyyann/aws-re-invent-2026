# AWS Lambda Web Functions — HTTP-native serverless hosting

**Type:** Launch note (not a re:Invent session)
**Event context:** AWS re:Invent 2026 research notebook (launched October 12, 2026; flagged by user on Friday, December 4, 2026, 10:50 AM Pacific)
**Announcement:** [Announcing AWS Lambda Web Functions — AWS News Blog](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/)

> Today, we’re announcing AWS Lambda Web Functions, a new form factor that lets you run standard HTTP web applications on Lambda without rewriting your code into an event handler. You can take a standard port-listening server built with Express, Hono, Fastify, Next.js, or any Node.js framework, deploy it with a single command, and Lambda automatically handles scaling, multi-region distribution, and active CPU billing. No adapters, no infrastructure to manage, and no framework lock-in.

**User note (Dec 4, 10:50 AM Pacific):** *"This is good. Could use it to host something."*
**Source status:** Notes from the official AWS News Blog announcement, AWS Lambda Developer Guide, quotas page, and pricing page.

## Mechanism & the three Lambda form factors

AWS Lambda now splits into three Firecracker-backed form factors, each built for a distinct programming model:

| Form factor | Programming model | Concurrency per env | Billing model | Best fit |
| --- | --- | --- | --- | --- |
| **Lambda Event Functions** *(classic Lambda)* | Event handler `(event, context)` | 1 request at a time | Wall-clock GB-seconds + requests | Async queues, S3/EventBridge triggers, background jobs |
| **Lambda Web Functions** *(new)* | Standard port-listening HTTP server (`process.env.AWS_LAMBDA_HTTP_ENDPOINT`) | **64 default (1–128)** concurrent requests | **Active CPU** + consumed memory + requests (no CPU billed during I/O wait) | Web apps, SSR (Next.js/Express/Hono/Fastify), API backends, webhooks, **streaming LLM endpoints** |
| **Lambda MicroVMs** | Customer-managed stateful sandbox | Isolated microVM | Per instance-second | Untrusted / user-generated code execution |

### How deployment & traffic work

- **Zero-adapter code:** Your Node.js server listens on `process.env.AWS_LAMBDA_HTTP_ENDPOINT` (`host:port`). Locally, run `AWS_LAMBDA_HTTP_ENDPOINT=127.0.0.1:3000 node index.js`.
- **Single-command deploy:** `aws lambda-web deploy --name my-web-app --code ./my-app` zips and uploads to a versioned S3 package, creates an immutable **revision**, attaches an HTTPS **endpoint** (`*.lambda-web.<region>.on.aws`), and goes live in under a minute.
- **Built-in multi-Region routing:** Pass `--regions us-east-1,eu-west-1,ap-northeast-1` to replicate across Regions behind one global latency-routed URL (`*.lambda-web.global.on.aws`, best-effort lowest latency).
- **Canary & instant rollback:** `aws lambda-web update-web-function-endpoint --revision-weights ...` splits traffic (e.g., 90/10) across immutable revisions with no extra load balancer or CodeDeploy config.
- **Private origin behind CloudFront:** Supports **CloudFront Origin Access Control (OAC)** directly on the Web Function endpoint so only your CloudFront distribution can invoke it (same private-origin pattern as S3).
- **VPC connectivity:** Supported at launch for reaching private DBs/services inside a VPC.

## Numbers, pricing & quotas

- **Launch Regions (5):** `us-east-1` (N. Virginia), `us-east-2` (Ohio), `us-west-2` (Oregon), `ap-northeast-1` (Tokyo), `eu-west-1` (Ireland).
- **Launch runtime:** **Node.js 24 (`nodejs24.x`) on Arm64 only**.

### Pricing (`us-east-1`, Graviton/Arm64, 1 ms granularity)

| Dimension | Rate (`us-east-1`) | Notes |
| --- | --- | --- |
| **Active CPU** | `$0.0000276944` / vCPU-second | Billed **only** while code actively uses CPU; waiting on DB, downstream API, or streaming LLM tokens is not billed for CPU. |
| **Memory** | `$0.0000036667` / GB-second | Billed on consumed memory for the entire lifetime of the warm execution environment (including time between requests). |
| **Requests** | `$0.30` / million requests | Standard across all invocations. |
| **Data transfer** | Standard AWS Data Transfer | Includes intra-Region data transfer charges between Lambda Web Functions and your Amazon VPC. |

- **AWS pricing examples (`us-east-1`):**
  - **SSR web app** (15M req/mo, 150 ms wall clock / 40 ms active CPU, ~500 MB RAM): **$25.78/mo**.
  - **I/O-heavy API backend** (10M req/mo, 200 ms wall clock / 50 ms active CPU, ~300 MB RAM): **$19.61/mo**.

### Quotas

| Resource | Default quota | Adjustable |
| --- | --- | --- |
| Endpoints per Web Function | 10 | No |
| Revisions per Web Function | 50 (auto-cleanup target) | No |
| Deployment package size | 512 MB (unzipped `.zip` in versioned S3) | No |
| vCPUs / Memory per execution environment | 2 vCPUs / 2 GB RAM | No |
| Concurrent requests per environment | 64 (configurable 1–128) | No |
| Request timeout (`timeoutSeconds`) | 30 s (configurable 3–900 s / 15 min) | No |
| Server initialization timeout | 10 s | No |
| `/tmp` storage / Env vars / Request headers | 512 MB / 32 KB / 128 KiB | No |
| File descriptors / Processes & threads | 1,024 / 1,024 | No |
| Account RPS (per Region) | 100,000 | Yes |
| Account Arm64 vCPUs (per Region) | 2,000 (= 1,000 concurrent envs) | Yes |

## What survives a stop, restart, new deployment, or delete

- **Between requests (warm env):** Process memory and `/tmp` survive while the environment is warm, and are **shared across up to 128 concurrent requests**—good for DB connection pools and read-only caches, unsafe for per-user mutable globals.
- **Scale-to-zero / idle shutdown:** Environments spin down when idle; all in-memory state and `/tmp` are wiped. Persist state in Aurora, DynamoDB, or S3.
- **New deployment / rollback:** Revisions are immutable pointers to versioned S3 `.zip` objects; rolling back an endpoint to an older revision works as long as that S3 object version still exists.
- **Delete:** Deleting a Web Function removes its endpoints and revisions; the S3 bucket objects remain unless cleaned up separately.

## Silent and expensive failure modes

1. **Node.js 24 on Arm64 only at launch:** You cannot deploy Python, Go, Java, or arbitrary Docker containers here yet. Also watch native npm modules that must compile for `linux/arm64`.
2. **Cross-request state leakage:** Unlike classic Lambda Event Functions (1 request per env), Web Functions multiplex up to 128 requests inside one Node.js event loop. Any module-level user context or non-concurrency-safe singleton will leak data between callers.
3. **Node.js memory leaks cost double:** Memory is billed continuously while an environment stays warm (~$9.50/GB-month if continuously warm), and hitting the 2 GB cap OOM-kills **all** 64–128 in-flight requests sharing that environment at once.
4. **10-second cold-start init ceiling:** Your HTTP server must finish startup and bind `AWS_LAMBDA_HTTP_ENDPOINT` within 10 seconds—heavy boot-time model loads or slow DB migrations at startup will fail initialization.
5. **VPC data transfer charges:** Connecting to a VPC incurs standard intra-Region data transfer charges between the Web Function and VPC resources.
6. **Stateless HTTP only:** Great for web UIs, APIs, webhooks, and 15-minute streaming LLM endpoints; not a replacement for always-on stateful daemons, cron workers, or Kubernetes controllers.

## Quick hosting choice: Lambda Web Functions vs. Amplify Gen 3 vs. ECS/EKS

- **Pick Lambda Web Functions** when you want to deploy a standard **Node.js** HTTP server (Express, Hono, Fastify, Next.js, or an AI streaming API) with active-CPU billing, instant multi-Region routing, CloudFront OAC, and zero container/ECS boilerplate.
- **Pick AWS Amplify Gen 3** when you want batteries-included hosting + auth + database + Git preview branches across 15+ frontend frameworks with a single managed workflow.
- **Pick ECS / Fargate or EKS** when you need non-Node runtimes (Python/Go/Rust), custom container images, >2 GB RAM / >2 vCPU per instance, or long-running stateful background processes.

## Read next

1. [Announcing AWS Lambda Web Functions — AWS News Blog](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/)
2. [Lambda Web Functions core concepts — AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-how-it-works.html)
3. [Lambda quotas (Web Functions section) — AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
4. [AWS Lambda Pricing (Web Functions examples)](https://aws.amazon.com/lambda/pricing/)
