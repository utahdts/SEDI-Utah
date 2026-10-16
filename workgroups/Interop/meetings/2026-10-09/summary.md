# SEDI Interop Working Group — Summary
**Date:** 2026-10-09

> The personal data collected in this meeting is classified as a public record and may be made available to the public as provided by the Government Records Access and Management Act (Utah Code § [63G-2-201](https://le.utah.gov/xcode/Title63G/Chapter2/63G-2-S201.html)).

---

## Discussion

### SEDI Summit Update

An update was shared on summit logistics. Confirmed speakers now include the Governor and, pending final confirmation, the Attorney General. Legislator registration has grown to include several new states beyond prior attendance. The group's governance framework — requiring open, non-proprietary standards for identity credentials — continues to generate interest from vendors proposing proprietary alternatives; maintaining that open-standards line was noted as one of the summit's defining positions. Due to venue constraints, the main hall format is changing to accommodate a reduced attendee capacity.

### Multi-Issuance and Baseline Properties

The group discussed what "multi-issuance" (issuing a credential in more than one format to support interoperability) should mean for SEDI, and whether any restrictions should apply — for example, limiting a derived credential's validity window where the target format lacks a strong revocation mechanism. The core open question: what security and privacy properties must be preserved regardless of format, and how should individuals be informed when a given format does not carry all of SEDI's protections?

A related concern was raised about mobile driver's license (MDL/MDOC) formats specifically: allowing multi-issuance into a format with weaker privacy guarantees risks becoming a "slippery slope," where convenience drives adoption of the lower-privacy option until the stronger, privacy-preserving credential becomes merely a pass-through. A counter-perspective framed this as a cost trade-off rather than a pure loss — more frequent reissuance can substitute for weaker long-term security or privacy guarantees, at a cost that policymakers can weigh explicitly.

### Trade-Space Analysis

The group agreed there is not yet a document comparing credential formats across security, privacy, longevity, and cost dimensions in a form suitable for policymaker review. Producing the theoretical/architectural portion of such an analysis is feasible for this group; real-world cost and operational data from existing credential-issuance systems is not currently available and would need to come from outside sources.

### Cost Context

A comparison was drawn to the FCC's STIR/SHAKEN telecom certificate mandate, which required a certificate-authority infrastructure across several hundred mobile carriers at an estimated cost of $200 million to $4 billion since 2021. This was offered as an order-of-magnitude reference point for the scale of investment a multi-state digital-identity certificate infrastructure could require — likely hundreds of millions to billions of dollars nationally, while noting a single national identity system is not expected given constitutional constraints.

Utah-specific architecture cost estimates were also shared: establishing baseline hardware-security-module (HSM) infrastructure, which by state law must reside in a physical data center within Utah, was estimated in the range of $280,000–$500,000, with additional six-figure costs per unit to scale capacity. An open question for the group is how to size infrastructure for potential multi-state or multi-format issuance without current volume data.

### Trust Model: Format vs. Trust Assumptions

A central architectural distinction was discussed: the challenge of interoperating with MDL-style credentials is not fundamentally a *format* problem but a *trust-assumption* problem. Certificate-based credential ecosystems rely on an administrative authority (a certificate authority) asserting a binding between a key and an identity — a model of trust that does not transfer well across jurisdictions, which was compared to why phone-call and text-message verification does not work across international telecom boundaries today. The distinguishing requirement for a credential to be meaningfully "state-endorsed" (rather than simply state-created and routinely regenerated) is that it be issued to a durable identifier under the individual's control, not a short-lived, vendor-mediated one. The group agreed this distinction merits further research and peer review with proponents of existing credential formats before being asserted publicly.

A related dependency was noted: credential ecosystems built on short renewal cycles depend on the device/platform vendor to vouch for continuity between an old and new credential at each reissuance — introducing a reliance on commercial platform providers to keep the system functioning, which was raised as a separate risk alongside broader due-diligence around major platform providers' infrastructure (e.g., post-quantum cryptography migration timelines, which will substantially increase the data volumes these systems must handle).

### Digital Backpack Concept

The group continued developing the "digital backpack" concept introduced in prior discussions — the idea that an individual should be able to demonstrate ownership of digital artifacts issued to or about them (e.g., professional credentials, official records) independent of the underlying credential format. This framing is intended to move the conversation past format-specific debates and toward a shared, durable identity core that multiple credential formats can express.

A related concern was raised about credential ecosystems where a vendor's proprietary platform — rather than the credential itself — effectively serves as the durable source of truth, meaning verification ultimately depends on returning to that vendor or government system rather than standing on the credential alone.

### Delegation and Guardianship as a Concrete Differentiator

The group discussed a concrete technical gap: representing delegation, guardianship, and other custodial-identity relationships requires more advanced multi-signature/threshold-group identifier structures than MDL or most other identifier formats currently support. This was proposed as a clearer, testable basis for articulating specific capability requirements that some credential formats cannot meet, rather than relying on general format-preference arguments. It was also noted that some narrower, single-purpose use cases may be adequately served by lower-capability credential formats, provided the limitations are clearly understood and backed by appropriate policy.

### Credential Chaining

The group discussed that chaining credentials across formats or issuers — needed to express relationships like delegation — is technically possible under both certificate-based and W3C Verifiable Credential models, but has not been standardized or broadly implemented in deployed software, despite prior proposals. The group agreed that claiming "standards-based" support for a capability that lacks real-world implementation does not meaningfully solve interoperability.

### Interoperability Profile

There was broad agreement that the group should produce a concrete, written interoperability profile describing how SEDI-compliant credentials interact with MDL and other existing formats, addressing documented use cases (e.g., financial services, government, healthcare) with specific, implementable substitution paths — rather than abstract critique alone, which is unlikely to overcome existing adoption momentum behind established formats. A simplified, single-layer interoperability profile (without full support for nested delegation structures) was identified as an achievable near-term target covering the most common real-world cases.

### Scope-Setting

The group discussed the value of explicitly stating its interoperability goals up front — specifically, whether the aim is full independence from major technology platform infrastructure or interoperability within existing commercial ecosystems — to keep future discussion focused.

---

## Decisions

- **Charter statement:** The State will draft a charter statement describing the interoperability effort's goals and circulate it to the group for review and comment.
- **Coexistence with existing formats:** The group affirmed that credential formats such as MDOC and various W3C-based credentials will continue to exist alongside SEDI, and that the focus should be on preserving required legal protections (e.g., duty-of-loyalty-related safeguards) and a durable, user-controlled identifier as an additive requirement, not on eliminating other formats.

## Action Items

| Item | Owner | Due |
|------|-------|-----|
| Draft an interoperability charter statement and circulate for group comment | SEDI Program | Next meeting |
| Research and peer-review the trust-model distinction between device-bound and user-controlled durable identifiers, in coordination with proponents of existing credential formats | Group | Ongoing |
| Draft a simplified (single-layer) interoperability profile addressing documented MDL use cases (financial, government, healthcare) with concrete substitution paths | Group | Next meeting |
| Coordinate summit demo planning for direct trust / credential interoperability session | SEDI Program | Before summit |

## Next Meeting

**Date:** To be confirmed
**Topics:** Interoperability charter statement review; continued work on a concrete interoperability profile.
