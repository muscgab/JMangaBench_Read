# JMangaBench_Read v1.3.4 — a Japanese manga OCR benchmark

[English](README.md) | [中文](README_zh.md) · [Appendix](APPENDIX.md) · [Interactive leaderboard](https://muscgab.github.io/JMangaBench_Read/) · [Dataset (images)](https://huggingface.co/datasets/muscgab/JMangaBench_Read)

JMangaBench_Read evaluates the accuracy of OCR models on text boxes cropped from Japanese manga pages. The main set contains the text a reader reads and a translation pipeline translates: speech, narration and asides. Sound effects are excluded.

- 7,745 text boxes from 1,845 pages by 1,845 artists (one page per artist).
- All pages first posted between 2025-10-01 and 2026-10-01.
- Labels from three LLM readers and human review (1,277 boxes human-confirmed).

Found an error in a label, a score or the docs? Please [open an issue](https://github.com/muscgab/JMangaBench_Read/issues). Corrections are welcome.

**v1.3 changes.** 4,660 new boxes from 1,116 new pages; 13 v1.2 boxes removed (rules in [Box selection and labeling](#box-selection-and-labeling)); scoring normalization renamed RIN v1 with two added symbol rules; all models re-run on an RTX 2080 Ti in fp16. The authors used Read v1.2 and 1,021 of the new boxes during model development (see [Development use](#development-use)); scores on the 4,660 new boxes are reported separately in the [appendix](APPENDIX.md#a1-accuracy-by-subset). Full list: [appendix A6](APPENDIX.md#a6-version-history).

**v1.3.1 changes (2026-10-17).** The scoring normalization moves from RIN v1 to RIN v1.1: solid hearts `♥` and `❤` now count as `♡`, the form all labels already use. Boxes, labels and predictions are unchanged; every score was recomputed. EM rises by 0.17–0.37 points per model and the ranking is unchanged.

**v1.3.2 changes (2026-10-20).** The scoring normalization moves from RIN v1.1 to RIN v1.2: stars `★`, `✩` and `⭐` now count as `☆`, as solid hearts count as `♡`; music symbols `♪ ♫ ♬` stay distinct. Boxes, raw labels and predictions are unchanged; the normalized label `text_rin` changes in 4 boxes (`★` → `☆`). Every score was recomputed: EM changes by 0 to +0.03 points per model and the ranking is unchanged (in the SFX set, Hayai v2.5 Nova p256 and p384 swap places).

**v1.3.3 changes (2026-10-27).** Label convention for circles: `○` and `〇` look the same in most fonts, so labels write `〇` only as the kanji numeral zero (next to another kanji numeral, as in 一〇九五日) and `○` for every other circle (censoring and placeholders, as in ○○くん). Two labels change `〇` → `○` (〇年後…, ザン〇エフ！？; both non-printed). RIN is unchanged (v1.2). Every score was recomputed: EM changes by −0.03 to +0.01 points per model and the ranking is unchanged; the SFX set does not contain either box.

**v1.3.4 changes (2026-12-26).** 118 flagged boxes re-checked by a human: 48 labels corrected, 44 boxes removed, 26 kept ([step 6](#box-selection-and-labeling)). The set goes from 7,789 to 7,745 boxes. RIN and all predictions are unchanged; every score was recomputed. EM rises by 0.24–0.73 points per OCR model and falls by 0.20–0.41 for the LLM readers; manga-ocr-charspot-nano and Preview swap places. The models have not changed; for every OCR model more than half of the rise comes from the removed boxes: 34 of the 44 had counted as errors for manga-ocr-charspot-v2-base, 30 for Hayai v2.7 and 36 for mangaOCR. The flags came partly from OCR models, including the authors', so the corrections favor models that read like them.

## Leaderboard

Ranked by composite score (defined in [Scoring](#scoring)). 7,745 boxes; models run in fp16 unless stated in [Models](#models).

| # | Model | Arch | Params | Composite ↑ | CER % ↓ | EM % ↑ | EM NFKC % ↑ |
|---|---|---|---|---|---|---|---|
| 1 | manga-ocr-charspot-v2-base † ◆ | CharDet | 47.2M | **99.04** | 0.45 | 96.69 | 84.52 |
| 2 | Hayai v2.7 Supernova auto | AR | 158M | **98.95** | 0.73 | 96.20 | 84.30 |
| 3 | manga-ocr-charspot-v2-small † ◆ | CharDet | 10.3M | **98.83** | 0.60 | 95.88 | 83.80 |
| 4 | manga-ocr-charspot-v2-tiny † ◆ | CharDet | 5.3M | **98.64** | 0.68 | 95.40 | 83.34 |
| 5 | manga-ocr-charspot-v2-nano † ◆ | CharDet | 1.9M | **97.83** | 0.99 | 93.09 | 81.29 |
| 6 | manga-ocr-base-CPT-flex † ¶ | AR | 111M | **97.70** | 1.44 | 92.21 | 81.06 |
| 7 | manga-ocr-nar-small † | NAR | 54M | **97.50** | 1.63 | 91.89 | 80.81 |
| 8 | manga-ocr-charspot-small † ◇ | CharDet | 11M | **97.37** | 1.28 | 93.01 | 81.41 |
| 9 | Hayai v2.5 Nova p256 | AR | 157M | **96.76** | 2.88 | 87.60 | 75.25 |
| 10 | manga-ocr-nar-small-distil † ∥ | NAR | 30M | **96.63** | 2.19 | 89.59 | 79.01 |
| 11 | PaddleOCR-VL-1.6 manga LoRA v6 ※ | AR (VLM) | 959M | **96.36** | 1.93 | 90.06 | 78.24 |
| 12 | manga-ocr-charspot-nano † ◇ | CharDet | 1.7M | **96.03** | 2.01 | 90.08 | 78.37 |
| 13 | Preview † | NAR | 196M | **95.99** | 2.86 | 86.07 | 78.90 |
| 14 | Hayai v2.1 | AR | 156M | **95.63** | 2.61 | 84.96 | 78.27 |
| 15 | PaddleOCR-VL-For-Manga | AR (VLM) | 959M | **95.26** | 1.88 | 88.52 | 53.48 |
| 16 | baberuOCR v1.1 | AR | 113M | **93.61** | 3.50 | 82.52 | 71.47 |
| 17 | mangaOCR | AR | 111M | **90.46** | 4.68 | 79.08 | 68.44 |
| – | GPT-6 Astra * | LLM | — | 99.39 | 0.29 | 97.61 | 93.01 |
| – | GPT-6.1 Sol * | LLM | — | 99.28 | 0.32 | 97.33 | 97.29 |
| – | Claude Opus 5.5 * | LLM | — | 98.02 | 0.61 | 95.40 | 88.26 |

<details><summary>More models</summary>

| # | Model | Arch | Params | Composite ↑ | CER % ↓ | EM % ↑ | EM NFKC % ↑ |
|---|---|---|---|---|---|---|---|
| – | ns3-98k † | AR | 131M | **99.09** | 0.65 | 96.58 | 84.43 |
| – | nar-small-R16 † △ | NAR | 54M | **98.30** | 1.00 | 94.45 | 82.74 |
| – | e4 L3 † § | NAR | 54M | **97.52** | 1.62 | 91.84 | 80.56 |
| – | e4 L2 † § | NAR | 54M | **97.49** | 1.65 | 91.74 | 80.52 |
| – | e4 L1 † § | NAR | 54M | **97.34** | 1.86 | 91.23 | 80.17 |
| – | Hayai v2.5 Nova p384 | AR | 157M | **96.81** | 2.32 | 88.51 | 75.91 |
| – | Hayai v2.5 Nova p512 | AR | 157M | **96.71** | 2.30 | 88.48 | 75.58 |
| – | LoopNAR-α L2 † ‡ | NAR | 50M | **94.88** | 3.23 | 84.31 | 74.45 |
| – | LoopNAR-α L3 † ‡ | NAR | 50M | **94.86** | 3.14 | 84.34 | 74.56 |
| – | LoopNAR-α L1 † ‡ | NAR | 50M | **94.29** | 3.83 | 82.63 | 72.99 |

</details>

- † Made by the authors of this benchmark (see [Conflict of interest](#conflict-of-interest)).
- ns3-98k is an experimental release by the authors, with the checkpoint selected on Hard. It is listed under "More models". It runs in FP16.
- ‡ Experimental model, not released. L1/L2/L3 = number of decoder loops, same weights.
- § e4: the authors' earlier mainline checkpoint (same architecture family as manga-ocr-nar-small, 3-loop training), released as a reference model ([muscgab/mangaocr-nar-looped-e4-exp](https://huggingface.co/muscgab/mangaocr-nar-looped-e4-exp)). L1/L2/L3 = decoder loops at inference.
- ¶ manga-ocr-base-CPT-flex: mangaOCR ([kha-white/manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base)) after continued pre-training by the authors on the training data of manga-ocr-nar-small; same architecture, a new 6,817-character vocabulary and aspect-preserving input (at most 196 patches). Its outputs come from the CUDA path of its released package, which equals the plain path on all 7,789 boxes; encoder fp16, decoder fp32. Its 224 × 224 sibling (manga-ocr-base-CPT) is not listed.
- ∥ manga-ocr-nar-small-distil: distilled from manga-ocr-nar-small (6 of its 12 encoder layers, decoder width 384, 30M parameters) and trained with int8 quantization. Its outputs come from its released CUDA backend, which simulates the int8 arithmetic in fp16. As int8 ONNX on CPU, on all 7,789 boxes (under RIN v1): EM 88.92 on a Xeon Gold 6148 (u8u8), 88.91 on an M1 Pro (u8s8).
- ◇ manga-ocr-charspot-small, manga-ocr-charspot-nano: character detection with a learned reading order and no text decoder (Arch "CharDet"). Their outputs come from the CUDA backends released with the models: manga-ocr-charspot-small in fp32 (resize on the GPU), manga-ocr-charspot-nano with its dense network in fp16. Both also run on the CPU as ONNX (see the model pages).
- ◆ manga-ocr-charspot-v2 (base, small, tiny, nano; added 2026-12-26): the second series of the authors' character-detection models (learned reading order, no text decoder; [package 2.2.0](https://github.com/muscgab/manga-ocr-charspot); weights: [base](https://huggingface.co/muscgab/manga-ocr-charspot-v2-base), [small](https://huggingface.co/muscgab/manga-ocr-charspot-v2-small), [tiny](https://huggingface.co/muscgab/manga-ocr-charspot-v2-tiny), [nano](https://huggingface.co/muscgab/manga-ocr-charspot-v2-nano)). Outputs come from each model's released `model.onnx` (fp32), one crop at a time, with the package's ONNX Runtime backend on a CPU. Read v1.2 (3,142 boxes) and a fixed subset of 500 JMangaBench_Hard boxes were used to stop training and pick the released checkpoints, so scores on the v1.2 boxes are slightly optimistic. EM on the 4,638 boxes added in v1.3, which were not used for that: base 96.81, small 95.92, tiny 95.45, nano 93.04.
- △ nar-small-R16: an experimental model by the authors, listed under "More models" without a rank; weights on the `r16` branch of [muscgab/manga-ocr-nar-small](https://huggingface.co/muscgab/manga-ocr-nar-small/tree/r16) (not a release; `main` is unchanged). manga-ocr-nar-small trained further on real manga, long synthetic text and its original training data, with the output length raised from 64 to 160 characters; same architecture except 161 output positions instead of 65, same CUDA inference path, fp16 (weights rescaled for fp16; fp16 and fp32 outputs agree on 7,785 of 7,789 boxes). It replaces nar-small-R6, an earlier checkpoint of the same run series (listed 2026-10-22). Its scores on this version of the benchmark were seen while the training runs of this series were compared.
- ※ PaddleOCR-VL-1.6 manga LoRA v6: [sorryhyun/paddleocr-vl-1.6-manga-lora](https://huggingface.co/sorryhyun/paddleocr-vl-1.6-manga-lora/tree/57e7c65024d753022299340b3b9b6aafc158a79b/v6), folder `v6` (commit 57e7c650), a fine-tune of [PaddlePaddle/PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) (LoRA on the vision tower, 18 decoder layers fully trained); its training data include Manga109-s and COO. Run on an Ascend 910B NPU in bf16 with the loading and generation code of its model card (batches of 16, greedy, at most 80 new tokens; batch-16 and batch-1 outputs agreed on 128 of 128 test crops; 4 of 7,789 outputs reach the 80-token limit). Crops are used as given, as for every model (its card suggests a 12% margin). Its line breaks are kept in the prediction file; RIN removes them. Not run on the SFX set.
- \* LLM readers. The agreed reading of all three defines the labels of the 6,984 boxes outside hard, except the 29 corrected in v1.3.4, so these rows are listed for reference and are not ranked ([appendix A4](APPENDIX.md#a4-llm-reference-scores-not-ranked)).
- "7,789 boxes" in these notes and in [Models](#models) means the boxes of v1.3 to v1.3.3, on which those comparisons were made.
- Accuracy columns use batch-size-1 outputs (PaddleOCR-VL-1.6 manga LoRA v6: batches of 16, see ※). When all boxes of a page are read as one batch (outputs in `data/predictions/page/`), composite scores change by at most 0.02.
- EM NFKC: exact match after Unicode NFKC only, for reference. The gap to EM comes mostly from spelling variants that RIN merges (see [Scoring](#scoring)).
- Params from the published weight files; mangaOCR estimated from its fp32 file size.
- Breakdowns by subset, length and role, and the NFKC results: [appendix](APPENDIX.md). Scores on the separate SFX set (380 boxes): [appendix A7](APPENDIX.md#a7-sfx-set).

### Accuracy

Click the chart to open the interactive version (subsets: all / new / printed / non-printed / gold / hard). Use "More models" to show experimental models and additional configurations.

[![Composite score vs. parameter count](figures/accuracy_params.png)](https://muscgab.github.io/JMangaBench_Read/)

### Why speed was removed

The speeds listed here mostly measured how much acceleration work had gone into each implementation, not the model itself: with the same weights on the same RTX 2080 Ti, the authors' first-series charspot base model (not listed here) takes 15.2 ms per crop with ONNX Runtime (fp32) and 3.7 ms with GPU kernels written for it (fp16; both figures are from its documentation and were timed on different crop sets). Most users run a model inside their own program and runtime, so these numbers do not predict the speed they will get. The benchmark and several of the listed models have the same authors, and those models had acceleration written for them, so the comparison was unfair to the others. Speed results and speed charts were removed on 2026-12-26; the last version with them is [commit 2b9162c](https://github.com/muscgab/JMangaBench_Read/tree/2b9162cf7ce398b829da0306b8c6d252d23f8061).

## Data

### Source

Black-and-white Japanese comic pages posted publicly online by independent artists, collected for research use. Source type and license follow [AnimeText](https://huggingface.co/datasets/deepghs/AnimeText).

| Rule | Value |
|---|---|
| Posting date | 2025-10-01 to 2026-10-01 (v1.2 pages up to 2026-03-10, new pages from 2026-03-10) |
| Artists | one page per artist, 1,845 artists |
| Color | black-and-white |
| Content rating | general (6,191 boxes), sensitive (1,554 boxes) |
| Language | Japanese |
| Excluded artists | those who publicly prohibit reposting or AI use |

### Overlap with AnimeText

All 1,845 pages were checked by image ID (dataset revisions of 2026-10-04).

- [AnimeText](https://huggingface.co/datasets/deepghs/AnimeText): 0 pages. Its 735,060 image IDs (train, valid, test) range up to 8,475,567, posted on 2024-11-23. The lowest page ID in this benchmark is 10,053,471.
- [animetext-ocr](https://huggingface.co/datasets/JustANormalTinkerer/animetext-ocr): 0 pages. Its 496,601 source image IDs range up to 8,475,560.

### Box selection and labeling

Boxes come from one candidate pool. Pages were processed in a fixed order; v1.2 covers the pages up to a cut-off and v1.3 adds the pages after it.

**1. Detection.** AnimeText YOLO12x detector, confidence ≥ 0.425. For nested boxes the smaller box is kept. General pages keep all boxes; sensitive pages keep up to 8 random boxes. Result: about 21,500 candidate boxes on 2,524 pages.

**2. LLM readers.** Each reader worked independently and did not see the other readers' outputs. Prompts: [appendix A3](APPENDIX.md#a3-llm-readers).

| Reader | Task | Boxes read |
|---|---|---|
| GPT-6.1 Sol | OCR of the full pool; font class (printed / handwritten / artistic); text role; first screening | 21,305 |
| GPT-6 Astra | OCR; admission decision; text role; language label | about 11,900 |
| Claude Opus 5.5 | final review: OCR from the crop only; text role; flags for boxes cut by the frame, mixed with other text, or not body text | 9,083 |

**3. Exclusions** (Sol screening and Astra admission):

- Scene text: shop names, station names, street signs, signboards, posters.
- Non-story text: ads, watermarks, signatures and credits, large titles.
- Large decorative sound effects (e.g. a giant ドドド).
- Damaged text: occluded, smeared, faded, blacked out, or heavily cut off.
- Non-Japanese text.

Hard-to-read, rare or deformed characters, long text, artistic lettering and low reader confidence are not exclusion criteria.

**4. Main-set rules.** Applied to all v1.3 boxes:

| Rule | Removed |
|---|---|
| Sound effects and mimetic words drawn outside balloons (majority role label of the three readers; v1.2 page-checked overrides kept) | not in the candidate set |
| Label contains a voicing mark on a character without a voiced form (e.g. あ゛, ん゛) | 16 (8 from v1.2, 8 new) |
| Moans or emphasis only, with no lexical content. Candidates: boxes without kanji that contain ♡, a small vowel, ゔ or a doubled character; each candidate judged by a human | 8 (5 from v1.2, 3 new) |

**5. Labels of the new boxes.**

| Case | Label | Boxes |
|---|---|---|
| Three readings identical after normalization, no Opus flag | agreed reading (Sol's spelling) | 4,232 |
| Readings differ (232 kept); readings agree but Opus flagged the box (151 kept); both (45 kept) | human decision: choose a reading, enter a new one, or drop the box (63 dropped) | 428 (hard) |
| Uniform random sample of agreed boxes, re-checked by a human | 300/300 correct | (included in the 4,232) |

v1.2 labels were not changed. The review interface showed the three LLM readings only, never an OCR model's output.

**Label quality.** 0 errors in 300 audited new agreed boxes gives a one-sided 95% upper bound of 0.99% on their error rate (Clopper–Pearson); v1.2's audit gave 0 errors in 200 (bound 1.49%). These audits predate v1.3.4, whose re-check corrected 29 of the 7,005 agreed labels and removed 21 more boxes as ambiguous or unusable, among them one corrected and two removed boxes that had passed the audits. The 6,468 labels without per-box human confirmation are verified by sampling only.

**6. Re-check (v1.3.4).** The counts in steps 1–5 describe the construction of v1.3 (7,789 boxes). For v1.3.4 the labels were checked again:

- Checked: 869 boxes picked by rules, and 100 drawn at random from the rest. The rules pick a box when two or more of five OCR models share a reading that differs from the label, when none of the three strongest agrees with the label, when one of those three differs from it only in kana size or punctuation, or when two of the LLM readers differ only in that. The five models: Hayai v2.7 Supernova, PaddleOCR-VL-1.6 manga LoRA v6 and a development checkpoint of charspot v2 base (the three strongest), mangaOCR and baberuOCR.
- Gemini 4 Neon read each crop before it saw the label, then proposed to keep, correct or remove the box. It flagged none of the 100 random boxes. Claude Opus 5.6 read the flagged boxes again. It also read 109 unflagged ones where Gemini's own first reading, or a reading shared by manga-ocr-charspot-v2-base and Hayai v2.7, differs from the label, and 11 from an earlier check of boxes that charspot v2 base, small and tiny all missed.
- A human decided the 118 boxes that were left. The page showed the crop, the page around it, the current label and a suggested decision as the default; the readings of Gemini, manga-ocr-charspot-v2-base and Hayai v2.7 were in a folded panel. The reviewer followed the suggestion in 81 of the 118.

| Decision | Boxes |
|---|---|
| Label corrected (kana size, missing or misread characters, punctuation) | 48 |
| Removed: more than one reading fits, or the crop is not usable | 44 |
| Label kept | 26 |

Two corrected labels (あ゛あ゛あ゛!!?, な゛…!!なん…だと…) contain a voicing mark on a character without a voiced form. Step 4 excluded such boxes in v1.3; these two stay by the reviewer's decision. [`data/changes_v1.3.4.jsonl`](data/changes_v1.3.4.jsonl) lists all 118 boxes with the old and new labels.

### Subsets

| Subset | Definition | Boxes |
|---|---|---|
| all | all boxes | 7,745 |
| new | boxes added in v1.3 | 4,638 |
| v1.2 kept | boxes carried over from v1.2 | 3,107 |
| hard | readers disagreed or Opus flagged the box; human-decided label | 761 |
| gold | hard + random audits of v1.2 and v1.3 (the 36 other boxes confirmed in v1.3.4 are not added, because they were picked by model errors) | 1,241 |
| printed | majority font label of the three readers is printed | 5,866 |
| non-printed | handwritten, artistic or mixed | 1,879 |

### Development use

The authors used Read v1.2 (3,142 boxes) as a development set for manga-ocr-nar-small and its predecessors: model selection, comparisons and error analysis. A second development set, "Sol handwriting" (2,248 boxes from the same candidate pool that GPT-6.1 Sol classified as handwritten, with LLM-reading labels), was used from 2026-10-09 for training-time validation, data and architecture comparisons and error analysis. It shares 1,005 boxes with the new boxes: 989 of the 1,094 new non-printed boxes and 16 printed boxes. Aggregate statistics measured on the candidate pool, minus the v1.2 pages, informed the design of synthetic training data; those pool pages include the pages of the new boxes. The statistics are released in [`docs/pool_stats/`](docs/pool_stats/). No image from the candidate pool or the benchmark was used for training. Scores on the new boxes are in [appendix A1](APPENDIX.md#a1-accuracy-by-subset); their non-printed part largely overlaps the Sol handwriting set. manga-ocr-base-CPT-flex was trained on the same training data as manga-ocr-nar-small; two of its intermediate checkpoints were scored on Read v1.3 during training for monitoring only, and the released weights are those of the last training step. charspot v2 (added 2026-12-26) used Read v1.2 (3,142 boxes) and a fixed subset of 500 JMangaBench_Hard boxes to stop training and pick checkpoints. Training crops of 8 or more characters whose text equals a Read label were removed; its private training corpora were not de-duplicated against the benchmark pages page by page, so a small overlap of pages cannot be excluded. Its pseudo-labels were voted by several OCR models, including Hayai v2.5 Nova and PaddleOCR-VL-For-Manga.

## Scoring

Predictions and labels are normalized with the same rules, **RIN v1.2** (reading-invariant normalization). RIN merges spelling variants that do not change what a reader reads.

| Rule | Example |
|---|---|
| width folding (full-width ASCII → half-width, half-width kana → full-width) | `！` → `!`, `ﾃｽﾄ` → `テスト` |
| remove whitespace | `あ い` → `あい` |
| pause-dot runs → `…` | `・・・`, `...`, `……` → `…` |
| long dashes → `ー`; `ー` runs → one `ー` | `──` → `ー` |
| wave marks → `〜`; `〜` runs → one `〜` | `～～` → `〜` |
| quote forms → `"` / `'` | `〝 〟` → `"` |
| voicing marks unified | `う゛` → `ゔ`, `あ゙` → `あ゛` |
| compatibility symbols (new in v1.3: `⁇`, `⊠`) | `⁉` → `!?`, `⁇` → `??`, `⊠` → `☒` |
| solid hearts → `♡` (new in v1.3.1) | `♥`, `❤` → `♡` |
| stars → `☆` (new in v1.3.2) | `★`, `✩`, `⭐` → `☆` |

Characters, small kana, brackets 「」『』, `〇` / `○` and the presence of a voicing mark are kept. Labels write `〇` only as the kanji numeral zero (next to another kanji numeral) and `○` for every other circle (since v1.3.3). Labels use `♡`. RIN v1.2 equals Read v1.2's `r7` plus the two v1.3 symbol rules, the v1.3.1 heart rule and the v1.3.2 star rule. Every label is identical under `r7`, RIN v1 and RIN v1.1; under RIN v1.2 four labels change (`★` → `☆`). `eval/normalize/rin.py` keeps RIN v1.1 as `normalize_rin_v11` and RIN v1 as `normalize_rin_v1` for reproducing v1.3.1 and v1.3 numbers.

**Why RIN.** The labels follow the readers' spelling, which varies for the same glyph: `～` in 322 boxes and `〜` in 111, `…` in 1,825 boxes and `・・` runs in 251, `！` in 865 and `!` in 556. A model that writes each symbol one way cannot match all labels without normalization. EM after NFKC alone is listed for reference.

**Metrics**

- CER: total edit distance / total label characters.
- EM: fraction of boxes with an exact match.
- Composite (ranking metric), 1 − normalized edit distance as in ICDAR 2019 ReCTS, averaged equally over printed and non-printed boxes:

$$s_i = 1 - \frac{\mathrm{ED}(p_i, g_i)}{\max(|p_i|, |g_i|)}$$

$$\text{Composite} = 100 \times \tfrac{1}{2}\left(\overline{s}_{\text{printed}} + \overline{s}_{\text{non-printed}}\right)$$

## Models

| Model | Weights | Settings |
|---|---|---|
| manga-ocr-base-CPT-flex † | [muscgab/manga-ocr-base-CPT-flex](https://huggingface.co/muscgab/manga-ocr-base-CPT-flex) | encoder fp16, decoder fp32; the CUDA path of the inference package released with the model (CUDA graphs) |
| manga-ocr-nar-small † | [muscgab/manga-ocr-nar-small](https://huggingface.co/muscgab/manga-ocr-nar-small) | fp16; the inference code released with the model |
| manga-ocr-nar-small-distil † | [muscgab/manga-ocr-nar-small-distil](https://huggingface.co/muscgab/manga-ocr-nar-small-distil) | fp16 with simulated int8; the inference code released with the model |
| manga-ocr-charspot-small † | [muscgab/manga-ocr-charspot-small](https://huggingface.co/muscgab/manga-ocr-charspot-small) | fp32; the CUDA backend released with the model (CUDA graphs) |
| manga-ocr-charspot-nano † | [muscgab/manga-ocr-charspot-nano](https://huggingface.co/muscgab/manga-ocr-charspot-nano) | dense network fp16; the CUDA backend released with the model (CUDA graphs) |
| manga-ocr-charspot-v2-base † | [muscgab/manga-ocr-charspot-v2-base](https://huggingface.co/muscgab/manga-ocr-charspot-v2-base) | fp32; `model.onnx` of package 2.2.0, ONNX Runtime on a CPU; one crop at a time |
| manga-ocr-charspot-v2-small † | [muscgab/manga-ocr-charspot-v2-small](https://huggingface.co/muscgab/manga-ocr-charspot-v2-small) | fp32; `model.onnx` of package 2.2.0, ONNX Runtime on a CPU; one crop at a time |
| manga-ocr-charspot-v2-tiny † | [muscgab/manga-ocr-charspot-v2-tiny](https://huggingface.co/muscgab/manga-ocr-charspot-v2-tiny) | fp32; `model.onnx` of package 2.2.0, ONNX Runtime on a CPU; one crop at a time |
| manga-ocr-charspot-v2-nano † | [muscgab/manga-ocr-charspot-v2-nano](https://huggingface.co/muscgab/manga-ocr-charspot-v2-nano) | fp32; `model.onnx` of package 2.2.0, ONNX Runtime on a CPU; one crop at a time |
| nar-small-R16 † | [muscgab/manga-ocr-nar-small, branch `r16`](https://huggingface.co/muscgab/manga-ocr-nar-small/tree/r16) | fp16; the inference code on that branch (`cuda` backend) |
| e4 † | [muscgab/mangaocr-nar-looped-e4-exp](https://huggingface.co/muscgab/mangaocr-nar-looped-e4-exp) | fp16 (training code); 1/2/3 decoder loops |
| LoopNAR-α † | not released | fp16; 1/2/3 decoder loops |
| Preview † | [muscgab/manga-ocr-nar-preview](https://huggingface.co/muscgab/manga-ocr-nar-preview) | fp16 |
| Hayai v2.1 | [JustANormalTinkerer/hayai-ocr-v2](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2) (main branch = v2.1) | 256 patches; greedy; fp16 |
| Hayai v2.5 Nova | [JustANormalTinkerer/hayai-ocr-v2.5-nova](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2.5-nova) | 256 / 384 / 512 patches; otherwise as above |
| PaddleOCR-VL-For-Manga | [jzhang533/PaddleOCR-VL-For-Manga](https://huggingface.co/jzhang533/PaddleOCR-VL-For-Manga) | fp16; greedy; prompt `OCR:`; batched with per-image vision attention, at most 16 crops per batch |
| PaddleOCR-VL-1.6 manga LoRA v6 ※ | [sorryhyun/paddleocr-vl-1.6-manga-lora](https://huggingface.co/sorryhyun/paddleocr-vl-1.6-manga-lora/tree/57e7c65024d753022299340b3b9b6aafc158a79b/v6), folder `v6`, commit `57e7c650` | bf16 on an Ascend 910B; the model card's code: PEFT merge of the LoRA, then `lm.safetensors`; prompt `OCR:`; greedy; at most 80 new tokens; batches of 16 sorted by crop area, left padding |
| ns3-98k † | [ns3-98k](https://huggingface.co/muscgab/manga-ocr-ar-experimental/tree/ns3-98k) | FP16, CUDA graphs for encoding and decoding |
| Hayai v2.7 Supernova auto | [Supernova](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2.7-supernova/tree/d57661b3e03e3b60f2814a1c039b31e06091f8b0) | model card default `max_patches="auto"`, the model's own generation code, FP16 CUDA Graph; weights as published on 2026-12-26 |
| baberuOCR v1.1 | [genshiai-daichi/baberu-ocr](https://huggingface.co/genshiai-daichi/baberu-ocr) (weights = tag v1.1) | fp16; README generation settings, except at most 128 new tokens (README default 256; the longest output is 100 tokens, so the limit is never reached) |
| mangaOCR | [kha-white/manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) | fp16; package defaults otherwise |

fp16 against fp32 on the same inputs: identical outputs for Preview (260/260), PaddleOCR-VL-For-Manga (65/65) and manga-ocr-nar-small (7,788/7,789); LoopNAR-α L3 EM 83.61 (fp16) vs 83.62 (fp32), under RIN v1. The other models were not compared.

## Conflict of interest

manga-ocr-nar-small, nar-small-R16, manga-ocr-nar-small-distil, manga-ocr-charspot-small, manga-ocr-charspot-nano, manga-ocr-charspot-v2-base, -small, -tiny and -nano, manga-ocr-base-CPT-flex, e4, LoopNAR-α and Preview are made by the authors of this benchmark.

- Labels come from three third-party LLMs and human review. Up to v1.3.3 the review interface showed LLM readings only, no OCR model outputs. In the v1.3.4 re-check, readings of two OCR models, one of them the authors', were available in a folded panel.
- Read v1.2 was used during the development of the authors' models ([Development use](#development-use)). 1,021 of the new boxes were in a development set before v1.3 was assembled. For charspot v2 (◆), Read v1.2 and 500 JMangaBench_Hard boxes were used to stop training and pick the released checkpoints. Box selection and the labels up to v1.3.3 do not use any OCR model output. The boxes re-checked for v1.3.4 were partly picked by where OCR models, including the authors', differ from the label.
- All model predictions and the scoring script are released.

## Limitations

- 6,468 labels are agreed LLM readings verified by sampling only.
- The v1.3.4 re-check looked at 969 boxes. A wrong label that the OCR models and the LLM readers all share would not have been flagged. In a test on 37 JMangaBench_Hard boxes with labels known to be wrong, the first pass (Gemini 4 Neon) found 24, so some errors remain.
- During human review the majority reading was pre-filled.
- The hard subset is defined by LLM disagreement and flags.
- Sound effects were excluded by LLM role labels; boxes labeled dialogue were not checked one by one.
- Boxes were screened by LLMs; boxes judged unreadable are not included.
- All boxes were cropped by one detector (AnimeText YOLO12x), which outputs tight text blocks. Scores may not transfer to other crop styles: whole speech bubbles (bubble detectors) or single text lines. Models trained on AnimeText-derived crops, including ours and Hayai, see a similar crop style in training.
- One source type (recent fan and original works).

## Usage

```bash
pip install regex
python eval/score.py --pred my_preds.jsonl --name my_model --out results/my_model.json
```

`my_preds.jsonl`: one line per box, `{"key": "10053471_0", "pred": "作戦を続行する"}`. Missing keys count as empty predictions.

| Location | Content |
|---|---|
| `data/gt.jsonl` | labels and metadata, 7,745 boxes |
| `data/changes_v1.3.4.jsonl` | the 118 boxes re-checked for v1.3.4: action (`relabel` / `remove` / `keep`), old and new label |
| `data/llm_readings.jsonl` | three LLM readings per box (the 44 removed boxes are still in this file and in the prediction files; the scoring script ignores them) |
| `data/predictions/` | outputs of all listed models (batch size 1 and per-page; `sfx_batch1/` for the SFX set) |
| `data/gt_sfx.jsonl` | v1.2 SFX set (380 boxes), labels unchanged; scores with the v1.3 setup in [appendix A7](APPENDIX.md#a7-sfx-set) |
| `eval/` | scoring script and RIN normalization code |
| `speed/` | speed-test scripts (archive, no longer updated) |
| [Hugging Face](https://huggingface.co/datasets/muscgab/JMangaBench_Read) | crop images at original resolution: `main/<key>.png` (split `test`) |

`gt.jsonl` fields: `key`, `file`, `text`, `text_rin`, `n_chars`, `gold`, `gold_hard`, `gold_random_audit`, `printed`, `non_printed`, `font`, `role`, `orientation`, `crop_wh`, `page_id`, `box`, `rating`, `origin` (`v1.2` / `new`), `review`, and `recheck` (only on the 74 boxes re-checked and kept in v1.3.4).

For evaluation only. Do not use for training.

## Corrections

If you find any error (a wrong label, a box that should not be in the set, a scoring problem), please [open an issue](https://github.com/muscgab/JMangaBench_Read/issues). Fixes go into the next version and are listed in [appendix A6](APPENDIX.md#a6-version-history).

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for data and code.

## Citation

```bibtex
@misc{jmangabench_read,
  title  = {JMangaBench\_Read: A Japanese Manga OCR Benchmark},
  year   = {2026},
  url    = {https://github.com/muscgab/JMangaBench_Read}
}
```
