# Sentinel’s Roadmap for Post-Quantum Migration

## Clear ownership, authorized actions, and evidence of completion

**Juan A. Martinez Diaz, MBA**  
Founder, Bounded Agentic Intelligence  
December 3, 2026

On December 2, [NSA urged](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) National Security Systems owners, operators, and vendors to accelerate their transition to post-quantum cryptography. Its guidance calls for identifying cryptographic dependencies, checking vendor readiness, developing modernization plans, and ensuring that systems can accommodate future algorithm changes.

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle also issued a [joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) supporting faster adoption of NIST’s post-quantum standards.

NIST provides a practical governance connection. Section 5 of its [Considerations for Achieving Crypto Agility: Strategies and Practices](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) describes bringing cryptographic change into existing governance, assigning responsible leadership, inventorying cryptography, prioritizing assets by risk, and monitoring progress. This approach supports the work of preparing for post-quantum migration.

Those responsibilities create a clear operating need: **know what needs to change, control who can change it, and verify that the work is complete.**

**Sentinel is an AI governance platform designed to help organizations control what AI agents are authorized to do, manage consequential actions, and retain evidence for review.** Its product roadmap includes a Cryptographic Readiness Register to apply that governance approach to post-quantum migration.

## Put NIST’s guidance into the workflow

The register’s design draws on NIST’s crypto-agility guidance. It would connect cryptographic dependencies with owners, migration decisions, authorized actions, and supporting evidence.

The following mapping describes Sentinel’s product direction and the customer outcomes it is intended to support. It is our application of NIST’s guidance.

| NIST’s direction | Sentinel’s roadmap application | Customer value |
|---|---|---|
| Inventory cryptography | Link each dependency to its system, business purpose, vendor, and evidence source. | Understand what needs attention. |
| Assign responsibility | Record the accountable owner, reviewer, and decision authority. | Know who owns the next action. |
| Prioritize by risk | Capture priority, rationale, unresolved dependencies, and exceptions. | Direct resources to consequential work. |
| Apply cryptographic policy | Define the review and authorization required for AI-assisted change requests. | Control what agents may do. |
| Monitor progress | Distinguish approved decisions from changes supported by verification evidence. | See what has been completed. |

NIST’s [migration work](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) addresses the practical foundation through cryptographic discovery, risk management, and interoperability testing. Sentinel’s proposed contribution is the governed workflow around that information: how a finding becomes an accountable decision, an authorized action, and a reviewable outcome.

## Give each dependency an owner and a decision

A cryptographic dependency may support a customer service, authenticate a supplier connection, protect confidential records, or validate a software update. A useful readiness record should explain that business purpose alongside the technical information.

The register would capture available details about algorithms, parameters, protocols, certificates, vendor capabilities, and the evidence supporting those details. It would also connect the dependency to data sensitivity, business importance, a responsible owner, and a migration priority.

Initial records would represent owner-supplied information or imported findings. Missing information would remain visibly unassessed until reviewed. The register would store descriptive information and evidence references without collecting private cryptographic keys.

This gives teams a common place to understand what is known, what needs confirmation, and who owns the next step.

## Keep AI actions within defined authority

AI can help organize dependency information, prepare assessments, and recommend next steps. Each of those activities needs an appropriate scope of authority.

An agent authorized to review an inventory entry may need additional approval before changing a certificate, modifying authentication settings, or recording a risk exception. Sentinel’s governance approach separates a recommendation from permission to act.

For the register, the roadmap would connect a proposed action to its affected dependency, designated decision-maker, approved scope, and supporting record. The intended result is a workflow that security, technology, and risk teams can examine together.

## Verify the change before reporting completion

An approved migration plan establishes a decision. Verification establishes whether the change achieved its intended result.

The register would distinguish **Unassessed, Under review, Plan approved, and Change verified**. These are proposed Sentinel workflow states, selected to make the evidence behind progress visible.

A verified outcome would need the specified acceptance evidence. That might include configuration records, relevant test results, reviewed vendor documentation, and unresolved issues. A successful tool execution alone would not establish that a migration met its acceptance criteria.

The decision record would preserve the version of the readiness information used for approval. Later updates should leave the basis of an earlier decision available for review.

## A practical customer scenario

Consider a service that exchanges sensitive information with an external provider. Its inventory identifies a cryptographic dependency, but the provider’s support for migration has not been confirmed.

In a synthetic demonstration of the register, an agent would organize the available evidence and recommend a vendor review. The missing information would stay open, with a named owner and next action.

If the agent requested a configuration change, the workflow would check the request against its delegated authority. A change requiring additional approval would proceed only through the designated authorization path. The demonstration would then record the simulated action and its observed result separately from the evidence needed to mark the change verified.

For a customer reviewing the approach, the questions are concrete: Who made the decision? What was authorized? What happened? What evidence supports completion?

## What customers can evaluate today

Sentinel’s [public reference implementation](https://github.com/JuanAMartinezDiaz/sentinel-governed-workflow-twin/blob/main/README.md) demonstrates authority checks, action-bound execution permits, and structured decision and execution records through fixed synthetic scenarios. Its approvals are simulated, and the public demonstration does not connect to live business tools.

The Cryptographic Readiness Register remains on the product roadmap. Its NIST-informed design would extend that governance approach to migration work. The underlying systems would still need appropriate cryptographic implementations, identities, and operational controls; Sentinel’s own dependencies belong in the readiness assessment as well.

A scoped evaluation could examine record completeness, handling of unauthorized requests, verification evidence, and the time needed to reconstruct a decision. Those measures would be established against the customer’s existing process.

## Start with one workflow

Bring one workflow, its accountable owner, and a consequential action your organization is considering assigning to an AI agent. A Sentinel walkthrough can examine the authority, evidence, and unresolved dependencies that the workflow needs.

**Request a Sentinel walkthrough to explore quantum preparation with your security, technology, and risk teams.**

---

## Sources

1. [NSA: Immediate transition to post-quantum cryptography for National Security Systems, December 2, 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).
2. [Joint industry statement supporting transition to post-quantum cryptography, December 2, 2026](https://openai.com/index/joint-statement-post-quantum-cryptography/).
3. [NIST NCCoE: Migration to Post-Quantum Cryptography](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc).
4. [Sentinel Governed Workflow Twin: Public reference implementation](https://github.com/JuanAMartinezDiaz/sentinel-governed-workflow-twin/blob/main/README.md).
5. [NIST CSWP 39-upd1: Considerations for Achieving Crypto Agility: Strategies and Practices, Section 5](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39-upd1.pdf).
