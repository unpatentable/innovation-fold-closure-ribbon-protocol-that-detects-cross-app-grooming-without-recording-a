# Fold-Closure Ribbon Protocol That Detects Cross-App Grooming Without Recording Any Child&#8217;s Chats

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Gaming Innovations](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=gaming-innovations)

---

### Why We Invented This Technology
The false assumption, held by game platforms, console makers and many parents, is that children's live game chat must be either private or safe, and that grooming can only be recognised after a child has been harmed. Those who suffer are children who play online with strangers: US CyberTipline reports of online enticement rose from 546,333 in 2024 to a reported 1,413,347 in 2025. These are reports across all platforms, not victim counts, and part of the rise reflects new mandatory reporting. No gaming-only share was found, but Roblox alone reportedly filed 65,381 suspected child exploitation reports in 2025, up from 24,522. Fewer children are harmed than are exposed, but the harm can include sextortion, sexual abuse, lasting trauma and suicide. It remains unsolved because each company sees only its own fragment, US reporting rules do not require platforms to look proactively, and families are left with a crude choice between banning chat and trusting it. If nothing changes, the warning signs will keep being pieced together only after the damage is done.

### The Innovation
## Abstract
Grooming is often invisible because each app sees only a harmless fragment. This invention computes the whole pattern while no party holds it. Warning-stage bits from games, voice, chat apps and the child become fold instructions on a virtual creased ribbon, a developable sheet. The creases are arranged as nested commutators, so the ribbon's end facet returns exactly parallel unless the full stage combination is present, in which case it turns by a fixed angle. Random masks hide every individual fold, so a trusted adult's device learns only "parallel" or "turned". AI handles perception, the child supplies context and linking, and the adult responds. No message, recording or partial score leaves its source.

## Background & Prior Work
Existing tools detect grooming by reading conversations. [US20110178793A1](https://patents.google.com/patent/US20110178793A1/en) analyzes dialogue for predatory behavior. [SafeCircle](https://safecircle.tech/en/home) classifies locally and sends parents summaries. [TD Commons disclosure 11851](https://www.tdcommons.org/dpubs_series/11851/) describes multi-platform detection that recognizes returning adults by writing style. [Federated-learning work](https://ojs.aaai.org/index.php/AAAI/article/download/35005/37160) protects training data while detecting predators in ongoing chats. From recall, Roblox's Sentinel seeks early signals within one platform, and the Tech Coalition's Lantern program shares signals between companies.

The mathematical parts are also known: Barrington's group programs, Kilian's randomization, private simultaneous messages, and [rotation-product models of folded paper](https://www.researchgate.net/publication/229328475_Modelling_the_folding_of_paper_into_three_dimensions_using_affine_transformations). In the sources reviewed, none joins separately held grooming stages into one hidden, content-free test. That joint test is the contribution here.

## Competitive Landscape & Strategic Edge
Parental-monitoring vendors compete on how much they can see. Platforms compete on moderation inside their own walls. Industry signal sharing generally acts on accounts already considered suspicious. All three share a blind spot: they assume a pattern must be assembled somewhere before it can be recognized. This protocol inverts that assumption, because the pattern is evaluated without being assembled. Services do not disclose their suspicions to competitors, families do not receive transcripts, and the destination app need not cooperate, since the invitation to move is observable at the origin and by the child. That lowers the commercial, legal and social cost of taking part.

## Core Concept
**Why a developable sheet.** Paper bends without stretching, so every crease direction can be written in one flat coordinate system. When a strip is folded along creases with in-plane directions *uₖ* and fold angles *ρₖ*, the end facet's orientation is exactly the ordered product F = R(u₁,ρ₁)R(u₂,ρ₂)…R(uₙ,ρₙ). No metric correction is needed. Rotations do not commute, so a crease sequence can compute logic. Take creases at +45° (A) and −45° (B) to the strip's crosswise direction, folded in the order A(+90°), B(+90°), A(−90°), B(−90°). Folding only the A creases, or only the B creases, leaves the end facet parallel to the start. Folding all four turns it by 120°. This is a mechanical AND gate: either condition alone cancels itself. A 25 mm-wide paper strip with 60 mm crease spacing demonstrates it to families.

**Stage bits.** Four witnesses take part: the game service, the voice service, the messaging app and the child's phone. For each contact, each witness keeps four latched bits:

- **G:** one-sided gifts or favors from the contact
- **S:** the contact requests secrecy or asks who is supervising
- **M:** the contact proposes a more private channel
- **B:** the contact tests personal or sexual boundaries

Each bit records what the contact does to the child, net of similar child-initiated behavior, which reduces false alarms among peers. A latch stores only an expiry date (starting value: 90 days), so gradual grooming accumulates without retained content. Each service uses its existing moderation classifier, and encrypted messengers run theirs on the device.

**Human-AI teaming.** Work is divided by what each member can know.

- *AI perceives.* A calibrated stage probability of 0.80 or more sets the bit, and below 0.35 leaves it unset. Both are starting values to be tuned.
- *AI defers.* Between those thresholds the service leaves its bit at 0 and asks the phone to put a neutral question to the child, such as "Has this person asked to chat somewhere else?" Routine questions about random contacts are mixed in, so a question is not itself an alarm. The answer sets the child's own witness bit.
- *The child links.* When a friend appears on a second app, the child taps "same person". No cross-service identity matching is performed.
- *The adult responds.* The adult supplies judgment and conversation, not surveillance.

**Compiling the ribbon.** Two public formulas are evaluated, where each letter is the OR of that stage across all four witnesses:

- P1, pattern forming: M ∧ S ∧ (G ∨ B)
- P2, pattern advanced: M ∧ S ∧ G ∧ B

Both have 16 input bits and balanced depth 4. The compiler uses the 60-element icosahedral rotation group (A5), whose elements are true three-dimensional rotations. Let σ=(1 2 3 4 5) and τ=(1 3 5 4 2). Composed left to right, στσ⁻¹τ⁻¹=(1 3 2 5 4), another five-cycle, so commutators can be nested indefinitely.

1. A leaf outputs σ if its bit is 1, otherwise the identity.
2. AND is the commutator of two subprograms. Conjugation relabels the resulting five-cycle as required.
3. NOT multiplies the final layer by the inverse output cycle, and OR follows from De Morgan's law.

Each formula becomes 4⁴ = 256 layers. Each layer depends on one bit and selects one of two public rotations. Each of the 16 bits controls 16 layers, so each witness supplies 64. Every rotation is realizable as at most three creases along the two ±45° directions. The final product is exactly the identity (parallel) or a fixed five-cycle (a 72° or 144° turn, depending on labelling).

**Masking the folds.** The four witnesses, but not the adult's reader, derive a fresh seed each day through a group key agreement such as Messaging Layer Security (RFC 9420). The seed expands into uniformly random group elements m₁…m₂₅₅, sampled by rejecting 6-bit values of 60 or more, with m₀=m₂₅₆=identity. For layer *k*, the responsible witness sends:

hₖ = mₖ₋₁⁻¹ · gₖ(bit) · mₖ

Multiplied in order, the masks cancel and leave only the ribbon's end orientation. With ideal random masks, the transmitted folds are uniformly distributed among all sequences having that product, so an honest-but-curious reader learns nothing beyond the result. With a pseudorandom generator, the guarantee is computational.

**Daily operation.**

1. The phone assigns contacts to 32 slots in a fresh random order and privately tells each service only the slots of its own contacts.
2. Every witness fills all 32 slots, using zeros where it has no contact, so activity volume is hidden.
3. Witnesses encrypt their packets to the reader and the phone relays them. All parties delete the seed and packets after use.
4. The reader multiplies three independently masked copies and accepts a turn only if all three agree. A uniformly random corrupted product would falsely pass with probability 1/60³, or 1 in 216,000. Any other non-identity product signals an error.
5. At 6 bits per layer, one ribbon is 192 bytes. All 32 slots, two formulas and three copies total about 37 kB per day before encryption overhead.

**Response.** For P1, the slot number returns to the phone, which shows the child the contact, a turned ribbon and options: talk to the adult, contact a helpline, pause or block. The adult's display follows after 48 hours. For P2, the adult is notified immediately and the phone releases the contact's name. Explicit solicitation or imminent danger bypasses both and follows each platform's existing reporting duties.

## Physics & Logical Feasibility
The geometry is exact for zero-thickness facets joined by straight creases. Only the end facet's orientation is tested, not its position. The 256-layer ribbon is virtual, since a physical version would collide with itself. Only the four-crease demonstrator is intended for paper. Group arithmetic uses a 60×60 lookup table, so there is no rounding error, and each reading needs about 49,000 table lookups (256×32×2×3), which is trivial for a phone.

Critical assumptions are that witnesses follow the protocol, their seed stays hidden from the reader, and stage classifiers carry useful signal. The mathematics protects inputs but cannot repair poor ones. If the reader colludes with any seed-holder, that day's bits become recoverable, so daily deletion and organizational separation are essential.

## Implementation Readiness & Key Constraints
The components exist: moderation classifiers, group key agreement, secure phone key storage and simple table arithmetic. An estimated 18–24 month human-team roadmap is:

- **Months 0–5:** open specification, reference library, formal proof and external cryptographic audit
- **Months 4–10:** stage-bit adapters for one game, one voice service and one messenger, with child-centered question design
- **Months 9–18:** simulated conversations, then an ethics-approved, consented pilot
- **Months 18–24:** threshold revision, second audit and public release

An estimated budget is $6–8 million: roughly $2.5M engineering, $1.5M integrations, $1M security review, $1.5M pilot and safeguarding, with the balance as contingency. The main dependency is persuading at least one game service to emit stage bits. The hardest technical task is calibrating classifiers consistently across text and voice.

## Utility & Purpose
The problem statement cites a reported 1.4 million US online-enticement reports in 2025, up from about 546,000 in 2024 (supplied figures, not independently verified here). Families currently choose between isolating children from friends and learning too late. This protocol offers a third option: children keep their friendships and private conversations, while a cross-app pattern can surface before harm escalates. Immediate beneficiaries are children who play online, caregivers without technical expertise, and helplines. Smaller studios also benefit, because they can contribute useful safety evidence without building an investigation unit or receiving other companies' data. An immediate use case is a game friend who sends gifts, requests secrecy and suggests a private app.

## Potential Applications & Impact
The first application is an open safety component for consoles, game launchers and phone family settings. The same ribbon compiler could test other multi-stage harms whose fragments sit in different places, including sextortion, romance fraud, coercive recruitment and elder financial abuse. Each needs its own validated formula and governance.

As an enabling technology, it gives entertainment platforms a common interface: contribute a few bits, never content. Researchers could compare detection formulas publicly without pooling children's chats. The longer-term effect could be a changed policy debate, in which "detect early" no longer automatically means "collect more". The foldable demonstrator also makes a cryptographic guarantee inspectable by children and parents, which may support more meaningful consent.

## Market/Adoption Feasibility (If Applicable)
Running costs should be low because the protocol reuses existing classifiers and moves only tens of kilobytes per child per day. Adoption can be incremental: one game service plus the child's phone already forms a useful pair, with absent witnesses represented by zero bits from a neutral stand-in. Open publication removes licensing barriers, and a conformance test suite would let small studios integrate confidently. Incentives include growing child-safety obligations and parental trust. Barriers include competitive caution, operating-system restrictions, liability concerns and uneven voice moderation. Console makers and family-safety programs are the most practical early distributors because they already manage child accounts and guardian relationships.

## Risk & Counterarguments
Peers also exchange gifts, secrets and new chat handles. If the per-contact false rates were 10% for M, 3% for S and 10% for G∨B, and independent, 30 contacts would yield about a 0.9% false-alert chance per window. Correlation could make this many times worse, so pilot measurement is mandatory. Groomers may avoid a stage or coach children's answers, and a "parallel" result must never be presented as proof of safety. A trusted adult may be the abuser, so children need a helpline-reader option. The 48-hour delay is software policy, not cryptographically enforced. Child-data law, consent, encrypted-messaging concerns and mandatory reporting require jurisdiction-specific review.

## Open Questions & Future Research Directions
Which stage formulas best separate grooming from close friendship across ages, languages and neurotypes? Order-sensitive formulas deserve study, although grooming stages do not always follow a fixed sequence. Further cryptographic work should address malicious witnesses, reader collusion and cumulative leakage from daily results. Designers should test whether children understand the turned ribbon as an invitation to talk rather than an accusation. Another question is how reliably children link the same person across apps, and whether missed links can be reduced without identity tracking. Finally, shorter group programs or other secure-computation methods should be benchmarked against the 256-layer version for auditability, bandwidth and failure detection.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis, not new group theory. The closest application art is [TD Commons 11851](https://www.tdcommons.org/dpubs_series/11851/) and [SafeCircle](https://safecircle.tech/en/home); the closest geometric art is the [affine model of folded paper](https://www.researchgate.net/publication/229328475_Modelling_the_folding_of_paper_into_three_dimensions_using_affine_transformations). Barrington, Kilian and Feige–Kilian–Naor supply the cryptographic foundations. New relative to these is the specific combination: separately held, latched grooming stages compiled into commutator creases on a developable ribbon, masked fold by fold, with classifier uncertainty routed to the child as an independent witness and only end-facet orientation revealed. The searches surfaced no such mechanism, but only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
**From recall:**
- Barrington (1989), bounded-width branching programs
- Kilian (1988), founding cryptography on oblivious transfer
- Feige, Kilian & Naor (1994), minimal model for secure computation
- RFC 9420, Messaging Layer Security
- Roblox Sentinel; Tech Coalition Lantern

**Prior art searched:**
1. "privacy-preserving online grooming detection across multiple platforms secure multi-party computation or federated learning, stage signals without sharing messages"
   - [AAAI federated predator detection](https://ojs.aaai.org/index.php/AAAI/article/download/35005/37160)
   - [Chehbouni et al.](https://openreview.net/pdf?id=M84OnT0ZvDq)
2. "patent detect child grooming across multiple applications on device risk score alert parent without revealing message content cross-app contact"
   - [TD Commons 11851](https://www.tdcommons.org/dpubs_series/11851/)
   - [SafeCircle](https://safecircle.tech/en/home)
   - [US20110178793A1](https://patents.google.com/patent/US20110178793A1/en)
3. "origami crease rotations SO(3) group product Barrington branching program Kilian randomization secure computation folded paper strip private simultaneous messages"
   - [Affine folding model](https://www.researchgate.net/publication/229328475_Modelling_the_folding_of_paper_into_three_dimensions_using_affine_transformations)
   - [Slender origami](https://arxiv.org/pdf/1808.00626)
   - [Origami encryption](https://europepmc.org/api/getPdf?pmcid=PMC13524029) (shared-key, not joint computation)
   - [US 11269621](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11269621) (Barrington-based obfuscation)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/fold-closure-ribbon-protocol-that-detects-cross-app-grooming-without-recording-any-childs-chats)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-fold-closure-ribbon-protocol-that-detects-cross-app-grooming-without-recording-any-childs-chats)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-fold-closure-ribbon-protocol-that-detects-cross-app-grooming-without-recording-any-childs-chats)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Fold-Closure-Ribbon-Protocol-That-Detects-Cross-App-Grooming-Without-Recording-Any-Childs-Chats.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Fold-Closure-Ribbon-Protocol-That-Detects-Cross-App-Grooming-Without-R.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Fold-Closure-Ribbon-Protocol-That-Detects-Cross-App-Grooming-Without.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/7gE0qTaqLuK0V8htx7dpxupIOXXxwMe8QwL09PmnyZg)
- [View Implementation Guide on Arweave](https://arweave.net/_x6nc5gUeNc8qGJe3GK0LcQ6VSNcF0-uyNrEcRXPJRE)

**Suggested Citation:**
> Unpatentable.org (2026). *Fold-Closure Ribbon Protocol That Detects Cross-App Grooming Without Recording Any Child&#8217;s Chats.* Defensive Publication Series.
> https://unpatentable.org/innovation/fold-closure-ribbon-protocol-that-detects-cross-app-grooming-without-recording-any-childs-chats

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Gaming Innovations",
  "published": "2026-12-26",
  "arweave_main_tx": "7gE0qTaqLuK0V8htx7dpxupIOXXxwMe8QwL09PmnyZg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "_x6nc5gUeNc8qGJe3GK0LcQ6VSNcF0-uyNrEcRXPJRE",
  "value_unlocked": "$6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
