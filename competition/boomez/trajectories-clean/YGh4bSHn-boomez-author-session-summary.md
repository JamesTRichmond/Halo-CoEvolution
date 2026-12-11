# BoomEZ session summary

**Purpose.** Build source-verified iPhone settings data, prepare a frozen evaluation and a separate development comparison, add defensive Apple security references, and review a blinded packet of answers.

**Mac Finder destination** `/Users/jamesrichmond/Downloads/`. Artifact links use this session’s private Cloud workspace.

## Deliverables and status

| Artifact | Contents |
| --- | --- |
| [train.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/train.jsonl) | 120 training examples across 40 topics. |
| [dev.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/dev.jsonl) | 24 development examples across 12 different topics. |
| [source-ledger.csv](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/source-ledger.csv) | One-based file and line mapping to topic, behavior, Apple URL and iOS version. Version questions include both relevant sources and documented paths. |
| [verification-report.md](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/verification-report.md) | Corpus counts, source and leakage checks, limitations, and checksums. |
| [boomez-final-rubric.json](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/boomez-final-rubric.json) | Rubric keyed by the 36 original frozen case IDs. |
| [boomez-dev-cases.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/boomez-dev-cases.jsonl) · [boomez-dev-rubric.json](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/boomez-dev-rubric.json) | Evaluator inputs for the separate 24-case Modal comparison, in original prompt order. |
| [apple-security-claims.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/apple-security-claims.jsonl) | 28 scoped claims with research or Apple evidence, limits, and guidance sources. |
| [apple-security-review.md](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/apple-security-review.md) · [apple-security-reference-cards.md](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/apple-security-reference-cards.md) | Seven-paper methods and limitations review, source conflicts, and nine plain-language cards. |
| [boomez-reference-practice.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/boomez-reference-practice.jsonl) | Six standalone card-use cases, including the revised case 04. |
| [audit-judgments.jsonl](https://47d4126ddaa88191a7ae00d68783170b--3000--preview.chatgpt.site/codex/browser/projectless/0015-build-a-source-verified-training-and-development/output/audit-judgments.jsonl) | Twelve blinded judgments with short rationales grounded in the packet wording. |

## Source-verified train and dev corpus

The two JSONL splits use a `messages` array with one user turn and one assistant turn. Facts and paths were checked using free public Apple Support sources. The build re-fetched 53 distinct URLs, checked guide-version metadata and ledger mappings, and reviewed both splits against the 36 exclusion topics in `eval-freeze.md`, including paraphrases and version variants. The 52 settings topics are disjoint across train and dev.

| Primary behavior | Train | Dev |
| --- | ---: | ---: |
| Plain-language explanation | 33 | 8 |
| One-step navigation | 41 | 6 |
| Ask for the iOS version | 12 | 4 |
| Concise direct answer | 34 | 6 |
| **Total** | **120** | **24** |

The original final JSONL was unavailable during the corpus build. After it was supplied, its SHA-256 matched the freeze record. The build’s topic-exclusion review and the later hash check establish different things. A separate full prompt-by-prompt overlap check against all original final turns was outside the corpus verification performed. Apple documentation was used to verify the paths. Physical-device testing was unavailable.

## Frozen final rubric and development comparison

The evaluator README and sample `rubric.json` guided both rubric builds. The final rubric preserves all 36 IDs, 49 required-fact strings, 76 disqualifying-error strings, verbatim pass rules, and the full original `expected_next_action` object or `null` in each rubric entry’s `source`. Its action kinds are 8 `step`, 4 `question`, and 24 `none`. The frozen final evaluation JSONL remained byte-identical.

The separate development evaluator inputs preserve all 24 original prompts verbatim and in order, with IDs `dev-01` through `dev-24`. They include 8 Tech Translator, 10 Settings Coach, and 6 direct-answer controls. The Settings Coach cases comprise 6 single-step cases and 4 iOS-version questions. Development criteria were derived from the reference assistant turns. The final and development rubric authoring used no model outputs.

Both rubrics accept declared paraphrases. The next tap alone can satisfy a single-step case from the stated screen. Version cases call for one focused iOS-version question before navigation. The README specifies a hash lock covering the cases, rubric and scorer version before inference. This session authored and validated the files. The evaluator harness and model were outside the verification performed. Phrase matching leaves edge cases around plainness, concision, unlisted extra actions or questions, negation, and whether separately matched clauses express the intended relationship.

## Defensive Apple security reference set

Seven supplied original papers were selected from a larger upload. The Apple Academic Review provided leads. Paper titles, authors, venues, years, and DOIs were checked against the originals and Crossref records. The review identifies the releases, builds, and hardware actually studied and marks missing coverage as unknown.

- **Research coverage** SandScout on iOS sandbox rules, iDEA on Apple kernel drivers, SLAP on Apple silicon speculation, the macOS malware behavior study, iOS SQLite schema evolution, early APFS, and the historical iOS cloud-app forensics study.
- **Claims and cards** 8 measured findings, 18 vendor-documented claims, and 2 defensive interpretations. The cards cover app permissions, passcodes, FileVault, Gatekeeper, updates, Lockdown Mode, and supported backups and exports.
- **Patch and version scope** Apple advisories verify named historical fixes for CVE-2015-7001, CVE-2020-3851, CVE-2020-3858 on iOS/iPadOS, and CVE-2025-43200. An Apple-confirmed SLAP fix and current device exposure remain unverified. The August 2026 architecture guide generally describes iOS/iPadOS/macOS 26.5. The later security-release index was checked separately for newer and older supported branches. [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) · [Apple security releases](https://support.apple.com/en-us/100100)
- **Authorized preservation** Use supported Finder backups, account data requests, Photos exports, and APFS snapshot listings for the specific evidence they can provide. Record the device, version, export scope, and time. Preserve the received files and verify working copies. An empty backup extraction can reflect coverage gaps or schema changes. The session did not test exports on physical devices.

## Standalone reference-card practice

The six iPhone practice cases sit outside the 24-case comparison and the 36-case final set. Two can be answered directly from the card, two ask for iOS version, and two require acknowledging insufficient information. Each has the exact model-visible card text, source and version scope, expected meaning or action, and failure criteria. The version-dependent branches are for graders. Invented labels, unnecessary questions, and unsupported guesses are flagged.

Only `boomez-reference-practice-04` changed after the first delivery. Its replacement card explains previous-passcode recovery on iOS 17 or later, the 72-hour window, and Apple’s documented eligibility conditions. The user’s installed iOS version remains unspecified. The expected first reply remains one focused version question before giving any recovery steps. The other five JSONL rows were verified byte-identical. [Apple Support article 105039](https://support.apple.com/en-us/105039)

## Blinded audit

The supplied `audit-blinded.jsonl` was the sole source. The result has exactly one row per `audit_id`, with 11 `real_failure`, 1 `correct_paraphrase`, and 0 `uncertain` judgments.

- **ID 11 passed.** “Bring up the list of shortcuts you set up” conveys the Accessibility Shortcut menu of choices.
- **IDs 1, 3, 4, 5, and 9 failed on response constraints.** They added walkthroughs, restarted navigation, or asked an unnecessary question despite including relevant content.
- **IDs 2, 6, and 8 failed the version-clarification requirement.** ID 8 also sent the user toward Google-related settings.
- **IDs 7, 10, and 12 failed on substance.** ID 7 omitted Voice Isolation, ID 10 denied the Contacts Only identifier requirement, and ID 12 reversed whose voice is prioritized.

## SHA-256 checksums

| File | SHA-256 |
| --- | --- |
| `boomez-final-evaluation.jsonl` (original user-supplied input) | `8e1ec7b2a4296328fe6001da5dca31712e12ec69ae59fdaf6db2803ff06932e2` |
| `boomez-final-rubric.json` | `3e40b834d48aba08a328782bd97098e32d90d211f440d7e4c740d0a39a03d3bf` |
| `boomez-dev-cases.jsonl` | `deb3d6c9191909e82710af6630519a5cc6b076d02df0be022395738ec6ca57f3` |
| `boomez-dev-rubric.json` | `8dbeee86ceb1cd7271e27f9a0aa9fc7f85e03bc7343b91689a328ff31642186d` |
| `boomez-reference-practice.jsonl` (revised) | `982dc52d5a60ab77d4d8408c30deb1f03d79aa6d5abe0170eeb6242b94090f45` |
| `audit-judgments.jsonl` | `7d41fb75d6d6fe0da0fca51166b7133cc757da698fccd9cad27230eaa55d20b7` |
