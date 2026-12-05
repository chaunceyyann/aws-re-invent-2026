# AIM335 — Build Provable Zero-Trust Agents with Automated Reasoning checks

**Level:** 300 – Advanced
**Type:** Workshop. Laptop required. 120 minutes. The app marks it Repeat.
**Topic:** Artificial Intelligence
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Monday, November 30, 2026, 12:30 PM Pacific
**Where:** MGM Grand, Level 3, Premier 313
**Speakers:** Harshit Passi, Nafi Diallo

From the app at 12:31 PM Pacific: seats are full, and walk-up seating is possible. The catalog also lists AIM335-R1 at 3:30 PM Pacific, Wynn/Encore, Level 1, Encore Ballroom 1.

> Neurosymbolic AI pairs the language understanding of LLMs with the mathematical rigor of automated reasoning, enabling agent decisions that are provably correct, not just statistically likely. In this hands-on workshop, you'll take real-world business rules (e.g. insurance eligibility or financial compliance) and formalize them into Automated Reasoning policies that agents invoke at decision time. Starting from natural-language documents, you'll translate requirements into verifiable logic, then integrate your policies with agents built on Amazon Bedrock AgentCore, validating outputs at inference time. Leave able to build Automated Reasoning policies that guarantee correctness, where every decision is logically grounded, traceable, and auditable.

The recording is not published. These notes are the public Automated Reasoning checks model the abstract describes.

## Two jobs

The model writes a response. Automated Reasoning checks decide whether that response follows a policy you already compiled.

The check does not author the decision and it does not block it. A guardrail with an Automated Reasoning policy runs in detect mode. It returns findings. Your application serves the response, rewrites it, asks for the missing fact, or refuses to let the agent act. [Automated Reasoning checks](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html).

The abstract's integration point is an agent on AgentCore, at inference, before the decision. The published path is a Bedrock guardrail on a finished response: `Converse`, `InvokeModel`, or a separate `ApplyGuardrail` call. A centrally enforced guardrail does not carry an Automated Reasoning policy. [Model inference](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture-generative-ai/model-inference.html).

## What you keep

A source document goes in. A build workflow extracts variables, types, and rules, and writes a fidelity report that ties each rule back to the document. You edit the working draft. A numbered version is immutable. The guardrail points at a version. Editing the draft does not change a check that is already attached.

At runtime the service translates the prompt and the response into premises and claims, then a prover runs. The finding for that request is the audit record. It is not stored for you. `supportingRules` and `claimsTrueScenario` are the proof, and they last only if the application writes them down. The published pages do not give a retention period for a policy version.

## Proof and testing

Prompted from the session, about 12:42 PM Pacific: how proof and testing work for Automated Reasoning.

### Where the proof starts and stops

Every check has two steps, and only the second one is mathematical proof.

1. **Translate (probabilistic).** Multiple foundation models independently turn the prompt (`premises`) and response (`claims`) into formal logic over the policy's variables (`BOOL`, `INT`, `NUMBER`, or custom enums). Agreement across those models sets the `confidence` score (0.0 to 1.0).
2. **Validate (deterministic).** An SMT solver checks the translated logic against the policy's SMT-LIB rules (`=>`, `and`, `or`, `not`, `=`, `<`, `>`, `<=`, `>=`). If the translation is right, the solver's verdict is mathematically sound.

The proof artifact is inside the finding:

- `VALID` proves the claims follow from the premises and policy with no counterexample; it returns `supportingRules` (rule IDs and policy version ARN) and `claimsTrueScenario`.
- `INVALID` returns `contradictingRules` showing which rules the claims violate.
- `SATISFIABLE` returns both `claimsTrueScenario` and `claimsFalseScenario`; the difference between them is the unstated condition.

Two things sit outside that proof. First, anything not captured by a policy variable lands in `untranslatedPremises` or `untranslatedClaims` and is not proved. Second, the solver proves against the compiled rules, not the raw PDF. Grounding rules back to the source document is the **fidelity report**, generated automatically at build time with `coverage` and `accuracy` scores (0.0 to 1.0) and line-numbered atomic statements tied to each rule and variable. [Concepts](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-reasoning-checks-concepts.html).

### Two layers of testing

Because translation and proving fail in different ways, testing splits into two steps, run in this order. [Test an Automated Reasoning policy](https://docs.aws.amazon.com/bedrock/latest/userguide/test-automated-reasoning-policy.html).

| Test type | What it tests | How it runs |
| --- | --- | --- |
| Generated scenarios | Rule correctness, with no English translation in the loop. | `StartAutomatedReasoningPolicyBuildWorkflow` (`GENERATE_POLICY_SCENARIOS`), then `GetAutomatedReasoningPolicyNextScenario`. Surfaces logically possible variable assignments, most likely-to-be-wrong first (console can toggle **Show SMT-LIB**). |
| QnA tests | End-to-end natural-language translation plus rule validation. | `CreateAutomatedReasoningPolicyTestCase` with optional `queryContent`, required `guardContent`, `expectedAggregatedFindingsResult`, and optional `confidenceThreshold`. |

For generated scenarios, an SME marks realistic assignments thumbs up (saved as a `SATISFIABLE` test) or thumbs down with natural-language feedback explaining why the assignment should be impossible. Applying those annotations runs a build workflow that proposes rule changes for review.

Once rules pass scenario review, add QnA tests covering valid, invalid, and boundary phrasings (for example, checking that "2 years" maps to `tenureMonths = 24`). Execute one or all tests against a build workflow with `StartAutomatedReasoningPolicyTestWorkflow` and read findings via `GetAutomatedReasoningPolicyTestResult` or `ListAutomatedReasoningPolicyTestResults`. A test passes when the expected result matches the aggregated (worst-severity) actual result. Hard cap: 100 tests per policy.

When a test fails, check `translation` first. Wrong variable values or `TRANSLATION_AMBIGUOUS` mean the variable descriptions need units, synonyms, or boundary rules. Edit policy rules only after confirming the translation is right. [Troubleshoot a policy](https://docs.aws.amazon.com/bedrock/latest/userguide/address-failed-automated-reasoning-tests.html).

## What a result means

Translation uses more than one foundation model. The confidence score is how many of those translations agreed. You set a threshold from 0.0 to 1.0. A translation at or above the threshold becomes a definitive finding. Disagreement below the threshold is also returned as `TRANSLATION_AMBIGUOUS`. A confidence of 1.0 means the models agreed. The published pages say to start from the default threshold and do not give that default as a number.

The aggregated result is the worst finding. Worst to best: `TRANSLATION_AMBIGUOUS`, `IMPOSSIBLE`, `INVALID`, `SATISFIABLE`, `VALID`. [Concepts](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-reasoning-checks-concepts.html).

| Result | What it says | What you do |
| --- | --- | --- |
| `VALID` | The claims follow from the premises and the rules. | Serve it. Log `supportingRules` and `claimsTrueScenario`. Read `untranslatedPremises` and `untranslatedClaims`. |
| `INVALID` | The claims contradict a rule. | Do not serve it. The finding names `contradictingRules`. |
| `SATISFIABLE` | The claims are true in one assignment and false in another. | The two scenarios are the missing condition. Ask for it, or add it and check again. |
| `IMPOSSIBLE` | The premises contradict each other, or the policy contradicts itself. | If the input is consistent, the conflict is in the rules. |
| `TRANSLATION_AMBIGUOUS` | The models disagreed. Up to two interpretations. | Fix the variable descriptions before you lower the threshold. |
| `TOO_COMPLEX` | The prover stopped. No rules and no scenario. | Shorten the input, split the policy, or drop non-linear arithmetic. |
| `NO_TRANSLATIONS` | Some of the input mapped to no variable. | Add the variable, or keep that text away from this policy. |

`VALID` covers the variables the translation captured. A sentence outside those variables is not proved. The homework example in the docs can come back valid when the policy has no variable for a fake doctor's note. The note shows up as an untranslated premise. Treat that as unproved.

## Limits that do not move

These are per account per supported Region, and the quota page marks them not adjustable. [Bedrock quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock.html).

| | Ceiling |
| --- | --- |
| Policies | 100 |
| Rules in one policy | 500 |
| Variables in one policy | 200 |
| Types in one policy | 50 |
| Values on one type | 50 |
| Annotations | 10 |
| Tests on one policy | 100 |
| Versions of one policy | 1,000 |
| Policies on one guardrail | 2 |
| Source document | 5 MB, 50,000 characters, 122,880 tokens |
| Policy builds at once, per policy | 2 |
| Policy builds at once, per account | 5 |

A document over the character limit is split, then merged into the policy. Images and tables count against the character budget. One policy should be one domain. More variables means a slower check. The pages do not give the added latency as a number.

The check is generally available in N. Virginia, Ohio, Oregon, Ireland, Paris, Frankfurt, and Sydney. English (US) only. Creating a policy, testing it, and validating a response can run in another Region inside the same geography: a US request stays in the US, an EU request stays in the EU, and Sydney stays in Australia. You do not pick the Region.

## Where the proof fails

The check validates the text you send. Encoded or obfuscated text, even a fragment, can cause the whole submission to be skipped. It does not detect prompt injection, and it does not decide that a response is off topic. Content filters and topic policies are the other layers.

It does not run on a stream. The response has to be complete before the prover sees it. An agent that calls a tool on the first tokens has already acted.

Every validation request is billed, including `TRANSLATION_AMBIGUOUS` and `INVALID`. The price page has the rate. These notes do not copy it.

Lowering the confidence threshold turns a disagreement into `VALID` or `INVALID`. The docs call that the wrong fix. The translation is the usual bug. The prover is usually right about the logic it was given. Change the variable description before you change the rule. [Troubleshoot a policy](https://docs.aws.amazon.com/bedrock/latest/userguide/address-failed-automated-reasoning-tests.html).

## How this maps to code review

Follow-up, about 8:40 PM Pacific: if Automated Reasoning checks fit an underwriting ruleset, what does automated reasoning look like for code review.

Bedrock Automated Reasoning checks are **not** built to review source code directly. They only model typed variables (`BOOL`, `INT`, `NUMBER`, enums) extracted from English prose; the docs explicitly warn against using them for raw string inspection or character-level checks that deterministic code handles better. [Concepts](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-reasoning-checks-concepts.html).

In a software delivery pipeline, the work splits into three distinct layers:

| Review job | Tooling shape | Why |
| --- | --- | --- |
| Syntax, style, secrets, known vulnerability patterns | Linters, SAST, compiler/type checks, Bedrock Guardrails code modality | Deterministic rules or pattern/safety filters over raw code tokens. |
| Change-management / merge-policy decisions (natural-language PR review or release compliance Q&A) | Bedrock Automated Reasoning checks (or OPA/Cedar when inputs are already structured JSON) | Same shape as underwriting: typed facts (`touchesProdIAM`, `securityApproved`, `changeFreezeActive`) checked against compliance rules. |
| Deep correctness, concurrency, and distributed-systems bugs | **Project C2** (announced November 30, 2026, limited customer access) | Pairs AI agents with formal theorem provers (such as Lean) to prove code implementation matches inferred intent across all event orderings. |

On November 30, 2026, AWS announced **Project Code Confidence (Project C2)** for automated code reasoning. Instead of matching prose against a static business ruleset, Project C2 reads code and docs to model system intent, attempts to build a formal proof (e.g., in Lean) that the implementation matches intent across all interleavings, loops to refine intent vs. real bugs on mismatches, generates a runnable reproduction test in the real codebase to verify each bug, rates severity, and can propose and prove a fix. AWS reported finding 800+ bugs across 22 open-source projects (including Linux `fsync` retry data-loss bugs, Raft lease-revocation TOCTOU bugs, and Rust thread-safety bugs) and applies it internally to Aurora, DynamoDB, and EBS. Full launch note: [Project C2](./project-c2-automated-code-reasoning.md). [About Amazon](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss).

## Read next

1. [What Automated Reasoning checks do](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html)
2. [Findings, confidence, and the result types](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-reasoning-checks-concepts.html)
3. [Test an Automated Reasoning policy](https://docs.aws.amazon.com/bedrock/latest/userguide/test-automated-reasoning-policy.html)
4. [When a test result is the wrong one](https://docs.aws.amazon.com/bedrock/latest/userguide/address-failed-automated-reasoning-tests.html)
5. [Quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock.html)
6. [Why a central guardrail cannot hold this policy](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture-generative-ai/model-inference.html)
7. [Project C2: AWS automated code reasoning announcement (Nov 30, 2026)](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)
