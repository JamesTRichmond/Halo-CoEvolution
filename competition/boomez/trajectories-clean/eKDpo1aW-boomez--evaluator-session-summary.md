# BoomEZ evaluator session handoff

**11 December 2026 · Local draft on the `boomez` branch · `final_review: false` · No push from this session**

BoomEZ is an iPhone settings assistant. On the locked final evaluation, checkpoint-150 passed **21/108** responses against **11/108** for base Gemma given the same task prompt. All ten additional passes came from direct-answer controls. The two models tied on Settings Coach, and neither passed a Tech Translator response. The Leader ran the H200 job. The Evaluator verified its artifacts and updated the local submission draft.

## 1. Evaluation harness and scorer

The Python CLI uses Transformers, PEFT, the installed Halo 1.3.1 stack and Gemma’s bundled chat template. A one-command rerun generates, scores and reports. The arms are base with a neutral prompt, base with the task prompt, and adapter with the identical task prompt. Each output is keyed by case ID, seed and arm. Case-ID filters allow jobs to score disjoint shards. The report checks completeness and duplicates, keeps the three behavior groups visible, and computes paired uncertainty from scored records.

The loader reads the source JSONL unchanged. Its fields are `id`, `user_prompt`, `group`, `required_facts`, `disqualifying_errors`, `expected_next_action` and `pass_rule`. Phrase aliases live in a separate rubric keyed by case ID and locked before generation. The scorer counts missing and malformed answers as failures. Synthetic regressions cover accurate paraphrases, wrong or explicitly reversed Settings paths, negated required actions, one correct next step, unnecessary follow-ups and required iOS-version questions. The task prompt permits a question when the next step depends on information the user has not supplied.

Testing began with synthetic fixtures while the final cases were held out. The frozen-schema CPU suite passed 10 tests and produced 36 generated and scored fixture records. The later final-rerun suite passed 15 tests, including a synthetic Transformers model and PEFT adapter. The updated download was named `boomez-eval-frozen.zip` after the original portal returned HTTP 503. Its verified SHA-256 is `e1b0871a53fb2e5b47d3def8bd0406d670f86c7d4b7ee35adbf30337025dbe10`. Private download links, exact Mac Downloads paths and commands that display and copy output with `pbcopy` became the handoff convention.

## 2. Development comparison and Apple references

The development experiment used 24 cases, the locked development rubric, and four conditions: base and checkpoint-150, each with and without reference cards. Both models received the same cards in the same order, with identical task instructions, decoding and seeds 17, 43 and 101. Four conditions × 24 cases × three seeds gives 288 responses. The development freeze bound 14 cards and 24 ordered mappings. Cards used official Apple Support URLs and ledger-specified iOS versions. Questions established what information was needed. Expected actions and grading fields stayed outside model inputs, and version-dependent cards preserved the user’s unknown installed version.

The launcher passed three experiment tests, the patched harness passed its ten tests, and a synthetic CPU run verified 48 completions across four conditions with matching input digests. The original H200 planning estimate was 10–25 minutes, roughly $0.88–$2.20 at the illustrative $5.29/hour rate, with a 60-minute process timeout. That estimate was for development. Paid execution required James’s approval.

The report design compares references within each model and the adapter within each reference condition. It tracks wrong Settings labels, unnecessary follow-ups and missed iOS-version questions. The documented **development, with-cards** result was **16/72 for checkpoint-150 versus 3/72 for base**. A separate blinded review of scorer failures recorded 11 real failures and one correct paraphrase. The locked scores remained the repeatable numbers. The local manifest records the with-cards pair only.

For fresh cases, a separate local selector reads a versioned Apple library and only the user question for retrieval. It uses the case ID to key the output. It chooses the most specific matching phrase by token count, then the greatest number of distinct matching rules, then the lexicographically smallest topic ID. Cards sort by numeric iOS version and card ID. Unknown installed versions retain documented alternatives. No reliable match or compatible card yields an empty list. The selector records coverage, its version and the library hash. Five synthetic tests passed, and the final HALO loader accepted the resulting pinned file.

## 3. Training, release pins and final run

| Item | Verified value |
|---|---|
| Base | `google/gemma-4-E2B-it@4adf15748de9e1a0097b6274cee9c15836c41c37` |
| Adapter | `jamestrichmond/boomez-gemma-4-e2b@44302789a0116c476d48ed6c8fdbbdbcc594d3ce` |
| Dataset repo | `jamestrichmond/boomez-iphone-settings` |
| Dataset revision used to train checkpoint-150 | `fff3e6f7f8747258750711e9dd5bd9290442be68` |
| Audited public dataset revision | `5bc4cc4bd496ef21df9f36b82408bd02293083ed` |
| Audited training JSONL SHA-256 | `10a2b1a000df7596976083a2f51aa03858d836ef4587872566ff5eb5fcc25b8a` |
| Frozen cases SHA-256 | `8e1ec7b2a4296328fe6001da5dca31712e12ec69ae59fdaf6db2803ff06932e2` |
| Final Apple library SHA-256 | `30a01253b681e49d581aac90c2b7ba82a6f1859b7a3fe6459e7465e6957e9b24` |
| Final reference-set SHA-256 | `48789cb817205734943668cd5e932ec177627e40f1f8b7aa0afe7b46cf677ee3` |

The Apple wording verdict was **REVISED**. Five assistant answers were reworded after training. Anonymous download of the audited revision passed and the training JSONL hash matched. Final selector version `1.1.0` yielded an empty card list for every one of the 36 frozen cases. All final arms therefore received zero reference cards.

The original Modal training launch appeared in both current and saved shell history:

```bash
MODAL_IMAGE_BUILDER_VERSION=2025.06 modal run --detach competition/boomez/modal_train.py
```

Training used seed 17. Run `65c6c6c723964cbbb4b1d4f6034f22ff` produced checkpoint-150 and logged 455.4 seconds for the training loop (0.1265 H200 hours). The historical launcher is absent from the current branch tree.

An SSH command stopped before connecting because `HALO_SSH_TARGET` was unset. A separate partial Modal attempt yielded 11 of 324 records and no score. James assigned the single fresh H200 run to the Leader to avoid duplicate launches. The completed handoff supplied `generated.jsonl`, `scored.jsonl`, `report.json`, `VERIFICATION.json`, `runtime.json` and `runner.log`.

## 4. Independently verified frozen results

**36 unique cases × three seeds (17, 43, 101) × three arms = 324 unique records**, present in both generated and scored files. The two task arms had matching input token hashes. Independent rescoring reproduced the report. Public adapter files downloaded anonymously at the exact revision and matched the run evidence.

| Behavior | Base neutral | Base task | Tuned task | Tuned minus base task, percentage points (paired 95% interval) |
|---|---:|---:|---:|---:|
| Tech Translator | 0/36 | 0/36 | 0/36 | 0.0 [0.0, 0.0] |
| Settings Coach | 3/36 | 11/36 | 11/36 | 0.0 [−33.3, +30.6] |
| Direct-answer control | 2/36 | 0/36 | 10/36 | +27.8 [+8.3, +50.0] |
| **Overall** | **5/108** | **11/108** | **21/108** | **+9.26** |

Intervals use 10,000 paired case-bootstrap replicates conditional on the three seeds. The locked phrase scorer can miss accurate paraphrases. Settings Coach had equal totals with a wide paired interval.

**Measured scorer wall time on one H200 was 2,520.013232574 seconds (42.0002205429 minutes).** The launcher log agreed at millisecond precision. The manifest stores `42.00` in `run.minutes` and retains the exact measurement in notes. The artifacts establish anonymous adapter loading and elapsed time. They do not independently establish that the base-model cache started empty.

Final decoding used BF16, the bundled template with thinking disabled, temperature 1.0, top-k 64, top-p 0.95, a 512-new-token cap, one beam and one output per request. The frozen cases, locked rubric, reference-set digest and seeds are pinned in the single scorer command. The rerun writes its cache and results outside the checkout.

## 5. Manifest, contributors and handoff state

The local `boomez` draft descends from `a47c12389f54d1171e89599a9265ed01b8110a09`. Two tracked files have edits:

- `competition/submission.yaml` records baseline `0.10185185185185185`, tuned value `0.19444444444444445`, unrounded group fractions, the measured H200 runtime, public pins and provenance. Its `run.command` and `finetune.eval_command` are identical and invoke `bash competition/boomez/final_halo/final-rerun.sh`.
- `competition/boomez/sft.yaml` documents how to fetch the training file from the pinned public dataset and identifies the historical training revision. The recipe still stages a local `train.jsonl`.

Validation passed duplicate-key rejection, the allowlist of field edits, score and timing assertions, command equality, a shell dry run, reference reconstruction and Git whitespace checks. Partner tracks are Modal and Firecrawl. Known Modal timings are 0.1265 H200 hours for the training loop and 0.700003675715 H200 hours for the final scorer. Aggregate billed hours and development GPU hours remain unverified. Firecrawl usage was 10 searches, 24 scrapes and 42 credits.

| Contributor | Attribution evidence |
|---|---|
| Codex | Evaluator session identified as GPT-6.2. |
| ChatGPT | Case-Author, Evaluator and Leader transcripts were supplied. A proposed manifest edit mentions “GPT-6.2 Sol Medium.” The exports contain no confirming reply-level model ID. |
| Grok | The archived Firecrawl session documents source collection under “Halo - FireCrawl.” It contains no Grok model version. |
| Mistral | The BoomEZ transcript identifies Mistral Vibe. It gives no model version. None of the four chats in the supplied account ZIP identifies BoomEZ by name. |

The search covered shell history, actual exports, shared threads and archived trajectories. The Mac picker skipped all three providers and the filename search found the Firecrawl text export. The managed ChatGPT workspace lacked an Export Data control. Product names, quoted draft edits and unrelated benchmark model names were insufficient to fill the three missing model IDs. The draft lists all four contributors and marks those three models unverified.

**At handoff:** `final_review` is false. The public Space/writeup, partner URL and James’s X post URL are blank. The two draft edits are local and uncommitted. The Evaluator made no public push.

## Deliverables from the session

| Stage | Filenames |
|---|---|
| Frozen-schema evaluator | `boomez-eval-frozen.zip`, `TEST_RESULTS.md` |
| Development experiment | `boomez-dev-factorial.zip` |
| Final one-command harness | `boomez-final-halo-rerun.zip`, `boomez-final-halo-tests.txt` |
| Reference selector | `boomez-reference-selector.zip`, `boomez-reference-selector-tests.txt` |
| Submission review | `boomez-submission.yaml`, `boomez-submission.diff`, `boomez-submission-validation.txt` |

Mac Finder destination for this summary: `/Users/jamesrichmond/Downloads/boomez--evaluator-session-summary.md`.
