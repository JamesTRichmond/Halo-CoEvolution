# BoomEZ Team Leader session summary

December 11, 2026

## Submission status

- Team lead: @JamesTRichmond
- Competition track: White Circle Halo `ft-gemma`
- Scope: BoomEZ Tech Translator and Settings Coach for iPhone. The phishing-message checker was handed off as a separate idea.
- Reviewed local commit: `a3bbc35c7530b04bfd10691c8e66b73816cb815f` (`Record verified BoomEZ final evaluation and submission draft`)
- Local draft worktree: `/Users/jamesrichmond/Documents/Codex/2026-12-10/BoomEZ-manifest-draft`
- Last verified private `JamesTRichmond/Halo-CoEvolution` branch `boomez` tip: `1c71bca4d8e8bc0d6b2b4f78860203de5ca6534d`
- Competition base: `f46dfdbb0bd1217101ed308fd449485d0602d01e`, Halo 1.3.1
- The local draft is clean, committed, and has `final_review: false`. The final public push to `JamesTRichmond/halo` on `boomez` is pending James’s explicit approval.
- Working deadline: December 13, 2026, 5:59 PM EST.

## What BoomEZ does

BoomEZ explains iPhone settings in plain language, gives one next Settings action when the available context supports it, asks for the iOS version when it changes the answer, and gives concise direct answers when appropriate. Apple Support was the source for user-facing settings guidance. The tested scope was text-only iPhone help.

## Verified final results

Evaluator verified 36 frozen cases, three seeds (`17`, `43`, `101`), and three arms, for 324 unique records in each of the generated and scored JSONLs. The two task arms used identical encoded inputs and the same decoding configuration. Evaluator reproduced the locked scoring report and verified anonymous loading of both adapter files at the pinned revision.

| Frozen cases | Base, neutral prompt | Base, task prompt | Tuned, task prompt |
| --- | ---: | ---: | ---: |
| Tech Translator | 0/36 | 0/36 | 0/36 |
| Settings Coach | 3/36 | 11/36 | 11/36 |
| Direct-answer controls | 2/36 | 0/36 | 10/36 |
| Main cases pooled | 3/72 | 11/72 | 11/72 |
| All cases pooled | 5/108 | 11/108 | 21/108 |

The canonical local manifest uses the same-prompt comparison on the 24 main cases for its headline. Base and tuned both scored **15.277778%**. The all-case comparison rose from **11/108 to 21/108**. All 10 additional passes came from direct-answer controls. Evaluator also prepared a separate draft that used the all-case headline. The results use different denominators and both belong in the writeup.

The successful final run took **2,520.013 seconds**, or **42.00 minutes** of measured evaluator wall time, on one Modal H200. This covers the evaluator invocation, including model loading, inference, and scoring. The saved artifacts do not independently establish the initial state of every base-model cache. The locked reference selector found zero matching cards on the 36 final cases, so all three final arms received no reference text.

The first final attempt left a partial temporary generation file. CPU recovery produced no score. The approved fresh retry used a separate results path and completed all 324 records.

## Frozen evaluation and development

- Final cases: `competition/boomez/boomez-final-evaluation.jsonl`
- Final case SHA-256: `8e1ec7b2a4296328fe6001da5dca31712e12ec69ae59fdaf6db2803ff06932e2`
- Final rubric SHA-256: `3e40b834d48aba08a328782bd97098e32d90d211f440d7e4c740d0a39a03d3bf`
- Locked scorer: `local_rubric_v2`
- Final reference-map SHA-256: `48789cb817205734943668cd5e932ec177627e40f1f8b7aa0afe7b46cf677ee3`
- Development used 24 separate cases with the same three seeds. Checkpoints 75, 150, 225, and 300 were compared. Checkpoint 150 was selected before the frozen evaluation.
- The separate grounded development experiment scored 5/72 for base without references, 3/72 for base with references, 8/72 for the adapter without references, and 16/72 for the adapter with references. The 3/72 and 16/72 figures are development scores.

## Training provenance

- Base: `google/gemma-4-E2B-it` at `4adf15748de9e1a0097b6274cee9c15836c41c37`, using its bundled chat template.
- Halo 1.3.1 on one H200. Text-only LoRA on language-model query and value projections, rank 16, alpha 32, training seed 17.
- The training run completed 20 epochs and 300 optimizer steps. The released adapter is checkpoint 150, after epoch 10.
- The exact recipe and runner were recovered from local training commit `3d6bd06b`. The recovered invocation is `MODAL_IMAGE_BUILDER_VERSION=2025.06 modal run --detach competition/boomez/modal_train.py`.
- Training used 120 Apple-source-backed examples. The original Hub dataset revision is `fff3e6f7f8747258750711e9dd5bd9290442be68` and its training JSONL SHA-256 is `70036a449b3ad7f45fd585d852e519aeac84e8174fdaa579b2be0d3d5eb968f1`.
- Dataset revision `5bc4cc4bd496ef21df9f36b82408bd02293083ed` contains five post-training wording changes. The manifest points to the original training revision.
- `competition/boomez/training-data.md` records the authoring procedure and how to fetch the original bytes into the recipe’s expected path.

[Original training dataset](https://huggingface.co/datasets/jamestrichmond/boomez-iphone-settings/tree/fff3e6f7f8747258750711e9dd5bd9290442be68)
[Pinned public adapter](https://huggingface.co/jamestrichmond/boomez-gemma-4-e2b/tree/44302789a0116c476d48ed6c8fdbbdbcc594d3ce)

## Evidence, scans, and reproduction

- Local final run bundle: `/Users/jamesrichmond/Documents/Codex/2026-12-10/BoomEZ-final-H200-retry1/`
- The draft commit includes `generated.jsonl`, `scored.jsonl`, `VERIFICATION.json`, `report.json`, `runtime.json`, and `runner.log` under `competition/boomez/final-results/`.
- The final candidate file scan reported 370 chunks and zero verified, unverified, or unknown findings. The committed-history scan reported 115 chunks with the same zero findings. The subsequent scan of new draft changes reported eight chunks and zero unresolved findings.
- Git’s whitespace exception is scoped to the evidence `runner.log`. All six staged artifact hashes were checked again after that change.
- The trajectory archive is `competition/boomez/trajectories-boomez.tar.gz`, 45,065 bytes, SHA-256 `4e30abdd49e77bb082ec6f7a0dd1326f6c35025f139261d009c304e5c08e5027`. It contains two chat exports and three terminal logs. Native Codex rollouts were unavailable. An independent TruffleHog 3.100.1 scan reproduced 32 chunks and zero findings.
- The judge entry point is `bash competition/boomez/run-final.sh` on the public Halo 1.3.1 Hopper image with one H200. The wrapper passed a stub test. The successful H200 run exercised the underlying evaluator with the same pins.
- The strict scorer can miss valid paraphrases. No physical iPhones were tested. Mistral’s exact model ID remains marked `unverified`.

## Public links and remaining action

The Space is public and its live static page was checked anonymously. The public X post links to that writeup. Both URLs are saved in `competition/submission.yaml`.

- [Public writeup](https://huggingface.co/spaces/jamestrichmond/boomez-halo-writeup)
- [X post](https://x.com/JamesTRichmond/status/2131289118038732835)
- [Public submission fork](https://github.com/JamesTRichmond/halo)

After James approves publication, set `final_review: true` on the reviewed draft, validate the final commit, push it to the public fork’s `boomez` branch, and verify the public remote tip.
