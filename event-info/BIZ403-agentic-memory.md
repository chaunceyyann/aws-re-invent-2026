# BIZ403 — Agentic Memory: Build AI Agents That Learn from Every Interaction

**Level:** 400 – Expert
**Type:** Chalk talk. Repeated.
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Monday, November 30, 2026, 8:30 AM Pacific, 60 minutes. The speaker's post lists a repeat on Thursday, December 3, 2026, 1:00 PM Pacific, same room.
**Where:** Caesars Palace, Promenade Level, Neopolitan I
**Speakers:** Abhishek Pandey, Ankur Taunk

From the app on Sunday, November 29, 2026, at 9:06 PM Pacific: the session was in Favorites, seats were full, and walk-up seating was still possible.

> Today's AI agents forget everything after each conversation ends. A customer calls back about the same issue for the third time, and the agent starts from zero. In this chalk talk, we explore how to architect persistent memory systems for Amazon Connect Customer AI agents, enabling them to remember customer preferences, recall prior issue context, and adapt resolution strategies over time. We walk through three memory patterns: episodic (past interactions), semantic (customer knowledge graphs), and procedural (learned resolution paths). We whiteboard real architectures using Customer Profiles, Bedrock knowledge bases, and DynamoDB to build agents that reduce repeat contacts and deliver personalized experiences, without retraining models. Bring your memory challenge and we'll design the persistence layer on the whiteboard.

The talk is not published. These notes are the public Connect Customer and Bedrock model that abstract describes. The whiteboard that assigns each pattern to a store is the chalk talk. AIM452 is a different product: AgentCore Runtime and Memory. This session's stores are Customer Profiles, Bedrock knowledge bases, and DynamoDB.

## This contact, and the record after it

Connect Customer creates an AI agent session for the contact. `UpdateSessionData` stores at most 50 key-value pairs, in the `Custom` namespace. A prompt reads them as `{{$.Custom.productId}}`. A missing key is interpolated as an empty string. The next contact is a new session, so those 50 pairs are gone.

A flow can also pull a profile into the contact. The Customer Profiles block needs a profile id. Response fields become contact attributes, addressed as `$.Customer.City`. The whole Customer Profiles payload in one flow is capped at 14,000 characters.

The contact record itself is written to Customer Profiles after the contact ends. During the live call you cannot see that association. To choose the profile, call `AddProfileKey` while the contact is still in progress, with `KeyName` `_ctrContactId` and the contact id as the value. Ingestion then matches that key first.

Three templates decide what happens when the key misses:

| Template | Match order | If nothing matches |
| --- | --- | --- |
| CTR-NoInferred | `_ctrContactId`, then `_phone` | Creates an inferred profile. This is the one the docs recommend. |
| CTR-AutoAssociateOnly | `_ctrContactId`, then `_phone` | Drops the record. No new profile. |
| CTR | `_ctrContactId` only | Creates an inferred profile, and can duplicate customers who call from a known number. |

Docs: [Add customer data to an AI agent session](https://docs.aws.amazon.com/connect/latest/adminguide/ai-agent-session.html), [UpdateSessionData](https://docs.aws.amazon.com/connect/latest/APIReference/API_amazon-q-connect_UpdateSessionData.html), [Contact attributes](https://docs.aws.amazon.com/connect/latest/adminguide/connect-attrib-list.html), [Contact record templates](https://docs.aws.amazon.com/connect/latest/adminguide/ctr-contact-record-template.html).

## Three patterns

The abstract defines the patterns. The public products hold the following.

| Pattern | The abstract | Where the public model keeps it | How long |
| --- | --- | --- | --- |
| Episodic | Past interactions | A contact record on the profile, ingested after the contact ends. For chat, a rehydrated transcript, if you stored the previous contact id. | Object `ExpirationDays`, default 365, maximum 1098. A profile with no update expires on the domain default, 365 days. |
| Semantic | Customer knowledge graphs | Standard objects on one profile: the profile itself, orders, cases, assets, loyalty. Calculated attributes roll those objects up. Bedrock Knowledge Bases GraphRAG is a second graph, built from company documents and shared by every caller. | A profile object is at most 250 KB. A profile holds 1,000 objects by default. The document graph updates when the data source syncs. |
| Procedural | Learned resolution paths | A record you design. The abstract puts DynamoDB on the whiteboard for that layer. | You choose the key and the retention. One DynamoDB item is at most 400 KB, names included. |

## Customer Profiles is the customer graph

A profile is the unified customer. Standard objects hang off it with a fixed schema. A profile object you ingest with `PutProfileObject` is raw, and re-putting the same `UNIQUE` key replaces that object. A standard object accumulates fields from many mappings. You cannot `PutProfileObject` a `_profile` directly. Use `CreateProfile` or `UpdateProfile`, and target other standard objects through a mapping (`_asset.SerialNumber` plus an `ASSET` key).

Two limits apply to the same object, and they do different jobs:

| Limit | What it controls |
| --- | --- |
| `ExpirationDays` | How long that object lives. Stamped at ingestion. A later change applies to new objects. Range 1–1098. If the object type and the domain both omit it, the object lasts 365 days. |
| `MaxProfileObjectCount` | How many objects of that type a profile keeps, inside a domain-wide cap of 1,000 objects per profile. |

When a profile hits 1,000, Connect Customer evicts. It first drops the oldest object of the type furthest over its cap. If no type is over its cap, the incoming object evicts the oldest object of its own type. A type with no cap is never "over," so a clickstream mapping can sit on most of the 1,000 until its own oldest events fall off. Built-in caps exist so that does not happen by default: `_webAnalytics` is 250 on domains created after September 1, 2026, and `WebAnalytics-Clickstream` is 100 on every domain. Eviction removes the object from the profile count. If the data store is enabled, the underlying ingested data remains there until you delete the profile, the object type, or the domain.

Profiles created with `CreateProfile` expire after `DefaultExpirationDays` with no update, default 365. A segment import expires in 14 days if nothing updates it, and the import job can set that to at most 90 days. A duplicate found across two imports keeps the longer expiry.

A calculated attribute is the rollup, and it is narrow:

- One object type, at most two fields.
- Statistics include `COUNT`, `SUM`, `AVERAGE`, `MIN`, `MAX`, `FIRST_OCCURRENCE`, `LAST_OCCURRENCE`, `MAX_OCCURRENCE`, and `RECENT_OCCURRENCES`.
- The time window is at most 366 days. `ObjectCount` is 1 through 100.
- The expression is fixed at create. Widening the window later does not pull history older than the window you already had. Set `UseHistoricalData` at create time if the existing objects should count.
- `GetCalculatedAttributeForProfile` returns `IsDataPartial` when the inputs are incomplete.

Docs: [Data limits](https://docs.aws.amazon.com/connect/latest/adminguide/customer-profiles-data-limits.html), [Data expiration](https://docs.aws.amazon.com/connect/latest/adminguide/customer-profiles-data-expiration.html), [Standard objects](https://docs.aws.amazon.com/connect/latest/adminguide/standard-objects.html), [Calculated attributes](https://docs.aws.amazon.com/connect/latest/adminguide/customerprofiles-calculated-attributes-apis.html).

## A knowledge base is the company graph

Amazon Bedrock Knowledge Bases retrieves chunks of documents you synced. A finished call does not write into it. Managed knowledge bases allow a query of 10,000 characters, 600 `Retrieve` requests per minute per knowledge base, 10 TB of raw data, and 200 data sources. A source file is at most 50 MB. A JPEG or PNG is at most 3.75 MB.

GraphRAG adds a Neptune Analytics graph over those documents. After the vector search, it walks to related chunks and entities so an answer can cross documents. It is available in Europe (Frankfurt, London, Ireland), US West (Oregon), US East (N. Virginia), and Asia Pacific (Tokyo, Singapore). The data source is Amazon S3. Each data source holds 1,000 files, raisable to 10,000. There is no autoscaling and no custom graph build. With hierarchical chunking, retrieval returns the child chunks. Deleting the knowledge base deletes the Neptune Analytics graph.

That graph is shared company knowledge. The customer graph is the profile. The prompt for the third call needs both: the profile says who this person is and what they have done, and the knowledge base says what the company says about the issue.

Docs: [GraphRAG](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs.html), [Managed knowledge base quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-quotas.html), [Data prerequisites](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-ds.html).

## DynamoDB is the path you write

The public Connect Customer docs do not define an object for a resolution path the agent learned. The abstract names DynamoDB as the third store on the whiteboard. A study sketch of that record, keyed by profile and issue so the next session can find it:

```json
{
  "profileId": "c8b1…",
  "issueKey": "payments-timeout",
  "episodes": 3,
  "lastResolution": "waived the fee after the second callback",
  "nextAction": "check the ACH return code before offering the waiver"
}
```

The key is the profile id plus the issue. The AI session id will not exist on the next call. The item maximum is 400 KB, attribute names included. A write past that fails with `ValidationException`. A transcript belongs in the contact record or in S3, with the item holding the pointer. [DynamoDB item size](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html).

A published cousin of this split is the [WhatsApp assistant](https://aws.amazon.com/blogs/machine-learning/create-a-next-generation-chat-assistant-with-amazon-bedrock-amazon-connect-amazon-lex-langchain-and-whatsapp/): DynamoDB stores the messages and the Connect session id for a returning user, and a Bedrock knowledge base supplies company context. That design is a message log. The procedural record above is the outcome of those messages.

## The third call

1. Resolve the profile before the model speaks. The flow block requires the profile id.
2. Read attributes, calculated attributes, and recent contact objects. This call's contact record is not among them yet.
3. Retrieve the knowledge base with the issue and the product or account from the profile.
4. Read the DynamoDB item for that profile and issue.
5. Copy the few fields the prompt needs into `UpdateSessionData`. Fifty pairs, this contact only.
6. When the contact ends, write the episode and any new path to DynamoDB, and write a durable customer fact onto the profile. `AddProfileKey` for `_ctrContactId` has to already be in place, or the contact record may land on an inferred profile.

Chat has a second episodic path. Persistent chat rehydrates a finished chat onto a new one, `ENTIRE_PAST_SESSION` or `FROM_SEGMENT`, and you pick one method. You store the previous contact id yourself and pass it. Wait 30–60 seconds after the old chat ends, because the transcript is written asynchronously. The transcript has to stay in the instance's S3 bucket under the name Connect Customer wrote. [Persistent chat](https://docs.aws.amazon.com/connect/latest/adminguide/chat-persistence.html).

## Where the memory silently disappears

- A fact written only with `UpdateSessionData` lasts for this contact.
- A high-volume object type with no `MaxProfileObjectCount` occupies the 1,000-object budget. Contact history of a capped type is what gets evicted once that type is the furthest over its cap.
- A profile with no update for the domain expiration, 365 days by default, is deleted. An imported profile can go in 14 days.
- A calculated attribute cannot see a third field or a second object type. `LAST_OCCURRENCE` and `MAX_OCCURRENCE` are the preference-shaped statistics, inside that limit.
- GraphRAG learns when a document syncs. It does not learn when a call ends.
- Persistent chat with a renamed transcript object, or a second transcript bucket, returns no history.
- A Customer Profiles response larger than 14,000 characters does not fit in the flow's contact attributes.

## Read next

1. [Add customer data to an AI agent session](https://docs.aws.amazon.com/connect/latest/adminguide/ai-agent-session.html) and [UpdateSessionData](https://docs.aws.amazon.com/connect/latest/APIReference/API_amazon-q-connect_UpdateSessionData.html)
2. [Contact record templates](https://docs.aws.amazon.com/connect/latest/adminguide/ctr-contact-record-template.html)
3. [Customer Profiles data limits](https://docs.aws.amazon.com/connect/latest/adminguide/customer-profiles-data-limits.html) and [data expiration](https://docs.aws.amazon.com/connect/latest/adminguide/customer-profiles-data-expiration.html)
4. [Standard objects](https://docs.aws.amazon.com/connect/latest/adminguide/standard-objects.html) and [calculated attributes](https://docs.aws.amazon.com/connect/latest/adminguide/customerprofiles-calculated-attributes-apis.html)
5. [Persistent chat](https://docs.aws.amazon.com/connect/latest/adminguide/chat-persistence.html)
6. [Knowledge Bases GraphRAG](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs.html) and [managed quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-quotas.html)
7. [DynamoDB item size](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html)
8. The speaker's post, which is where the session code and the Thursday repeat come from: [Abhishek Pandey on BIZ403](https://www.linkedin.com/posts/abhishekpandey18_excited-to-share-that-ill-be-presenting-activity-7524863338837794816-H-r7)
