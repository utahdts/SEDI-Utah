# SEDI Interop Working Group — Summary
**Date:** 2026-10-23

> The personal data collected in this meeting is classified as a public record and may be made available to the public as provided by the Government Records Access and Management Act (Utah Code § [63G-2-201](https://le.utah.gov/xcode/Title63G/Chapter2/63G-2-S201.html)).

---

## Discussion

### Standards Engagement Update

Attendance was lighter than usual, with several regular participants traveling to W3C's technical plenary week in Dublin. The group's facilitator has been invited as an Invited Expert to the W3C DID Methods Working Group and the Verifiable Digital Credentials Working Group, and will attend upcoming sessions remotely. The vote to incorporate the did:webs DID method into the DID Methods Working Group's charter is proceeding favorably.

A Birds-of-a-Feather session proposed for the upcoming IETF meeting was not accepted this round due to limited session slots; the group was encouraged to continue refining the proposal. The planned release of a multi-state consortium statement, originally expected before the IETF BoF request, has not yet occurred due to the political timing of gubernatorial transitions in several states; the goal is now to release it in connection with the upcoming SEDI Summit.

Several interoperability demonstrations are being prepared for the Summit, illustrating how a SEDI credential can serve as the root from which derived credentials in other formats are issued.

### FIDO Alliance Wallet Certification

The FIDO Alliance's wallet certification effort was discussed as a significant industry development, with both major mobile platform vendors participating directly in defining wallet requirements and certification criteria. The group's facilitator has been invited to FIDO's external advisory forum on wallet standards. A participant noted they have personally advocated within FIDO for cloud-based (non-device-bound) wallets to be included in the certification scope, since business-use restrictions and device availability mean not everyone will rely on a personal smartphone. FIDO's CEO is expected to speak at a Utah event next month, offering a further opportunity to evaluate alignment between FIDO's certification framework and SEDI's requirements.

The group also noted industry discussion of "participatory surveillance" and "verifiable intent" as emerging concepts relevant to agentic/AI transaction contexts, flagged as worth continued monitoring rather than immediate adoption.

### Key Management and Device Portability

A substantial portion of the discussion addressed how to reconcile strict device-bound key security (keys that never leave a secure enclave) with the portability guarantees required by state law. Points raised included:

- Device-bound key architectures create a vendor/device lock-in problem: if a user's keys are generated and sealed inside one device's secure enclave, moving to a new wallet or device becomes difficult.
- KERI-based key management (used in the SEDI architecture) addresses this through pre-rotation — maintaining separate signing and rotation key sets with independent thresholds — allowing control of an identifier to move to new key material or a new device without the original private key ever leaving its original device.
- For populations without a personal computing device (e.g., shared library computers, shared household phones), physical hardware tokens (security keys, biometric-enabled NFC cards) and custodial or trusted-third-party models were discussed as practical accommodations. Participants noted this is a small fraction of the population and should be treated as an accommodation rather than a driver of the core architecture.
- A distinction was raised between willful and non-willful device sharing: locking an identity to a single device as an anti-fraud measure can also have the side effect of tying a person's digital identity irreversibly to a specific device vendor, which raises its own civil-liberties concerns.
- A proposal was floated — framed explicitly as a discussion-starter rather than a firm recommendation — for a low-friction, exchange-like custodial model (analogous to a cryptocurrency exchange) as a default option for users who want portability without managing their own keys. The group generally agreed most users want a wallet experience indistinguishable from an existing mainstream mobile wallet, and that the value of a state-associated wallet option is partly in preventing consolidation around only one or two commercial wallet providers.

### Credential Format Interoperability and Multi-Issuance

The group discussed the tension between supporting widely adopted credential formats (e.g., mobile driver's license formats such as mDoc) and SEDI's privacy and revocability requirements. Concerns raised:

- Some existing mobile credential formats rely on periodically reissued signed objects with fixed validity windows (e.g., 30 days), which create recurring "touch points" with the credential holder that conflict with SEDI's privacy goals, and which do not support immediate revocation when a legal authority is revoked.
- If SEDI credentials are used as the root from which derivative credentials in other formats are issued (multi-issuance), open questions include where the resulting key material should reside, whether a wallet needs to separate "SEDI-native" functionality from derived-format functionality, and what legal protections (e.g., duty of loyalty) can realistically be guaranteed once a derivative credential leaves the SEDI ecosystem.
- A possible future state was discussed in which Utah's governance framework defines specific obligations that must accompany any derivative/multi-issuance credential, which could create an incentive for large commercial wallet providers to support those obligations directly.

### Proposed Framework: Wallet Assurance Levels

In response to the key-management and portability discussion, participants proposed developing a tiered framework — informally termed "Wallet Assurance Levels," modeled conceptually on NIST's identity assurance level structure — to classify wallets by the strength of security and portability properties they support. The intent would be to give users and relying parties (e.g., financial institutions) a standard way to understand what a given wallet implementation guarantees, while acknowledging that achieving full interoperability properties at the lowest assurance tiers may require disproportionately more engineering effort than at higher tiers where strong key-management capability is already built in. This concept will be proposed for further discussion at the upcoming Internet Identity Workshop (IIW).

A closing point raised the importance of disaster detection and recovery capability for wallets — the ability to detect that a wallet's security has been compromised, given that no wallet implementation can be guaranteed unbreakable.

---

## Decisions

- No formal decisions were reached this session. The "Wallet Assurance Levels" concept was adopted as a working frame for continued discussion, not a ratified standard.

## Action Items

| Item | Owner | Due |
|------|-------|-----|
| Refine and resubmit the IETF Birds-of-a-Feather proposal | SEDI Program | Next IETF cycle |
| Finalize and release the multi-state consortium statement | SEDI Program | Target: SEDI Summit |
| Continue engagement with FIDO Alliance wallet certification work, including the Park City event next month | SEDI Program | Ongoing |
| Draft and circulate a summary of this session's discussion to the group's broader circles of influence | SEDI Program | This week |
| Develop the "Wallet Assurance Levels" concept further, including a presentation at IIW | Group | Ongoing |

## Next Meeting

**Date:** October 30
**Topics:** Wallet Assurance Levels framework; FIDO Alliance certification scope; multi-issuance/derivative credential policy.
