# SEC408 — Build a container pipeline that blocks tampered images at the gate

**Level:** 400 – Expert | Builders' session (60 minutes)
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Wednesday, December 2, 2026, 8:30 AM – 9:30 AM Pacific
**Where:** Wynn/Encore | Upper Convention Promenade | Cristal 2 | Content | Builders' Session 1
**Speakers:** Michael Tschannen, Desiree Brunner, Jann Wild, Andrea Rossi, Andre Baumeier
**Topic / Areas:** Security & Identity | Application Security, DevSecOps

> What if you want to prove cryptographically that every container in your environment is untampered and fully inventoried? In this builders' session, you build exactly that. Dive deep into the AWS Signer cryptographic model: KMS-backed keys, ECDSA P-256, COSE_Sign1 envelopes, and notation trust policies. Implement ECR managed signing, generate SBOMs with Amazon Inspector, slim images to reduce attack surface, and enforce admission on EKS with Kyverno. Then stress test it with attack simulations against the pipeline you just built.

**Source status:** The session lab/slides are not published yet; the user noted they likely will not attend in person because seats were full, but flagged the pipeline architecture as important for their work. These notes capture the public AWS services, limits, and attack-simulation failure modes the abstract describes.

## End-to-end mechanism (build → sign → inventory → gate)

| Stage | AWS / CNCF mechanism | Job it does | Key config / numbers |
| --- | --- | --- | --- |
| **1. Slim the image** | Multi-stage builds / distroless or minimal base images (e.g., AL2023 minimal) | Strips shells, package managers, and unused libraries before signing so fewer CVEs ever reach ECR. | Fewer packages = smaller SBOM and smaller attack surface. |
| **2. Generate SBOM & scan** | **Amazon Inspector SBOM Generator** (`inspector-sbomgen`) + Inspector Scan API (and **Security Hub SBOM inventory**, Nov 2026) | Extracts installed OS/language packages (and compiled Go/Rust binaries) into a **CycloneDX** (or SPDX export) SBOM in CI/CD before push, and surfaces org-wide package inventory across ECR, EC2, and Lambda in Security Hub at no extra cost where Inspector is enabled. | Runs inline in CI/CD via `inspector-sbomgen` + Inspector Scan API; org-wide export to S3 in CycloneDX or SPDX. |
| **3. Sign on push** | **Amazon ECR managed signing** + **AWS Signer** (`Notation-OCI-SHA384-ECDSA`) | Automatically signs every matching container image as it is pushed to ECR using AWS Signer (no client-side `notation` CLI required in CI) and stores the detached **Notation / COSE (`COSE_Sign1`)** signature alongside the image in ECR. | Up to **10 signing rules per ECR registry** (filtered by repository name). Signing profile max validity: **135 months** (11 yr 3 mo; shorten to force periodic rebuilds). |
| **4. Trust policy & verification** | **Notation `TrustStore` + `TrustPolicy`** | Defines which AWS Signer root CA and which specific Signing Profile ARN(s) are allowed to vouch for images (`signatureVerification.level: strict`). | Pins exact `arn:aws:signer:<region>:<account>:/signing-profiles/<name>` — trusting the root CA alone is not enough. |
| **5. Gate at admission** | **Kyverno** (+ `kyverno-notation-aws` plugin) on **Amazon EKS** *(or ECS service lifecycle hooks + Lambda for ECS)* | Intercepts every Pod creation request in EKS, verifies the image's Notation signature and revocation status against AWS Signer, and rejects unsigned, expired, revoked, or tampered images before scheduling. | `validationFailureAction: Enforce`, `required: true`, `mutateDigest: true`, `verifyDigest: true`. |

## Cryptographic model & key ownership

- **AWS Signer for container images:** AWS Signer manages the asymmetric signing key material (HSM/KMS-backed inside Signer) and X.509 certificate lifecycle (generation, storage, rotation) for the `Notation-OCI-SHA384-ECDSA` platform. Every signing operation is logged in **CloudTrail**.
- **Signature envelope (`COSE_Sign1`):** Notation signs the **OCI manifest digest** (`sha256:...`), never the mutable tag, wrapping the payload in a detached binary **CBOR Object Signing and Encryption (`COSE_Sign1`)** envelope (or JWS) stored in ECR as an OCI artifact referencing the image digest. *(Note: the abstract also calls out `ECDSA P-256` alongside AWS Signer's KMS-backed model; AWS Signer's standard managed container platform ID is `Notation-OCI-SHA384-ECDSA`, while custom KMS asymmetric signing uses `ECC_NIST_P256` / `secp256r1`.)*
- **Signing authority & IAM:** ECR managed signing executes **using the IAM credentials of the principal that pushes the image** (`signer:SignPayload` on the target signing profile + ECR upload actions). That means IAM—not just ECR—controls *who* is allowed to produce a valid signature.
- **Account & Region boundaries:**
  - **Cross-account signing is supported:** A central Security/Platform account can own the AWS Signer signing profile while workload CI/CD pipelines in spoke accounts push to ECR and sign against it.
  - **Cross-Region signing is NOT supported:** The AWS Signer signing profile must live in the **same Region** as the ECR registry.
  - **Signatures cannot be signed:** ECR managed signing only signs container images, not signature artifacts.

## What survives a stop, restart, new cluster, or delete

- **Pod restart / node replacement:** Kyverno re-checks every newly admitted Pod; because the signature lives in ECR next to the image digest, replacements pass seamlessly as long as the signature hasn't expired or been revoked.
- **Image tag overwrite (`:latest`):** The signature is bound to the **image digest**, not the tag. Overwriting a tag with an unsigned or differently signed image breaks verification at the next Pod admission—provided Kyverno resolves and mutates tags to immutable digests (`mutateDigest: true`).
- **Signing profile revocation / expiry:** Revoking a signing profile version or individual signing job in AWS Signer blocks *new* Pod admissions immediately (on the next revocation check via `signer:GetRevocationStatus` and `signer:GetSigningProfile`). **Already-running Pods are not automatically killed** — admission controllers only gate Pod creation/updates unless paired with background policy reporting/eviction.
- **Deleting the ECR image:** Deleting an image removes its associated signature reference; previously exported Inspector SBOMs survive only if archived (e.g., to S3 or stored as signed OCI artifacts via ORAS).

## Silent and expensive failure modes (what the attack simulations test)

1. **"Managed signing" does not mean "managed verification on EKS."** ECR managed signing is automatic on push, **but EKS does not enforce verification by default**. You must deploy, run in HA, upgrade, and monitor Kyverno (plus the AWS Signer verifier service) yourself. If Kyverno's admission webhook is down with `failurePolicy: Ignore`, tampered images pass straight through silently.
2. **Over-broad `signer:SignPayload` turns any pusher into a trusted signer.** Because ECR managed signing uses the pushing principal's IAM permissions, giving developers or unhardened runners `signer:SignPayload` on your production signing profile lets anyone push and auto-sign a poisoned image. Restrict `signer:SignPayload` strictly to the hardened CI/CD build role, and split ECR signing rules by repository prefix (up to 10 rules per registry).
3. **Tag-to-digest TOCTOU bypass.** If deployments reference mutable tags (`app:prod`) and Kyverno does not mutate the spec to `@sha256:...` (`mutateDigest: true`), a tag swap between admission check and kubelet pull can run an unverified image.
4. **Trusting the AWS Signer root CA without pinning `trustedIdentities`.** A Notation `TrustPolicy` must pin your exact Signing Profile ARN(s) (`arn:aws:signer:<region>:<account>:/signing-profiles/<name>`). Otherwise an image signed by *another* profile (even a dev profile or another AWS account) can pass CA verification.
5. **Private VPC / no-NAT revocation failure (fails closed).** Signature verification calls `signer:GetRevocationStatus` and `signer:GetSigningProfile` and **fails closed** on network or IAM errors. In private EKS clusters without NAT gateways, ensure the Kyverno/verifier pods have both the IAM permissions and private connectivity (VPC endpoint / egress path) to AWS Signer and ECR, or legitimate deployments will halt.
6. **Runtime drift vs. admission-only checks.** Kyverno gates new Pods, not live containers. If a signing profile is revoked after a compromise, you still need a rollout restart or background policy alert to evict already-running Pods.

## How this connects to our SRE pipeline & earlier notes

- **Pairs with Argo CD GitOps:** CI builds → `inspector-sbomgen` scans and fails on critical CVEs → CI pushes to ECR (ECR managed signing attaches the Notation signature automatically) → CI updates the GitOps repo with the image **digest** → Argo CD syncs to EKS → Kyverno verifies the AWS Signer signature at admission before any Pod starts.
- **Complements AWS Continuum (KEY002):** Continuum for software supply chain blocks malicious packages *during* CI/CD dependency installs; SEC408 cryptographically proves *at the EKS gate* that only images built and signed by that hardened pipeline can ever run.
- **Note for non-EKS workloads:** For ECS, replace Kyverno with an **Amazon ECS service lifecycle hook (`PRE_SCALE_UP`) + Lambda** calling Notation verification (`BLOCK_ON_FAILURE` vs `LOG_ON_FAILURE`).

## Read next

1. [Amazon ECR managed signing — Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/managed-signing.html)
2. [Streamline container image signatures with Amazon ECR managed signing — AWS Containers Blog](https://aws.amazon.com/blogs/containers/streamline-container-image-signatures-with-amazon-ecr-managed-signing/)
3. [Announcing Container Image Signing with AWS Signer and Amazon EKS (Kyverno + Notation setup) — AWS Containers Blog](https://aws.amazon.com/blogs/containers/announcing-container-image-signing-with-aws-signer-and-amazon-eks/)
4. [Create a Signer signing profile (`Notation-OCI-SHA384-ECDSA`) — AWS Signer Developer Guide](https://docs.aws.amazon.com/signer/latest/developerguide/signing-profiles.html)
5. [Amazon Inspector SBOM Generator (`inspector-sbomgen`) & CI/CD scanning — Amazon Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/sbom-generator.html)
6. [AWS Security Hub SBOM inventory for compute resources (Nov 2026) — AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-sbom-inventory/)
