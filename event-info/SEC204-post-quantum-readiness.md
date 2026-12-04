# SEC204 — Post-quantum readiness at scale with AWS and DXC Technology

**Level:** 200 – Intermediate | Breakout session (60 minutes)
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Friday, December 4, 2026, 11:30 AM – 12:30 PM Pacific *(Walk-up seating; simulcast `SEC204-SC2`)*
**Where:** Wynn/Encore | Upper Convention Promenade | Cristal 2 | Content Hub | Blue Theater
**Speakers:** Rushir Patel (Head of Data Protection GTM, AWS); DXC Technology speaker also listed in conference database (Douglas Skirving)
**Areas of interest:** Cryptography and Post-Quantum | Governance, Risk & Compliance

> Post-quantum migrations succeed when organizations can discover cryptographic assets, assign ownership, and continuously manage risk. Organisations are facing a rapid increase in machine identities, service identities, APIs, containers, AI workloads, and other cryptographic assets. At the same time, certificate lifetimes continue to shrink, making manual lifecycle management increasingly unsustainable. AWS and DXC Technology show how enterprise governance connects with crypto agility. See how DXC built a cryptographic asset intelligence and orchestration platform on AWS to discover and correlate assets across AWS and enterprise PKI, automate certificate lifecycles, and assess post-quantum readiness. A live proof of concept demonstrates inventory, prioritization, and continuous reassessment. Leave with an operating model aligned with NIST and CNSA 2.0 timelines.

**User note (Dec 4, 11:25 AM Pacific):** *"Last session of this year."*
**Source status:** The talk recording/slides are not published yet. These notes cover the public AWS post-quantum cryptography primitives, the live CA/Browser Forum certificate lifetime reduction schedule, and the NIST IR 8547 & CNSA 2.0 timelines referenced by the abstract.

## Two converging clocks driving crypto agility

Manual certificate spreadsheets fail long before quantum computers arrive—solving automated PKI lifecycle management for shrinking TLS lifetimes builds the exact discovery and rotation machinery needed for post-quantum cryptography (PQC).

### 1. Shrinking public TLS certificate lifetimes (CA/Browser Forum Ballot `SC-081v3`)

| Certificate issued on or after | Max validity period | Domain/IP validation reuse | Status as of Dec 2026 |
| --- | --- | --- | --- |
| Before `2026-03-15` | 398 days | 398 days | Superseded |
| `2026-03-15` | **200 days** | 200 days | **In force now** |
| `2027-03-15` | **100 days** | 100 days | **3 months away** |
| `2029-03-15` | **47 days** | **10 days** | Full automation mandatory |

*(Applies to all publicly trusted DV/OV/EV TLS certificates by issue date; existing certificates keep their original expiry. Private PKI is outside `SC-081v3`, though shorter machine/workload certs are a zero-trust norm.)*

### 2. Post-quantum regulatory timelines (NIST IR 8547 vs. NSA CNSA 2.0)

| Standard / audience | Key milestones | Algorithms required |
| --- | --- | --- |
| **NIST IR 8547** *(finalized Oct 2026; US federal & commercial baseline)* | **After 2030:** Quantum-vulnerable 112-bit algorithms (RSA-2048, ECC P-256) deprecated. **After 2035:** All quantum-vulnerable public-key algorithms disallowed. *(OMB M-26-15 accelerates high-impact federal systems: TLS 1.3 by Jan 2, 2030; PQC key establishment by Dec 31, 2030; PQC signatures by Dec 31, 2031.)* | FIPS 203 (**ML-KEM**), FIPS 204 (**ML-DSA**), FIPS 205 (**SLH-DSA**); implementer picks parameter set. |
| **NSA CNSA 2.0** *(US National Security Systems + defense/high-assurance suppliers)* | **Jan 1, 2027:** All new NSS acquisitions must be CNSA 2.0 compliant. **Dec 31, 2030:** Non-compliant equipment phased out (software/firmware signing exclusive by 2030). **Dec 31, 2031:** Full mandate. | Strictly top parameter sets only: **ML-KEM-1024**, **ML-DSA-87** (or LMS/XMSS for software/firmware), **AES-256**, **SHA-384/512**. *(ML-KEM-768, ML-DSA-65, and SLH-DSA are NOT permitted for NSS.)* |

## AWS post-quantum building blocks available today (Dec 2026)

| AWS service | PQC capability | Key details / constraints |
| --- | --- | --- |
| **AWS KMS — `ML-KEM`** *(GA Oct 2026)* | FIPS 203 post-quantum key encapsulation (`Encapsulate` / `Decapsulate`, 32-byte shared secret) against "harvest now, decrypt later." | `ML-KEM-512`, `ML-KEM-768`, `ML-KEM-1024` in FIPS 140-3 Level 3 HSMs; export public key via `GetPublicKey` for local encapsulation (AWS-LC, OpenSSL, Bouncy Castle). All Regions except UAE, Bahrain, China. |
| **AWS KMS — `ML-DSA`** *(GA Jun 2025)* | FIPS 204 post-quantum digital signatures (`CreateKey`, `Sign`, `Verify`). | `ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87` in FIPS 140-3 Level 3 HSMs. `RAW` messages up to **4 KB**; larger payloads require externally computing the 64-byte FIPS 204 `μ` (`EXTERNAL_MU`). |
| **AWS Private CA — `ML-DSA`** *(GA Nov 2025)* | Quantum-resistant private PKI (CAs, leaf certs, CRLs, OCSP) for mTLS, IAM Roles Anywhere, IKEv2/IPsec, and code signing. | Commercial, GovCloud, and China Regions. Set `ML_DSA_87` if aligning with CNSA 2.0. |
| **AWS public endpoints (KMS, ACM, Secrets Manager, etc.)** | Transparent hybrid **ML-KEM** TLS on FIPS & non-FIPS endpoints (CRYSTALS-Kyber removed in 2026 in favor of ML-KEM). | **Shared responsibility:** AWS enables server-side ML-KEM; **you must upgrade SDKs/TLS clients** to advertise it. Audit active connections via **CloudTrail `tlsDetails`** (TLS version, cipher suite, key exchange). |
| **Application Load Balancer (ALB)** | `CNSA2` interoperable TLS 1.3 security policies. | Uses `ML-KEM-1024` for TLS 1.3 PQ clients and falls back to classical `secp384r1` (RFC 9151) for TLS 1.2 or classical-only clients. Validate RFC 9151 compatibility before switching. |
| **Governance & enforcement (SCPs + IAM)** | Restrict allowed key specs via `kms:KeySpec` IAM/SCP conditions. | Prevents teams from creating classical-only or lower-parameter keys (`ML_DSA_44` / `ML_DSA_65`) when policy mandates `ML_DSA_87`. |

## Cryptographic operating model (discovery → ownership → automation)

1. **Discover & correlate (CBOM / asset intelligence):** Inventory every KMS key, ACM cert, Private CA cert, ALB/CloudFront TLS policy, IAM Roles Anywhere trust anchor, container/code signing key, and on-prem enterprise PKI cert—then correlate each asset to a live workload/service owner and CloudTrail `tlsDetails` traffic.
2. **Prioritize by risk:** Separate **"harvest now, decrypt later"** confidentiality risk (long-lived sensitive data in transit → upgrade TLS clients & ALB policies to ML-KEM first) from **authentication/signing** risk (long-lived root CAs, firmware/container signing → transition Private CA & KMS to ML-DSA).
3. **Automate rotation first:** Eliminate manual cert renewals ahead of the **100-day (Mar 2027)** and **47-day (Mar 2029)** public TLS ceilings using ACM DNS validation, Private CA + ACME/cert-manager on EKS, and centralized orchestration.
4. **Continuously reassess:** Use CloudTrail `tlsDetails`, AWS Config / AWS Assurance, and SCP guardrails (`kms:KeySpec`) to catch regressions as new AI workloads, containers, and machine identities spin up.

## What survives a rotation, migration, or delete

- **Cert rotation / lifetime shrink:** Automated workloads (ACM-attached ALBs/CloudFront, EKS `cert-manager` + Private CA) rotate without downtime; pinned certificates or manually imported certs silently break on expiry.
- **ALB `CNSA2` interop policy swap:** Classical clients continue working via `secp384r1` fallback, **but** clients stuck on legacy non-RFC-9151 ciphers can fail handshakes immediately if you skip validating RFC 9151 first.
- **Revoking / retiring classical roots:** Removing classical signing keys or CAs breaks any client or verifier that has not yet been upgraded to verify ML-DSA signatures.

## Silent and expensive failure modes

1. **Public ACM does not issue ML-DSA leaf certificates yet:** While ACM service endpoints support hybrid ML-KEM TLS in transit, public ACM leaf certs are still classical; ML-DSA certificates today require **AWS Private CA** (private PKI / internal mTLS / code signing).
2. **Assuming AWS endpoint PQC protects you without updating clients:** AWS endpoints only negotiate ML-KEM when the *client* SDK/TLS library advertises it. Legacy runtimes silently fall back to classical ECDHE—check **CloudTrail `tlsDetails`** to confirm actual negotiated key exchange.
3. **Picking `ML-DSA-65` or `ML-KEM-768` when CNSA 2.0 applies:** Commercial systems can use 65/768, but CNSA 2.0 mandates **ML-DSA-87** and **ML-KEM-1024** exclusively—picking the wrong parameter set forces a second migration later.
4. **4 KB `RAW` payload cap on KMS `ML-DSA`:** Passing a payload >4 KB directly to KMS `Sign` fails; large artifacts (binaries, container manifests, SBOMs) must compute the 64-byte FIPS 204 `μ` externally and call KMS with `EXTERNAL_MU`.
5. **100-day (Mar 2027) and 47-day (Mar 2029) cert outages:** Any team still renewing public certs via manual tickets—or relying on cached DCV older than **10 days** after Mar 2029—will hit recurring production outages long before quantum risk materializes.

## Read next

1. [AWS Post-Quantum Confidentiality Readiness (per-service ML-KEM table)](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/)
2. [AWS KMS now supports ML-KEM for post-quantum key encapsulation (Oct 2026) — AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/)
3. [Quantum-resistant signing on AWS, Part 1: Build a software supply chain with ML-DSA — AWS Security Blog](https://aws.amazon.com/blogs/security/quantum-resistant-signing-on-aws-part-1-build-a-software-supply-chain-with-ml-dsa/)
4. [Quantum-resistant signing on AWS, Part 2: Enforce your ML-DSA algorithm policy with SCPs and IAM — AWS Security Blog](https://aws.amazon.com/blogs/security/quantum-resistant-signing-on-aws-part-2-enforce-your-ml-dsa-algorithm-policy-with-scps-and-iam/)
5. [ALB CNSA 2.0 TLS security policies — Elastic Load Balancing User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html)
6. [NIST IR 8547: Transition to Post-Quantum Cryptography Standards (Oct 2026)](https://csrc.nist.gov/pubs/ir/8547/final)
7. [CA/Browser Forum Ballot SC-081v3 (200 → 100 → 47 day TLS cert schedule)](https://ssl.sh/ballots/sc-081/)
