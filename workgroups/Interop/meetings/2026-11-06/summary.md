# SEDI Interop Working Group — Summary
**Date:** 2026-11-06

> The personal data collected in this meeting is classified as a public record and may be made available to the public as provided by the Government Records Access and Management Act (Utah Code § [63G-2-201](https://le.utah.gov/xcode/Title63G/Chapter2/63G-2-S201.html)).

---

## Discussion

### MDOC / Apple Wallet Interoperability Proposal

A participant recapped a conference session exploring minimal mechanisms for a SEDI-enabled wallet to issue a credential usable in Apple Wallet, given that Apple Wallet and Google Wallet are mDoc-based and are not expected to change that format commitment in the near term. The proposal, well received at the conference:

- The user's SEDI wallet would locally issue a **time-limited mDoc credential** into Apple Wallet. Apple Wallet would trust a state-run **verification engine** that checks validity and non-revocation at the moment of issuance, so Apple itself never has to build or operate revocation-checking logic — only "bless" the issuing application through its standard code-signing and review process.
- Because Apple Wallet cannot check revocation after the fact, a short validity window (ranging from a day to a month, tuned to the state's acceptable revocation granularity) would function as de facto revocation, with reissuance happening as frequently as needed.
- The user would remain in control of when a credential is pushed to Apple Wallet and for how long, up to a state-set ceiling.
- Because reissuance happens locally on the device rather than through an external party, keys could reside in the device's secure enclave, giving security comparable to existing device-based presentation models. The same mechanism could extend to external reissuers later.
- Google Wallet has materially fewer issuance restrictions than Apple, so the verification-engine approach may be sufficient there without the same entitlement hurdles.

The group connected this to the broader multi-issuance/derivative-credential question: a low-stakes, perpetual derivative credential (e.g., an age predicate) can reasonably run indefinitely, but anything communicating a revocable privilege or licensure needs a mechanism allowing the state to effectively revoke it — which short mDoc reissuance windows are intended to address.

### Outlook on Apple Wallet Adoption

The group discussed whether Apple has signaled willingness to adapt its wallet for state-level mandated credentials, as more states adopt similar programs. The sense of the group was that Apple is philosophically aligned but reluctant to move first, historically citing its enormous device base as the bar for prioritizing new engineering work. For scale context, participants noted that one state's public mDoc dashboard shows roughly 2.1 million people holding an mDoc credential across major wallet platforms and that state's own DMV wallet combined — described as the largest such deployment in the world — with other states combined adding roughly another 1–2 million. Participants noted this remains well short of the scale Apple has informally suggested would warrant platform-level investment, though it has been enough to draw Apple's interest in the mDoc format generally. It was also noted that upcoming European regulation is expected to push Apple's iOS platform (distinct from the Wallet application specifically) toward supporting multiple credential formats via OpenID4VP, and that Google's platform has already made an analogous decision for Android. The general read among participants was skepticism that Apple Wallet itself adopts a SEDI-specific credential in the near term.

### SEDI Summit Framing and Open Items

- An announcement is planned at the Summit regarding an initial cohort of states joining SEDI — described as an agreement to collaborate rather than a formal interstate compact, but still a meaningful step forward, with on the order of twenty states expected to have both technical and policy representation present.
- Interoperability is not expected to be the Summit's headline topic; the group's current cadence emphasizes policy content in the fall and technical content in the spring. The larger near-term risk flagged was the wave of "what's next" questions — spec access, testing, sandbox availability — expected once announcements land. Full interoperability does not need to be locked down by the Summit, but the group should be prepared to answer those questions soon after.
- A vendor has raised concerns about derivative-credential support; the group's position is a best-efforts commitment to keep derivative credentials on the roadmap.
- A Chatham House Rules session at the Summit will share an initial legislative draft for feedback, focused on how the legislature intends to govern SEDI credentials and their derivatives.
- A foreign national wallet program (preparing for a major 2028 international event) shares SEDI's core philosophy that identity and privilege must remain architecturally separate. Discussions are early-stage and constrained by that jurisdiction's own wallet framework, but there is openness to a translation layer between the two credential systems.
- A participant has conducted independent analysis of the SEDI legislative framework as it intersects with healthcare law and may submit it as a formal public comment.

### W3C TPAC Recap

- At a Digital Credential API discussion involving major platform vendors, one participant's group advocated for a protocol- and format-agnostic approach, citing demand from the retail and education sectors. SEDI's perspective was represented and received a reasonable hearing, though no material shift in platform vendor direction is expected.
- A new proposal, "Interaction URLs," is on the W3C standards track and appears likely to become a global standard. It is protocol- and format-agnostic by design, meaning it should be able to plug into whatever direction SEDI ultimately takes on protocol and format.
- The DID Methods Working Group was officially chartered at W3C, with no formal objections raised. This opens a multi-year global standardization track relevant to did:webs and other DID methods, expected to begin in approximately three weeks. Participants were encouraged to actively engage their communities in this track.

---

## Decisions

- No formal decisions were reached this session. The mDoc/Apple Wallet local-reissuance proposal was well received as a promising direction, not a ratified approach.

## Action Items

| Item | Owner | Due |
|------|-------|-----|
| Continue developing the local-reissuance "verification engine" mDoc interoperability model for Apple/Google Wallet | SEDI Program | Ongoing |
| Engage the newly chartered W3C DID Methods Working Group to advance did:webs toward global standardization | SEDI Program | Kickoff in ~3 weeks |
| Submit healthcare/SEDI-legislation intersection analysis, if pursued as a formal public comment | Participant | TBD |
| Prepare post-Summit answers to "what's next" (spec access, test/sandbox availability) given interoperability won't be fully locked down by the Summit | Group | Before/at Summit |

## Next Meeting

**Date:** November 13 (status uncertain — a significant chance this session is cancelled due to Summit-week travel and facilitator availability)
**Topics (if held):** Summit readiness; mDoc/Apple Wallet interoperability follow-up.
