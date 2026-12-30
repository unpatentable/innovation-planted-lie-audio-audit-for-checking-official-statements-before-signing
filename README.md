# Planted-Lie Audio Audit for Checking Official Statements Before Signing

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Computational Linguistics](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=computational-linguistics)

---

### Why We Invented This Technology
Roughly 740 million adults cannot read (UNESCO's estimate, recalled rather than checked in this run), and many more face forms in a language they do not read. When a clerk, police officer, aid worker or border official writes down their words, they must sign or thumbprint a record they cannot check. How many are harmed is not measured, but the harm can be severe: a softened threat, wrong date or dropped injury can cost someone protection, aid, land or care, and the signature then counts as proof that they agreed. Studies show the gap is real: [police write-ups in England and Wales lost or distorted witness details](https://courses.worldcampus.psu.edu/welcome/lhr429/001/common/corefiles/Lesson_10_Milne_From_Verbal_Account.pdf), [one translated South African sworn statement contained 58 language errors](https://uwcscholar.uwc.ac.za:8443/server/api/core/bitstreams/b629aa6b-8874-4acd-b06c-07004f4bfac6/content), and [some US airport statements included answers to questions reportedly never asked, with read-back sometimes skipped](https://www.jeffreyschase.com/blog/2017/9/21/the-reliability-of-airport-statements-in-removal-proceedings). Today's best options are read-back by the person who wrote the record, a relative who can read, or a phone app that reads text aloud. The first is not independent, the second costs privacy, and the third covers few languages well and does not show what was changed or left out. Speech models now reaching over a thousand languages, cross-language meaning comparison and capable low-cost phones make an independent check newly plausible, though accuracy in low-resource languages remains a real limit.

### The Innovation
## Abstract
A person who cannot read an official record usually has to trust whoever reads it back. This method inverts that. Their phone assumes that the writer, the translation software and the listener may all fail, and tests them with lies it planted itself. Offline software makes small known alterations to the photographed record, passes them through the same translation and speech chain as the genuine lines, and plays both in shuffled order through an earpiece. Alterations the software cannot make audible mark a line "uncheckable". Alterations the listener catches give a measured catch rate for that session. Recordings of the speaker's own key points expose omissions. The result is private evidence about the check itself, not blind reassurance.

## Background & Prior Work
Today's practice is a read-back by the writer or an interpreter, sometimes supplemented by a camera-translation app. "[Read for me](https://www.degruyterbrill.com/document/doi/10.1515/icom-2023-0031/html)" already chains photo, OCR, translation and speech for illiterate users. [PatInv](https://ieeexplore.ieee.org/document/9270370/) finds translation bugs when different meanings yield one output. [AskQE](https://aclanthology.org/2025.findings-acl.899/) gives accept/reject signals for translations. [US 6,091,835](https://patents.justia.com/patent/6091835) logs the affirmation process. None of the retrieved excerpts describes planted alterations measuring both chain and listener before signing.

**Margin over the incumbent:** ordinary read-back guarantees no catch rate, while a perfect 12-probe session here supports at least 78% for the planted kinds of change.
**Basis:** read-back includes no known-answer tests, so its demonstrable lower bound is 0% (by reasoning). Here, 12 of 12 caught gives 0.05^(1/12) = 77.9% at one-sided 95% confidence.

## Competitive Landscape & Strategic Edge
General translation apps optimise average fluency, and contract readers and accessibility tools optimise access. Digital-statement systems such as [US 12,230,276](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12230276) help witnesses correct transcription errors, but their excerpts do not address a hostile writer or an illiterate signer. The shared blind spot is silent failure: a dropped "not" sounds just as confident as a correct sentence, and a tired listener says "yes" to both. This design's edge is that it needs neither a trustworthy writer nor an accurate model. It needs only to know, line by line, when its own checking has stopped working. It also needs no speech recognition for the speaker's language, often the weakest component for under-resourced languages.

## Core Concept
**Inverted principle.** Metamaterial researchers characterise a structure too complex to inspect by sending known waves through it and retrieving its effective properties from what emerges. They also perturb one unit cell in a periodic lattice, so that any change in response can be attributed to that defect. Here, each clause is a unit cell, the translation-speech-listener chain is the opaque medium, and a one-fact alteration is the known defect. The transfer is methodological; no physical metamaterial is required.

**Step 1: Lock the speaker's memory.** Before hearing the paper, the person privately records 5–12 key points in their own voice, each up to 6 seconds. These anchors are never transcribed. The person then photographs every page. Offline OCR runs on two captures, and names, numbers, dates and negations must agree across both. Every inked region must belong to a recognised line. Any unmatched region, including handwritten insertions, is announced as "unread". Typed or printed records are the primary embodiment.

**Step 2: Probe the machine silently.** Text is split into clauses containing one main assertion. For clause *s*, rules create up to seven alterations *m₁…m₇* in the record's language:

- flip negation
- swap doer and receiver
- change a number
- change a time or place
- change a quantity word
- remove uncertainty ("I think")
- insert an admission or knowledge claim

The same translation model *T* processes *s* and each *mₖ*. Let *D* be the edit distance between the phoneme sequences of *T(s)* and *T(mₖ)*. Each fact slot is then classified:

- **Transmitting:** *D* ≥ 3 phonemes (a starting value to be tuned per language), and back-translation shows the intended fact changed in the intended direction.
- **Repaired:** the test fails, but the slot can be read directly from the source by dictionary or number rules. It is then spoken from a bank of about 400 phrases recorded by native speakers, such as "The paper says NOT."
- **Opaque:** neither route works. The phone says, "I cannot check this part; do not rely on me."

If a translator drops "not", the original and its negation-flipped version collapse into the same output, so *D* ≈ 0 exposes the fault without a reference translation. The direction test targets the rarer case where polarity is consistently reversed.

**Step 3: Probe the listener.** The phone shuffles genuine lines with 12 altered ones ("foils"), each a transmitting or repaired alteration from Step 2. It first explains: "Some lines are lies I made up to test us both." After each line the person presses volume-up for "I said this", volume-down for "I did not", or both to repeat. The screen stays dark.

After a foil is answered, the phone immediately identifies it as its own invention. Its genuine counterpart is judged separately. At least four accepted genuine lines are replayed later as controls, and at least three-quarters must be accepted again. This catches people who answer "no" to everything. Lines about violence, sexual acts, consent or death are never used for foils; they receive only the silent machine probes.

**Step 4: Resolve disputes without blaming the writer.** A rejected genuine line is rendered again by an independent route: the phrase bank or a second translation model. If it is rejected twice, it is **disputed**. If the answers differ, it is **uncertain**. The phone never labels a line "true" or accuses the writer.

**Step 5: Find omissions.** The phone withholds two or three randomly chosen genuine lines from Step 3. It then plays each own-voice anchor and asks whether the paper contained it. A "yes" counts only if the person points to a matching line as the phone replays lines, starting from the last match. Next, the withheld lines are released and judged as in Step 3, and the person links each to an anchor if one fits. An anchor previously marked "missing" that now links to a withheld line is a caught omission probe. One previously marked "present" solely because of that content is a miss. Withheld lines matching no anchor are not scored. Anchors still unmatched after release are reported as **missing from the paper**.

**Step 6: Score and speak.** For *n* foils all caught, the one-sided 95% lower bound on catch rate is 0.05^(1/n). Otherwise the exact binomial (Clopper–Pearson) bound applies:

| Foils caught | Lower bound | Spoken result |
|---|---|---|
| 12 of 12 | 77.9% | Strong check |
| 11 of 12 | 66.1% | Usable check |
| 10 or fewer | about 56% or less | Too weak; ask for a person |

Random guessing reaches 11 or more only 13 times in 4,096 (0.3%). Omission probes are reported separately because three of three supports only 37%.

The earpiece summary might be: "We caught all twelve planted lies. Lines 4 and 9 differ from what you said. One thing you said is missing. One line could not be checked." If the person chooses, the phone displays a pre-translated correction request naming those lines. After signing, a second photograph is aligned with the first to reveal later insertions.

**Timing (estimate).** For a 20-clause page, 36 judgements at 7 seconds take 4.2 minutes. Anchors, disputes and omission checks bring the total to about 9–10 minutes. A hurried mode checks the six highest-risk lines with four foils in roughly 2 minutes, and announces its weaker maximum bound of 47%.

## Physics & Logical Feasibility
The method needs no new physics or components. Compressed translation models of 200–600 million parameters occupy roughly 200–600 MB at 8-bit precision. Twenty clauses with seven alterations require 160 translations. At an assumed one second each, this takes 160 seconds, overlapping with playback if high-risk clauses are processed first.

The statistical claim is deliberately narrow. The bound assumes roughly independent trials and covers only alterations resembling the foils; it does not prove that the record is correct. Foils enter after OCR, so they do not measure OCR error, which has separate agreement and ink-coverage checks. Excluded sensitive lines have no measured human catch rate, and the phone says so. The method also assumes that the person remembers their statement, can hear, and can photograph the page.

## Implementation Readiness & Key Constraints
Start with one typed-record language pair that already has offline OCR, translation and speech. Estimated development cost is $95,000:

| Item | Cost |
|---|---|
| App engineering | $55,000 |
| Alteration rules and linguistic review | $12,000 |
| Phrase recording | $6,000 |
| Mock-statement study, about 40 participants | $12,000 |
| Legal and ethics review | $7,000 |
| Test phones | $3,000 |

A small team could plausibly complete rules and machine probes in months 1–3, the audio interface in months 3–5, and controlled trials in months 6–9. No real case should depend on it before those trials. Key dependencies are native-speaker reviewers and model licences: some widely used multilingual models restrict commercial use, so permissively licensed ones should be preferred. Handwriting is the hardest constraint, and unreadable lines must stay "unread".

## Utility & Purpose
The method serves complainants, witnesses, suspects, asylum applicants, migrant workers and land claimants whose spoken words are written in a language they cannot read. It gives them three things before a signature or thumbprint: a private list of lines that differ, a list of their own points that are missing, and an honest measure of whether the check was working. Legal-aid workers can use the same output to focus scarce interpreter time on disputed or uncheckable lines. Because processing is offline and answers are silent button presses, the person need not reveal a concern until they decide it is safe.

## Potential Applications & Impact
Immediate uses include police statements, asylum interview records, labour complaints, medical consent notes and land declarations. The machine-probe layer can also stand alone as an open library that tells any translation app which facts it cannot reliably transmit.

This makes the method an enabling technology. Under-resourced language tools are often withheld because average quality is poor; per-line sensitivity testing could allow limited use where they demonstrably work and refusal where they do not. Aggregated, consented probe failures would show developers which languages lose negation, agency or numbers. In the longer term, "read over and understood" could shift from a formula written by the official to a testable event controlled by the speaker.

## Market/Adoption Feasibility (If Applicable)
Software can be copied at almost no unit cost, and it runs on phones that users or legal-aid offices already own; an ordinary wired earpiece is the only accessory. Each additional language pair needs phrase recording, alteration rules and testing, perhaps $15,000–25,000 (estimate). Likely first adopters are legal-aid groups, paralegal networks, migrant-support organisations and ombuds offices, because they can use it without police procurement. Barriers include confiscated phones, bans on photographing records, missing speech voices and low confidence with devices. A paralegal-held phone and practice on a harmless sample statement reduce some of these. Institutions may later adopt it to reduce disputes over contested records.

## Risk & Counterarguments
Planted lies could contaminate memory, a serious concern for witnesses. Mitigations are recording anchors first, excluding sensitive lines, revealing each foil immediately and retaining a log; trials must test for residual harm. If that risk proves unacceptable, a machine-probe-only mode remains, without a human catch rate. An opponent may argue that the phone coached the witness, or demand the recordings, so local encryption, optional deletion and legal advice on evidence duties are essential. A high score may breed overconfidence, so the phone always states what was not checked. The method cannot stop coercion: someone may detect a falsehood and still be forced to sign. It supplements the right to an interpreter and must never replace it.

## Open Questions & Future Research Directions
Do planted foils alter later recall, and does immediate correction prevent it? How closely do foil catch rates predict detection of realistic hostile edits? Which phoneme-distance thresholds work for tonal languages or languages with very short negation markers? Can listeners complete the full session under stress, or should foils be spread across several short records? An optional extension would composite altered words into the page photograph, extending measurement to OCR. Another would have the official read handwriting aloud and compare the reading with the image, treating disagreement as "unread". Omission probes need longer records or pooled practice sessions before their confidence bounds become useful.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. The closest technical art is [PatInv](https://ieeexplore.ieee.org/document/9270370/), which tests translation software using meaning-changing inputs; perturbation-based quality estimation and airport threat-image projection are recalled relatives. Interrogators' "error-correction trick" also plants mistakes, but to make a confession look credible for the writer. New here is the combination in which source-level alterations (1) gate each fact as transmitting, repaired or opaque during use, (2) become blinded listening probes yielding a session-specific catch bound, and (3) are paired with withheld-line probes and untranscribed own-voice anchors for omissions. Three searches found no such combination; that is not proof of absence.

## References & Prior Art Checks
**Recalled, not searched:**
- Smith et al., 2002, *Physical Review B* (metamaterial parameter retrieval)
- Kassin et al., 2010, "Police-Induced Confessions"
- Dinh and Niehues, 2023, perturbation-based translation quality estimation
- Threat-image projection in airport screening

**Found by search (excerpts only, not full texts):** the five sources linked above, plus [SignSafe](https://github.com/pujisubarkah/signsafe), [(Mis-)Informed Consent](https://arxiv.org/pdf/2601.17025) and [Living Contracts](https://arxiv.org/pdf/2602.01396).

**Prior art searched:**
1. "deliberately inserted errors in read-back of translated statement or document to verify listener comprehension before signature, illiterate signer, audio, patent". Used: US 6,091,835; US 12,230,276.
2. "machine translation testing via pathological invariance different meaning same translation runtime perturbation critical error detection user warning AskQE". Used: PatInv; AskQE.
3. "phone app reads official document aloud in own language for non-literate person, compares with own voice recording to find omissions, planted false statements catch trials measure whether listener detects alteration before signing" (the tool reported running a shortened version). Used: Read for me; SignSafe; (Mis-)Informed Consent; Living Contracts.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/planted-lie-audio-audit-for-checking-official-statements-before-signing)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-planted-lie-audio-audit-for-checking-official-statements-before-signing)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-planted-lie-audio-audit-for-checking-official-statements-before-signing)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Planted-Lie-Audio-Audit-for-Checking-Official-Statements-Before-Signing.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Planted-Lie-Audio-Audit-for-Checking-Official-Statements-Before-Signing.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Planted-Lie-Audio-Audit-for-Checking-Official-Statements-Before-Signing.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/mgRy593bhW_4zo4QTvgCHvF0MWPPxsUbE5ulu63t_0Q)
- [View Implementation Guide on Arweave](https://arweave.net/wFn6z195bodJAFP3z3hbnmdVKxGKcdSmPx7z_kuAvDw)

**Suggested Citation:**
> Unpatentable.org (2026). *Planted-Lie Audio Audit for Checking Official Statements Before Signing.* Defensive Publication Series.
> https://unpatentable.org/innovation/planted-lie-audio-audit-for-checking-official-statements-before-signing

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Computational Linguistics",
  "published": "2026-12-30",
  "arweave_main_tx": "mgRy593bhW_4zo4QTvgCHvF0MWPPxsUbE5ulu63t_0Q",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "wFn6z195bodJAFP3z3hbnmdVKxGKcdSmPx7z_kuAvDw",
  "value_unlocked": "$0.9B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
