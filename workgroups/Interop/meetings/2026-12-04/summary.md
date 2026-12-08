# SEDI Interop Working Group — Summary
**Date:** 2026-12-04

> The personal data collected in this meeting is classified as a public record and may be made available to the public as provided by the Government Records Access and Management Act (Utah Code § [63G-2-201](https://le.utah.gov/xcode/Title63G/Chapter2/63G-2-S201.html)).

---

## Discussion

### Post-Quantum Cryptography and Key-Size Migration

Participants discussed a recent government advisory anticipating that 256-bit elliptic-curve cryptography keys will be broken in the foreseeable future, noting that at least one major browser vendor plans to drop support for the affected curve in an upcoming release. Rather than adopting hybrid elliptic-curve/post-quantum configurations, the recommendation discussed was to migrate directly to larger curve sizes (e.g., Curve448, P384, or P521).

### Summit Feedback and Legislative Landscape

Feedback from the recent SEDI Summit was reviewed, showing high attendance and satisfaction among registrants, with particular praise for its bipartisan framing and the substantive engagement between technical communities and legislators. A future summit with a dedicated technical track is planned. Participants also noted active digital identity legislation across several states, an additional large state expected to join the consortium, and that Utah's state budget includes several million dollars in combined ongoing and one-time funding for SEDI-related work.

### DID Methods and Interoperability Coordination

Participants described ongoing alignment work on interoperability between did:web variants and verifiable trust infrastructure, noting that these DID methods are in scope for the newly chartered W3C DID Methods Working Group, which begins meeting next week. A related effort on DIDComm is incorporating post-quantum support, and feedback on requirements was requested.

### Unified Wallet Iconography

A proposal was raised to request standardized, unified iconography for common wallet actions (e.g., key rotation, signatures, air gapping) from NIST, to prevent fragmented, implementation-specific designs from emerging across the ecosystem. Participants were encouraged to reinforce this request through their own channels.

### Standards Path for Foundational Identity Components

The group discussed establishing a formal standards path for KERI and other foundational SEDI components. Views differed on whether to integrate W3C elements directly into the existing ecosystem versus pursuing recognition through an established standards-development organization; participants agreed that backing from a recognized SDO is important for broad government adoption.

### Personal Digital Identifier / Credential Bifurcation

The group discussed separating core identity functionality into two parts: a **Personal Digital Identifier (PDI)**, covering durability and cryptographic proof of control, and a separate **credential/endorsement** layer. A document outlining this bifurcation and the requirements for each side is expected to be distributed in the coming week for review against available implementation options.

### Minimum Viable Standards and Technical Merit

Participants discussed identifying a minimum viable set of standards to support a Phase 1 kickoff ahead of the next summit, emphasizing that technical merit — rather than institutional preference — should drive long-term standard selection. There was agreement that conformance guidelines can reasonably incorporate more than one standard within an overall solution.

### Running Code, Tangible Endpoints, and Existing Baselines

The group reiterated the importance of rough-consensus running code, SDKs, and state-hosted test endpoints so that state technology leaders and developers can practically evaluate PDI implementations, particularly given growing public interest in and uncertainty about digital identity initiatives. Existing open-source frameworks and production deployments across multiple states were presented as a feasible, already-tested baseline for review.

### Interoperability Testing Environment

A proposal was discussed to combine PDI with verifiable credentials to establish a dedicated interoperability testing environment for the state, enabling capability-based testing across identification methods and multiple assurance levels against a version-one credential issuance standard.

### Governance and Next Steps

The group agreed it is well positioned to facilitate open governance discussions and will use the coming week to review shared discussion materials ahead of making governance the primary topic of the next session.

---

## Decisions

- No formal decisions were ratified this session. Discussion converged on pursuing a PDI/credential bifurcation and a formal SDO-backed standards path, both pending further written proposals.

## Action Items

| Item | Owner | Due |
|------|-------|-----|
| Circulate possible dates for the next summit to identify major scheduling conflicts | SEDI Program | ~1.5 weeks |
| Coordinate on did:webs participation in the newly forming W3C working group | Participant | Ongoing |
| Request unified wallet iconography guidance from NIST | SEDI Program | Ongoing |
| Distribute the bifurcated PDI / credential-format requirements document | SEDI Program | Following Tuesday |
| Send calendar invite for next week's discussion session | Participant | Before next session |

## Next Meeting

**Date:** Week of 2026-12-08 (date to be confirmed via invite)
**Topics:** Governance discussion (primary topic); follow-up on the bifurcated PDI/credential requirements document.
