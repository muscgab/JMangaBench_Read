# JMangaBench_Read v1.3.3：日文漫画 OCR 评测集

[English](README.md) | [中文](README_zh.md) · [附录](APPENDIX_zh.md) · [交互式榜单](https://muscgab.github.io/JMangaBench_Read/) · [数据集（图片）](https://huggingface.co/datasets/muscgab/JMangaBench_Read)

JMangaBench_Read 评测 OCR 模型在日文漫画文字框裁图上的准确率。评测集收录读者要读、翻译流程要翻译的文字：台词、旁白和旁注。拟声词不收录。

- 7,789 个文字框，来自 1,847 页、1,847 位画师（每位画师一页）。
- 全部页面首次发布于 2025-10-01 至 2026-10-01。
- 标签来自三个 LLM 识别器和人工审核，其中 1,266 框经人工确认。

发现标签、分数或文档有错误，欢迎[提 issue](https://github.com/muscgab/JMangaBench_Read/issues) 联系我们。

**v1.3 的变化**：新增 1,116 页上的 4,660 框；删除 v1.2 中的 13 框（规则见[选框与标注](#选框与标注)）；评分归一化更名为 RIN v1，并增加两条符号规则；全部模型在 RTX 2080 Ti 上以 fp16 重新运行。作者在模型开发中使用过 Read v1.2 和 1,021 个新框（见[开发用途说明](#开发用途说明)）；4,660 个新框上的分数单独列在[附录](APPENDIX_zh.md#a1-各板块准确率)。完整记录见[附录 A6](APPENDIX_zh.md#a6-版本记录)。

**v1.3.1 的变化（2026-10-17）**：评分归一化由 RIN v1 改为 RIN v1.1，实心心号 `♥`、`❤` 按 `♡` 计（标签本来就全用 `♡`）。框、标签和预测都不变，全部分数重新计算。各模型 EM 上升 0.17–0.37 个百分点，排名不变。

**v1.3.2 的变化（2026-10-20）**：评分归一化由 RIN v1.1 改为 RIN v1.2，星号 `★`、`✩`、`⭐` 按 `☆` 计（与实心心号按 `♡` 计同理）；音乐符号 `♪ ♫ ♬` 仍各自区分。框、原始标签和预测都不变；归一化后的标签 `text_rin` 有 4 个框改变（`★` → `☆`）。全部分数重新计算：各模型 EM 变化 0 至 +0.03 个百分点，排名不变（拟声词集中 Hayai v2.5 Nova p256 与 p384 名次互换）。

**v1.3.3 的变化（2026-10-27）**：圈号的标注约定。`○` 与 `〇` 在多数字体里看起来一样，因此标签只在汉字数字的零（与其他汉字数字相邻，如 一〇九五日）处写 `〇`，其余圈号（打码、占位，如 ○○くん）一律写 `○`。2 个标签由 `〇` 改为 `○`（〇年後…、ザン〇エフ！？，均为非印刷）。RIN 不变（仍为 v1.2）。全部分数重新计算：各模型 EM 变化 −0.03 至 +0.01 个百分点，排名不变；拟声词集不含这两个框。

## 排行榜

按综合分排序（定义见[评分](#评分)）。7,789 框；除[参评模型](#参评模型)中注明的以外用 fp16。

| # | 模型 | 架构 | 参数量 | 综合分 ↑ | CER % ↓ | EM % ↑ | EM NFKC % ↑ |
|---|---|---|---|---|---|---|---|
| 1 | manga-ocr-charspot-v2-base † ◆ | CharDet | 47.2M | **98.82** | 0.55 | 95.99 | 83.93 |
| 2 | Hayai v2.7 Supernova auto | AR | 158M | **98.78** | 0.81 | 95.63 | 83.82 |
| 3 | manga-ocr-charspot-v2-small † ◆ | CharDet | 10.3M | **98.62** | 0.70 | 95.21 | 83.25 |
| 4 | manga-ocr-charspot-v2-tiny † ◆ | CharDet | 5.3M | **98.44** | 0.77 | 94.72 | 82.78 |
| 5 | manga-ocr-charspot-v2-nano † ◆ | CharDet | 1.9M | **97.61** | 1.10 | 92.41 | 80.74 |
| 6 | manga-ocr-base-CPT-flex † ¶ | AR | 111M | **97.48** | 1.50 | 91.71 | 80.60 |
| 7 | manga-ocr-nar-small † | NAR | 54M | **97.29** | 1.71 | 91.36 | 80.34 |
| 8 | manga-ocr-charspot-small † ◇ | CharDet | 11M | **97.17** | 1.37 | 92.37 | 80.91 |
| 9 | Hayai v2.5 Nova p256 | AR | 157M | **96.60** | 2.95 | 87.19 | 74.84 |
| 10 | manga-ocr-nar-small-distil † ∥ | NAR | 30M | **96.39** | 2.29 | 89.09 | 78.57 |
| 11 | PaddleOCR-VL-1.6 manga LoRA v6 ※ | AR（VLM） | 959M | **96.14** | 2.02 | 89.33 | 77.60 |
| 12 | Preview † | NAR | 196M | **95.85** | 2.92 | 85.70 | 78.51 |
| 13 | manga-ocr-charspot-nano † ◇ | CharDet | 1.7M | **95.75** | 2.14 | 89.38 | 77.76 |
| 14 | Hayai v2.1 | AR | 156M | **95.47** | 2.67 | 84.72 | 78.01 |
| 15 | PaddleOCR-VL-For-Manga | AR（VLM） | 959M | **95.05** | 1.99 | 87.91 | 53.15 |
| 16 | baberuOCR v1.1 | AR | 113M | **93.38** | 3.62 | 81.90 | 70.89 |
| 17 | mangaOCR | AR | 111M | **90.27** | 4.81 | 78.52 | 67.92 |
| – | GPT-6 Astra * | LLM | — | 99.46 | 0.24 | 98.02 | 93.38 |
| – | GPT-6.1 Sol * | LLM | — | 99.34 | 0.28 | 97.73 | 97.69 |
| – | Claude Opus 5.5 * | LLM | — | 98.05 | 0.59 | 95.60 | 88.33 |

<details><summary>更多模型</summary>

| # | 模型 | 架构 | 参数量 | 综合分 ↑ | CER % ↓ | EM % ↑ | EM NFKC % ↑ |
|---|---|---|---|---|---|---|---|
| – | ns3-98k † | AR | 131M | **98.91** | 0.73 | 95.99 | 83.93 |
| – | nar-small-R16 † △ | NAR | 54M | **98.12** | 1.08 | 93.86 | 82.23 |
| – | e4 L3 † § | NAR | 54M | **97.30** | 1.70 | 91.21 | 80.05 |
| – | e4 L2 † § | NAR | 54M | **97.29** | 1.73 | 91.14 | 80.04 |
| – | e4 L1 † § | NAR | 54M | **97.16** | 1.94 | 90.64 | 79.66 |
| – | Hayai v2.5 Nova p384 | AR | 157M | **96.63** | 2.38 | 88.20 | 75.59 |
| – | Hayai v2.5 Nova p512 | AR | 157M | **96.57** | 2.35 | 88.12 | 75.27 |
| – | LoopNAR-α L2 † ‡ | NAR | 50M | **94.74** | 3.30 | 83.91 | 74.08 |
| – | LoopNAR-α L3 † ‡ | NAR | 50M | **94.72** | 3.20 | 83.91 | 74.19 |
| – | LoopNAR-α L1 † ‡ | NAR | 50M | **94.15** | 3.92 | 82.23 | 72.63 |

</details>

- † 本评测集作者的模型（见[利益关联声明](#利益关联声明)）。
- ns3-98k 是作者发布的实验模型，按 Hard 选点，列在“更多模型”中，用 FP16 运行。
- ‡ 试验模型，未发布。L1/L2/L3 为解码器循环圈数，权重相同。
- § e4：作者此前的主线检查点（与 manga-ocr-nar-small 同一结构系列，按 3 圈训练），已作为参照模型发布（[muscgab/mangaocr-nar-looped-e4-exp](https://huggingface.co/muscgab/mangaocr-nar-looped-e4-exp)）。L1/L2/L3 为推理时的解码器圈数。
- ¶ manga-ocr-base-CPT-flex：mangaOCR（[kha-white/manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base)）由作者在 manga-ocr-nar-small 的训练数据上继续预训练；结构不变，换用 6,817 字的新词表，输入保持长宽比（最多 196 个 patch）。输出取自其发布包的 CUDA 路径，该路径在全部 7,789 框上与普通路径输出一致；编码器 fp16、解码器 fp32。224 × 224 的版本（manga-ocr-base-CPT）不列入。
- ∥ manga-ocr-nar-small-distil：由 manga-ocr-nar-small 蒸馏得到（保留 12 层编码器中的 6 层，解码器宽度 384，参数 30M），以 int8 量化训练。输出取自其发布的 CUDA 后端，在 fp16 中模拟 int8 运算。CPU 上以 int8 ONNX 运行（全部 7,789 框，按 RIN v1 计）：Xeon Gold 6148 上 EM 88.92（u8u8），M1 Pro 上 88.91（u8s8）。
- ◇ manga-ocr-charspot-small、manga-ocr-charspot-nano：逐字检测 + 学习的阅读顺序，没有文本解码器（架构记作“CharDet”）。输出取自随模型发布的 CUDA 后端：manga-ocr-charspot-small 为 fp32（缩放在 GPU 上做），manga-ocr-charspot-nano 的稠密网络为 fp16。两者也能在 CPU 上以 ONNX 运行（见模型页）。
- ◆ manga-ocr-charspot-v2（base、small、tiny、nano，2026-12-26 加入）：本评测集作者的逐字检测模型第二代（学习的阅读顺序，没有文本解码器；[发布包 2.2.0](https://github.com/muscgab/manga-ocr-charspot)；权重：[base](https://huggingface.co/muscgab/manga-ocr-charspot-v2-base), [small](https://huggingface.co/muscgab/manga-ocr-charspot-v2-small), [tiny](https://huggingface.co/muscgab/manga-ocr-charspot-v2-tiny), [nano](https://huggingface.co/muscgab/manga-ocr-charspot-v2-nano)）。输出取自各模型发布的 `model.onnx`（fp32），逐张识别，用发布包的 ONNX Runtime 后端在 CPU 上运行。停训和选发布断点时用过 Read v1.2（3,142 框）和 JMangaBench_Hard 固定的 500 框，所以 v1.2 那部分框上的成绩略偏乐观。没有用于此的 v1.3 新增 4,660 框上的 EM：base 96.18，small 95.34，tiny 94.85，nano 92.51。
- △ nar-small-R16：本评测集作者的实验模型，列在“更多模型”中、不排名；权重在 [muscgab/manga-ocr-nar-small](https://huggingface.co/muscgab/manga-ocr-nar-small/tree/r16) 的 `r16` 分支（不是正式发布，`main` 不变）。manga-ocr-nar-small 用真实漫画、长文本合成数据和它原来的训练集继续训练，输出长度从 64 字提高到 160 字；结构相同，只是输出位置从 65 个改为 161 个，CUDA 推理路径相同，fp16（权重为 fp16 做了等价缩放；fp16 与 fp32 输出在 7,789 框中 7,785 框相同）。它替换了同一训练系列更早的检查点 nar-small-R6（2026-10-22 上榜）。比较这一系列的训练方案时看过它在本版评测集上的成绩。
- ※ PaddleOCR-VL-1.6 manga LoRA v6：[sorryhyun/paddleocr-vl-1.6-manga-lora](https://huggingface.co/sorryhyun/paddleocr-vl-1.6-manga-lora/tree/57e7c65024d753022299340b3b9b6aafc158a79b/v6) 的 `v6` 目录（commit 57e7c650），在 [PaddlePaddle/PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) 上微调（视觉塔 LoRA，18 层解码器全量训练）；训练数据包括 Manga109-s 与 COO。在 Ascend 910B NPU 上以 bf16 运行，加载与生成用其模型卡的代码（每批 16 框、贪心解码、最多 80 个新 token；128 个测试框上 batch 16 与 batch 1 输出全部一致；7,789 个输出中 4 个达到 80 token 上限）。裁图与其他模型一样原样输入（其模型卡建议留 12% 边距）。预测文件保留其输出中的换行，RIN 会去掉。未跑拟声词集。
- \* LLM 识别器。hard 以外的 7,005 个标签就是三家一致的读法，因此这几行仅供参考，不参与排名（[附录 A4](APPENDIX_zh.md#a4-llm-参考分数不参与排名)）。
- 准确率各列用 batch = 1 的输出（PaddleOCR-VL-1.6 manga LoRA v6 为每批 16 框，见 ※）。一页的全部框作为一个 batch 识别时（输出见 `data/predictions/page/`），综合分变化不超过 0.02。
- EM NFKC：只做 Unicode NFKC 后的完全匹配，供参考。它与 EM 的差距主要来自 RIN 合并的写法差异（见[评分](#评分)）。
- 参数量取自公开权重文件；mangaOCR 按 fp32 权重文件大小估算。
- 按板块、长度、文字类型的明细，以及 NFKC 结果，见[附录](APPENDIX_zh.md)。独立的拟声词集（380 框）上的分数见[附录 A7](APPENDIX_zh.md#a7-拟声词集)。

### 准确率

点击图片打开交互版（可切换板块：全部 / 新增 / 印刷 / 非印刷 / gold / hard）。勾选“更多模型”可查看实验模型和其他配置。

[![综合分与参数量](figures/accuracy_params.png)](https://muscgab.github.io/JMangaBench_Read/)

### 为什么不再列速度

原来列出的速度主要反映各家在加速实现上下了多少功夫，而不是模型本身：同样的权重、同一张 RTX 2080 Ti，作者的第一代 charspot base 模型（不在本榜单上）用 ONNX Runtime（fp32）每张裁图 15.2 ms，用专门为它写的 GPU 内核（fp16）是 3.7 ms（两个数字取自该模型的说明文档，计时用的裁图集合不同）。使用者多半把模型接进自己的程序和运行环境，这些数字预测不了他们实际得到的速度。本评测集和部分参评模型出自同一作者，而这些模型做过专门加速，这样比较对其他模型不公平。速度数据和速度图已于 2026-12-26 删除，含旧数据的最后一个版本见[提交 2b9162c](https://github.com/muscgab/JMangaBench_Read/tree/2b9162cf7ce398b829da0306b8c6d252d23f8061)。

## 数据

### 来源

独立画师在网上公开发布的黑白日文漫画页，为研究用途收集。来源类型与许可证与 [AnimeText](https://huggingface.co/datasets/deepghs/AnimeText) 一致。

| 规则 | 内容 |
|---|---|
| 发布时间 | 2025-10-01 至 2026-10-01（v1.2 的页面到 2026-03-10，新页面从 2026-03-10 起） |
| 画师 | 每位画师一页，共 1,847 位 |
| 颜色 | 黑白 |
| 内容分级 | 全年龄（6,229 框）、轻度敏感（1,560 框） |
| 语言 | 日文 |
| 排除画师 | 公开声明禁止转载或禁止 AI 使用的画师 |

### 与 AnimeText 的重合

全部 1,847 页均按图片 ID 核对（数据集版本取 2026-10-04）。

- [AnimeText](https://huggingface.co/datasets/deepghs/AnimeText)：0 页。其 735,060 个图片 ID（train、valid、test）最大为 8,475,567，发布于 2024-11-23。本评测集最小的页面 ID 为 10,053,471。
- [animetext-ocr](https://huggingface.co/datasets/JustANormalTinkerer/animetext-ocr)：0 页。其 496,601 个来源图片 ID 最大为 8,475,560。

### 选框与标注

全部框来自同一个候选池。页面按固定顺序处理；v1.2 覆盖截止页之前的页面，v1.3 加入截止页之后的页面。

**1. 检测**：AnimeText YOLO12x 检测器，置信度 ≥ 0.425。嵌套框保留小框。全年龄页保留全部框；轻度敏感页随机保留最多 8 框。共得到约 21,500 个候选框，分布在 2,524 页。

**2. LLM 识别**：各识别器独立工作，看不到其他识别器的输出。提示词见[附录 A3](APPENDIX_zh.md#a3-三个-llm-识别器)。

| 识别器 | 任务 | 识别框数 |
|---|---|---|
| GPT-6.1 Sol | 全量 OCR；字体分类（印刷 / 手写 / 艺术字）；文字类型；初筛 | 21,305 |
| GPT-6 Astra | OCR；入库审核；文字类型；语言标注 | 约 11,900 |
| Claude Opus 5.5 | 最后复审：只看裁图做 OCR；文字类型；标记被框边裁断、混入其他文字或非正文的框 | 9,083 |

**3. 排除内容**（Sol 初筛与 Astra 入库审核）：

- 场景文字：店名、站名、路牌、招牌、海报。
- 正文以外的文字：广告、水印、署名、大标题。
- 超大装饰拟声字（例如巨大的「ドドド」）。
- 残缺文字：被遮挡、涂抹、褪色、涂黑或严重裁断。
- 非日文文字。

难认、生僻、变形的字，长文本，艺术字，以及识别器把握低，均不作为排除条件。

**4. 评测集规则**（适用于 v1.3 全部框）：

| 规则 | 删除 |
|---|---|
| 画在气泡外的拟声词和拟态词（三家文字类型标签多数票；保留 v1.2 对照原页做出的个别调整） | 不进入候选 |
| 标签含加在没有浊音形式的字上的浊点（如 あ゛、ん゛） | 16 框（v1.2 中 8 框，新增中 8 框） |
| 只有呻吟或加重、没有词义的框。候选：不含汉字，且含 ♡、小写元音、ゔ 或同一字符连写之一的框；逐框人工判断 | 8 框（v1.2 中 5 框，新增中 3 框） |

**5. 新增框的标签**

| 情况 | 标签 | 框数 |
|---|---|---|
| 三家读法归一化后相同，Opus 未标记 | 一致读法（取 Sol 的写法） | 4,232 |
| 读法不同（保留 232）；读法相同但被 Opus 标记（保留 151）；两者都有（保留 45） | 人工决定：选一家读法、手动输入或丢弃（丢弃 63） | 428（hard） |
| 从一致框中均匀随机抽样，人工复核 | 300/300 正确 | （含在 4,232 中） |

v1.2 的标签没有改动。审核界面只显示三家 LLM 读法，不显示任何 OCR 模型的输出。

**标签质量**：新增一致框抽检 300 个、0 错，其错误率的单侧 95% 上界为 0.99%（Clopper–Pearson）；v1.2 的抽检为 200 个、0 错（上界 1.49%）。未经人工逐框确认的 6,523 个标签仅经抽检。

### 板块

| 板块 | 定义 | 框数 |
|---|---|---|
| all | 全部框 | 7,789 |
| new | v1.3 新增的框 | 4,660 |
| v1.2 kept | 从 v1.2 保留下来的框 | 3,129 |
| hard | 读法不一致或被 Opus 标记、由人工定标签 | 784 |
| gold | 全部人工确认的框（hard + v1.2 与 v1.3 的随机抽检） | 1,266 |
| printed | 三家字体标签多数为印刷体 | 5,877 |
| non-printed | 手写、艺术字或混合 | 1,912 |

### 开发用途说明

作者把 Read v1.2（3,142 框）用作 manga-ocr-nar-small 及其前代模型的开发集，用于模型选择、对照实验和错误分析。第二个开发集“Sol 手写”（同一候选池中被 GPT-6.1 Sol 判为手写的 2,248 框，标签为 LLM 读法）自 2026-10-09 起用于训练中验证、数据与结构对照和错误分析；它与 v1.3 新增框重合 1,021 框，即 1,110 个新增非印刷框中的 1,004 框，另有 17 个印刷框。合成训练数据的设计参考了在候选池上测得的汇总统计（不含 v1.2 的页面）；这些页面包含 4,660 个新框所在的页面。相关统计公开在 [`docs/pool_stats/`](docs/pool_stats/)。候选池和评测集的图片均未用于训练。新框上的分数见[附录 A1](APPENDIX_zh.md#a1-各板块准确率)，其中非印刷部分大多与 Sol 手写集重合。manga-ocr-base-CPT-flex 使用与 manga-ocr-nar-small 相同的训练数据；训练期间有两个中间检查点在 Read v1.3 上评测过，仅用于监控，发布的权重是训练最后一步的权重。charspot v2（2026-12-26 加入）用 Read v1.2（3,142 框）和 JMangaBench_Hard 固定的 500 框决定停训和选点。训练时去掉了文字与某个 Read 标签相同的 8 字及以上裁图；它的私有训练语料没有和评测集页面做整页去重，不能排除少量页面重合。它的伪标签由多个 OCR 模型投票得到，其中包括 Hayai v2.5 Nova 和 PaddleOCR-VL-For-Manga。

## 评分

预测和标签使用同一套归一化规则 **RIN v1.2**（Reading-Invariant Normalization，阅读等价归一化）。RIN 合并不影响阅读内容的写法差异。

| 规则 | 示例 |
|---|---|
| 宽度统一（全角 ASCII 转半角，半角假名转全角） | `！` → `!`，`ﾃｽﾄ` → `テスト` |
| 删除空白 | `あ い` → `あい` |
| 连续省略点 → `…` | `・・・`、`...`、`……` → `…` |
| 长横线 → `ー`；连续 `ー` → 一个 `ー` | `──` → `ー` |
| 波浪号 → `〜`；连续 `〜` → 一个 `〜` | `～～` → `〜` |
| 引号统一为 `"` / `'` | `〝 〟` → `"` |
| 浊点、半浊点写法统一 | `う゛` → `ゔ`，`あ゙` → `あ゛` |
| 兼容符号（v1.3 新增 `⁇`、`⊠`） | `⁉` → `!?`，`⁇` → `??`，`⊠` → `☒` |
| 实心心号 → `♡`（v1.3.1 新增） | `♥`、`❤` → `♡` |
| 星号 → `☆`（v1.3.2 新增） | `★`、`✩`、`⭐` → `☆` |

字符本身、小写假名、直角引号「」『』、`〇` 与 `○`、以及有无浊点均保持区分。标签只在汉字数字的零（与其他汉字数字相邻）处写 `〇`，其余圈号一律写 `○`（自 v1.3.3 起）。标签使用 `♡`。RIN v1.2 等于 Read v1.2 的 `r7` 加上 v1.3 的两条符号规则、v1.3.1 的心号规则和 v1.3.2 的星号规则。全部标签在 `r7`、RIN v1、RIN v1.1 下完全相同；在 RIN v1.2 下有 4 个标签改变（`★` → `☆`）。`eval/normalize/rin.py` 保留 RIN v1.1（`normalize_rin_v11`）和 RIN v1（`normalize_rin_v1`），用于复现 v1.3.1 和 v1.3 的数字。

**为什么用 RIN**：标签沿用识别器的写法，同一字形的写法并不统一，例如 `～` 有 326 框、`〜` 有 112 框，`…` 有 1,832 框、`・・` 连写有 260 框，`！` 有 868 框、`!` 有 560 框。一个对每个符号只用一种写法的模型，不做归一化就无法与全部标签一致。只做 NFKC 的完全匹配作为参考列出。

**指标**

- CER：编辑距离总和 / 标签总字数。
- EM：完全匹配的框所占比例。
- 综合分（排名指标）：1 − 归一化编辑距离（同 ICDAR 2019 ReCTS），印刷与非印刷等权平均：

$$s_i = 1 - \frac{\mathrm{ED}(p_i, g_i)}{\max(|p_i|, |g_i|)}$$

$$\text{综合分} = 100 \times \tfrac{1}{2}\left(\overline{s}_{\text{印刷}} + \overline{s}_{\text{非印刷}}\right)$$

## 参评模型

| 模型 | 权重 | 设置 |
|---|---|---|
| manga-ocr-base-CPT-flex † | [muscgab/manga-ocr-base-CPT-flex](https://huggingface.co/muscgab/manga-ocr-base-CPT-flex) | 编码器 fp16、解码器 fp32；随模型发布的推理包的 CUDA 路径（CUDA 图） |
| manga-ocr-nar-small † | [muscgab/manga-ocr-nar-small](https://huggingface.co/muscgab/manga-ocr-nar-small) | fp16；随模型发布的推理代码 |
| manga-ocr-nar-small-distil † | [muscgab/manga-ocr-nar-small-distil](https://huggingface.co/muscgab/manga-ocr-nar-small-distil) | fp16 模拟 int8；随模型发布的推理代码 |
| manga-ocr-charspot-small † | [muscgab/manga-ocr-charspot-small](https://huggingface.co/muscgab/manga-ocr-charspot-small) | fp32；随模型发布的 CUDA 后端（CUDA 图） |
| manga-ocr-charspot-nano † | [muscgab/manga-ocr-charspot-nano](https://huggingface.co/muscgab/manga-ocr-charspot-nano) | 稠密网络 fp16；随模型发布的 CUDA 后端（CUDA 图） |
| manga-ocr-charspot-v2-base † | [muscgab/manga-ocr-charspot-v2-base](https://huggingface.co/muscgab/manga-ocr-charspot-v2-base) | fp32；发布包 2.2.0 的 `model.onnx`，ONNX Runtime（CPU）；逐张识别 |
| manga-ocr-charspot-v2-small † | [muscgab/manga-ocr-charspot-v2-small](https://huggingface.co/muscgab/manga-ocr-charspot-v2-small) | fp32；发布包 2.2.0 的 `model.onnx`，ONNX Runtime（CPU）；逐张识别 |
| manga-ocr-charspot-v2-tiny † | [muscgab/manga-ocr-charspot-v2-tiny](https://huggingface.co/muscgab/manga-ocr-charspot-v2-tiny) | fp32；发布包 2.2.0 的 `model.onnx`，ONNX Runtime（CPU）；逐张识别 |
| manga-ocr-charspot-v2-nano † | [muscgab/manga-ocr-charspot-v2-nano](https://huggingface.co/muscgab/manga-ocr-charspot-v2-nano) | fp32；发布包 2.2.0 的 `model.onnx`，ONNX Runtime（CPU）；逐张识别 |
| nar-small-R16 † | [muscgab/manga-ocr-nar-small 的 `r16` 分支](https://huggingface.co/muscgab/manga-ocr-nar-small/tree/r16) | fp16；该分支的推理代码（`cuda` 后端） |
| e4 † | [muscgab/mangaocr-nar-looped-e4-exp](https://huggingface.co/muscgab/mangaocr-nar-looped-e4-exp) | fp16（训练代码）；解码器 1/2/3 圈 |
| LoopNAR-α † | 未发布 | fp16；解码器 1/2/3 圈 |
| Preview † | [muscgab/manga-ocr-nar-preview](https://huggingface.co/muscgab/manga-ocr-nar-preview) | fp16 |
| Hayai v2.1 | [JustANormalTinkerer/hayai-ocr-v2](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2)（main 分支 = v2.1） | 256 patch；贪心解码；fp16 |
| Hayai v2.5 Nova | [JustANormalTinkerer/hayai-ocr-v2.5-nova](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2.5-nova) | 256 / 384 / 512 patch；其余同上 |
| PaddleOCR-VL-For-Manga | [jzhang533/PaddleOCR-VL-For-Manga](https://huggingface.co/jzhang533/PaddleOCR-VL-For-Manga) | fp16；贪心解码；提示词 `OCR:`；批量推理使用逐图视觉注意力，每批最多 16 张 |
| PaddleOCR-VL-1.6 manga LoRA v6 ※ | [sorryhyun/paddleocr-vl-1.6-manga-lora](https://huggingface.co/sorryhyun/paddleocr-vl-1.6-manga-lora/tree/57e7c65024d753022299340b3b9b6aafc158a79b/v6) 的 `v6` 目录，commit `57e7c650` | Ascend 910B 上 bf16；模型卡代码：PEFT 合并 LoRA 后加载 `lm.safetensors`；提示词 `OCR:`；贪心解码；最多 80 个新 token；按裁图面积排序每批 16 框、左填充 |
| ns3-98k † | [ns3-98k](https://huggingface.co/muscgab/manga-ocr-ar-experimental/tree/ns3-98k) | FP16，编码与解码 CUDA Graph |
| Hayai v2.7 Supernova auto | [Supernova](https://huggingface.co/JustANormalTinkerer/hayai-ocr-v2.7-supernova/tree/d57661b3e03e3b60f2814a1c039b31e06091f8b0) | 模型卡默认的 `max_patches="auto"`，模型自带的生成代码，FP16 CUDA Graph；2026-12-26 时的权重 |
| baberuOCR v1.1 | [genshiai-daichi/baberu-ocr](https://huggingface.co/genshiai-daichi/baberu-ocr)（权重 = tag v1.1） | fp16；README 默认生成参数，但最多生成 128 个 token（README 默认 256；最长输出 100 个 token，没有触及上限） |
| mangaOCR | [kha-white/manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) | fp16；其余为 manga-ocr 包默认设置 |

同一输入下 fp16 与 fp32 的对比：Preview（260/260）、PaddleOCR-VL-For-Manga（65/65）、manga-ocr-nar-small（7,788/7,789）输出一致；LoopNAR-α L3 的 EM 为 83.61（fp16）与 83.62（fp32）（按 RIN v1 计）。其余模型未做对比。

## 利益关联声明

manga-ocr-nar-small、nar-small-R16、manga-ocr-nar-small-distil、manga-ocr-charspot-small、manga-ocr-charspot-nano、manga-ocr-charspot-v2-base / small / tiny / nano、manga-ocr-base-CPT-flex、e4、LoopNAR-α 和 Preview 是本评测集作者的模型。

- 标签来自三个第三方 LLM 和人工审核。审核界面只显示 LLM 读法，不显示任何 OCR 模型的输出。
- Read v1.2 在作者模型的开发中使用过（见[开发用途说明](#开发用途说明)）。v1.3 成形之前，有 1,021 个新框已在开发集中。charspot v2（◆）停训和选发布断点时用过 Read v1.2 和 JMangaBench_Hard 的 500 框。选框和标签不使用任何 OCR 模型的输出。
- 公开全部模型预测和评分脚本。

## 局限

- 6,523 个标签为三家一致的 LLM 读法，仅经抽检。
- 人工审核时预填了多数读法。
- hard 板块按 LLM 分歧和标记定义。
- 拟声词按 LLM 文字类型标签排除；标为对白的框未逐框核对。
- 评测框经 LLM 筛选，被判为无法辨认的框未收录。
- 所有框都由同一个检测器（AnimeText YOLO12x）裁出，是紧贴文字的文字块。成绩不一定适用于其他裁法：整个气泡（气泡检测器）或单行文字。用 AnimeText 系裁图训练的模型（包括我们的模型和 Hayai）在训练中见过类似的裁法。
- 单一来源类型（近期同人与原创作品）。

## 使用方法

```bash
pip install regex
python eval/score.py --pred my_preds.jsonl --name my_model --out results/my_model.json
```

`my_preds.jsonl`：每行一个框，`{"key": "10053471_0", "pred": "作戦を続行する"}`。缺少的 key 按空预测计。

| 位置 | 内容 |
|---|---|
| `data/gt.jsonl` | 7,789 框的标签和元数据 |
| `data/llm_readings.jsonl` | 每框的三家 LLM 读法 |
| `data/predictions/` | 榜单全部模型的输出（batch = 1 与整页；拟声词集在 `sfx_batch1/`） |
| `data/gt_sfx.jsonl` | v1.2 拟声词集（380 框），标签未改动；按 v1.3 设置的分数见[附录 A7](APPENDIX_zh.md#a7-拟声词集) |
| `eval/` | 评分脚本与 RIN 归一化代码 |
| `speed/` | 测速脚本（存档，不再更新） |
| [Hugging Face](https://huggingface.co/datasets/muscgab/JMangaBench_Read) | 原始分辨率裁图：`main/<key>.png`（split `test`） |

`gt.jsonl` 字段：`key`、`file`、`text`、`text_rin`、`n_chars`、`gold`、`gold_hard`、`gold_random_audit`、`printed`、`non_printed`、`font`、`role`、`orientation`、`crop_wh`、`page_id`、`box`、`rating`、`origin`（`v1.2` / `new`）、`review`。

仅用于评测，不得用于训练。

## 纠错

发现任何错误（标签错误、不该收录的框、评分问题），欢迎[提 issue](https://github.com/muscgab/JMangaBench_Read/issues)。修正会进入下一版，并记录在[附录 A6](APPENDIX_zh.md#a6-版本记录)。

## 许可证

数据与代码均为 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。

## 引用

```bibtex
@misc{jmangabench_read,
  title  = {JMangaBench\_Read: A Japanese Manga OCR Benchmark},
  year   = {2026},
  url    = {https://github.com/muscgab/JMangaBench_Read}
}
```
