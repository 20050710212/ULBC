# ULBC 研究观察站

**[打开公开仪表盘](https://20050710212.github.io/ULBC/)**　·　[AI PLC 专页](https://20050710212.github.io/ULBC/#plc)　·　[性能对照](https://20050710212.github.io/ULBC/#compare)　·　[复现实验](https://20050710212.github.io/ULBC/#trials)

AI Codec 与 AI PLC 的公开研究索引，关注超低码率语音通话的实现与评估。

最近检索于 2026-12-21（北京时间）。共收录 20 项研究和技术报告，其中 7 项优先复现。

可直接展开下方条目阅读，也可下载 [index.html](./index.html) 后在浏览器中打开交互式年度回顾。在线仪表盘从 [research.json](./research.json) 加载最新研究库。个人收藏与实验进度仅保存在本机浏览器，可用“个人进度”导出和导入。

文中数值来自论文或技术报告，复现实验为待验证方案。跨研究比较前应先核对数据集、时延、采样率、丢包模型及硬件。

## 量化与码率

### AKDQ

因果 MDCTCodec-S 在约 1 kbit/s 下，听测 MOS 从 2.44 升至 3.06。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**AKDQ: Adaptive Key-Delta Quantization for Low-Bitrate RVQ-based Neural Speech Codecs**

IEEE SPL · 2026-10-16 · 原文核对

1.0018 kbit/s 均值 · 16 kHz · 20 ms · 调度无额外前瞻

**方法**　相邻帧相似时，只编码当前潜变量与上帧重建值的残差。关键帧使用 4 个 1024 码字的码本，差分帧使用 1 个。调度器逐帧累计目标与实际用量之差，最多连续 3 个差分帧。

**评测条件**　LibriTTS test-clean，因果 MDCTCodec-S 与非因果 DAC 分别做同骨干对照。10 位听者，每条件 10 句，五分制 MOS。基线、微调方案各训练合计 40 万步。

**作者结果**　表 I 的 MDCTCodec-S 中，固定 RVQ 为 1000 bit/s，MOS 2.440 ± 0.260。AKDQ 为 1001.8 bit/s，MOS 3.060 ± 0.325，ViSQOL 3.906 升至 4.001。约 1.5 kbit/s 时两者 MOS 为 3.21 和 3.22，优势缩小。误差为 95% 置信区间半宽。

**计算与部署**　码流每帧含 1 bit 标志。按文中配置推算，关键帧 41 bit，差分帧 11 bit。调度不增加训练参数，未给出手机流式耗时。

**证据边界**　1.0 和 1.4 kbit/s 在 20 ms 下分别只有 20 和 28 bit。平均预算能满足，定长单帧仍会溢出。论文没有验证关键帧丢失或预测状态失配。直接替换且不微调会明显退化。

**建议复现**　固定编码器和解码器结构，分别训练固定 RVQ、浅层直编码、差分量化三组。先计入标志和对齐，再分别丢关键帧与差分帧，跟踪至下一关键帧及其后 5 帧。

**原始出处**　IEEE 早期访问 2026-10-16 · DOI 10.1109/LSP.2026.3744302 · arXiv:2610.39885v1 于 10-29 发布。式 2、6–8，表 I、II。

[查看原文](https://doi.org/10.1109/LSP.2026.3744302) · [预印本](https://arxiv.org/abs/2610.39885) · [全文](https://arxiv.org/pdf/2610.39885)

</details>

### CA2D

2.55 秒语音的算术码流合并后，固定头开销从约 138 降至 3.14 bit/s。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**2D Learned Speech Compression with Content-Adaptive Time-Frequency Modeling**

arXiv · 2026-12-03 · 原文核对

0.838 kbit/s 听测点 · 16/24/48 kHz · 分段处理

**方法**　将复数 STFT 组织为二维时频表示，按内容安排特征处理，训练时稳定熵跳过。把 11 条独立算术码流的长度字段合并，保留一个 8 bit 头。

**评测条件**　16 kHz LibriTTS，原实现每条流有 32 bit 长度头。主观测试 10 人，以 ECC 等为基线。原文也给出多采样率和不同片段长度的结果。

**作者结果**　同一段 2.55 s 语音，头开销从 352/2.55 降到 8/2.55 bit/s。另在 16 kHz 听测中，CA2D 的 837.6 bit/s 得分 92.50，ECC 的 952.3 bit/s 得分 92.00。听测差异不能单独归因于头压缩。

**计算与部署**　16 kHz 使用 69 M 参数、29 GMAC/s，GPU 推理内存 418 MB。流式实时实现列为后续工作。

**证据边界**　若每 20 ms 都独立携带 8 bit 头，算术换算为 400 bit/s。这是短包假设下的开销，未在论文中实测。合并多帧还可能增加等待和失步范围。

**建议复现**　保持同一套静态概率模型和符号序列，比较 20、40、80 ms 独立重置和跨包延续。记录净符号、超先验、终止、头、补齐五项，另测掉一包后的恢复帧数。

**原始出处**　arXiv:2612.04940v1 · 第 5 页码流合并、§4.5 图 7、附录表 A8。

[查看原文](https://arxiv.org/abs/2612.04940) · [全文](https://arxiv.org/pdf/2612.04940)

</details>

### EG-GRVQ

总码本数相同，通道按方差均衡分组后，声学量化 NMSE 从 0.852 降至 0.819。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Entropy-Guided GRVQ for Ultra-Low Bitrate Neural Speech Codec**

ICASSP · 2026-03-02 · 原文核对

0.6875 kbit/s · 24 kHz · 80 ms 码字间隔

**方法**　以通道方差近似信息量，避免高方差通道集中在某组。保留语义支路，声学支路使用两组、每组两级 RVQ。这里的熵用于指导分组。

**评测条件**　在 Mimi 框架中使用 5 个码本，12.5 帧/s。LibriTTS test-clean 200 条客观测试，输出降至 16 kHz。听测为 24 kHz，8 人、8 个片段。完整前瞻未确认。

**作者结果**　普通 GRVQ 与 EG-GRVQ 对比，PESQ 1.852 升至 1.881，STOI 0.889 升至 0.890，ViSQOL 2.464 升至 2.496。作者报告 MUSHRA 约提高 11 分。

**计算与部署**　8 张 A6000 为训练配置。没有给出手机端 RTF、峰值内存或分组后的访存开销。

**证据边界**　听测样本较少。码本利用率高不能单独证明听感提升，方差均衡也不能直接说明熵编码后字节数减少。

**建议复现**　用训练集校准固定通道排列，在 4 个声学码本下对比 1×4、2×2、方差均衡 2×2。按组导出利用率、困惑度、残差能量和高频峰命中率。

**原始出处**　arXiv:2603.01476v1 · 表 1–3、图 3–5。

[查看原文](https://arxiv.org/abs/2603.01476) · [全文](https://arxiv.org/pdf/2603.01476)

</details>

### StreamLSC

将熵模型改成逐块因果计算，80 ms 至 640 ms 的 ViSQOL 差距仅 0.0062。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Frame-Wise Streaming for Efficient Learned Speech Compression**

arXiv · 2026-10-15 · 论文摘录

1.10 kbit/s 听测点 · 16 kHz · 每次新增 80 ms

**方法**　边界缓存因果卷积处理局部上下文，帧内归一化避免跨块统计泄漏，RWKV 循环状态为主干和熵模型提供历史。

**评测条件**　LibriTTS test-clean 和 test-other，15 人 MUSHRA。16 kHz 下每块新增 1280 样点，并复用 350 样点，STFT 帧移 160 样点。另有帧长消融。

**作者结果**　80 ms 与 640 ms 块的 ViSQOL 分别为 4.8257、4.8319。1.1 kbit/s 听测平均 92.8，隐藏参考 95.3。论文摘要中的 BD-rate 为多点统计，不能直接换算为某一帧的节省比例。

**计算与部署**　149.2 M 参数，RTX 4090 上 RTF 0.0539，FunCodec 对照 0.00545。未取得手机端测量。

**证据边界**　帧级因果依赖整个当前块。80 ms 训练段、80 ms 传输帧和实际启动等待是三个不同概念。短包终止开销与丢包后状态恢复仍待核算。

**建议复现**　固定 80 ms 训练段，在段内做 4 次 20 ms 推理。用相同初态比较整段和分帧输出、量化符号、算术码长，明确历史缓存与统计量来自哪里。

**原始出处**　arXiv:2610.21998 · 摘要、表 I/III 及听测段落摘录。样例页已核对项目标题。

[查看原文](https://arxiv.org/abs/2610.21998) · [音频样例](https://buhaneryu.github.io/Voice_Demo_Website/)

</details>

### P2PSynCodec

伪量化器从 1 个增至 5 个时，UTMOS 上升，STOI 和 ViSQOL 同时下降。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**An Ultra-Low-Bitrate Neural Speech Codec with Plain-to-Pseudo Synergistic Vector Quantization**

Interspeech · 2026-06-04 · 原文核对

0.50 kbit/s · 16 kHz · 20 ms 步长 · 双向网络

**方法**　只发送一个实际码本的索引，在接收侧利用已传表示构造多层伪量化特征，训练时由 RVQ 教师引导，尝试用预测替代部分传输开销。

**评测条件**　LibriTTS 16 kHz，码本步长 320 样点。另测 48 kHz VCTK。表 2 固定 0.5 kbit/s 改变伪量化器数量，合成器使用 BiLSTM。

**作者结果**　1 个增至 5 个时，UTMOS 3.787 升至 3.986，STOI 0.845 降至 0.798，ViSQOL 3.551 降至 3.208。3 个时 UTMOS 3.947，STOI 0.823。

**计算与部署**　表 1 报告 22.99 M 参数、3.31 G FLOPs。双向层需要未来上下文，未见可部署的流式时延。

**证据边界**　更自然的合成可能偏离原内容。与更高码率对照时，ABX 未发现显著差异不能证明严格等效。

**建议复现**　先把双向预测器换为受限因果网络，逐档增加预测级数。对音素混淆、说话人相似性和高频伪峰做独立回归测试。

**原始出处**　arXiv:2606.05876v1 · DOI 10.21437/Interspeech.2026-3506 · 表 1–2、图 3。

[查看原文](https://www.isca-archive.org/interspeech_2026/jiang26h_interspeech.pdf) · [音频样例](https://pb20000090.github.io/P2PSynCodec/) · [预印本](https://arxiv.org/abs/2606.05876)

</details>

## AI PLC 与冗余对照

### DDSN

40% 突发丢包下，PLCMOS 从 2.84 升至 3.94，盲测集增幅缩小至 0.13。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**DDSN: A Physics-Aware Decoupled Dual-Stream Network for Speech Packet Loss Concealment**

Interspeech · 2026-09-27 · 原文核对

接收端恢复 · 16 kHz · 32 ms 窗 · 4 ms 帧移

**方法**　单独建模幅度和包裹相位，用幅度特征引导相位预测。SARG 对幅相之间的信息传递做缩放与残差控制，正弦和余弦表示减轻相位跳变。

**评测条件**　16 kHz VCTK，Gilbert–Elliott 突发丢包模型，PLR 10%–50%。另测 Interspeech 2022 PLC 挑战盲集。与 cplx-bin2bin 比较。文中给出因果卷积与 TCN，无发送端冗余设计。

**作者结果**　PLR 40% 时，PESQ 1.95 升至 2.17，PLCMOS 2.84 升至 3.94。盲集 PESQ 3.16 升至 3.25，PLCMOS 3.95 升至 4.08，STOI 均为 0.93。同模型消融中，普通门控换成 SARG 后，40% 条件下 PLCMOS 从 3.22 升至 3.94。

**计算与部署**　15.37 M 参数。未见手机 RTF、峰值内存或 P99。32 ms 分析窗与 4 ms 帧移不代表网络包长。

**证据边界**　损伤在波形域模拟，未证明接入有状态神经解码器的效果。连续丢包长度分布和完整 STFT 前瞻未确认。PLCMOS 是预测指标，不能折算成人工 MOS。

**建议复现**　用同一批解码器输出和同一组掩码，对比原 PLC、幅相双流、双流加 SARG。单列连续丢失 20/40/60/100 ms 与恢复首帧，先验证幅相引导是否能降低爆音。

**原始出处**　DOI 10.21437/Interspeech.2026-1295 · 按会议首日标注。目录题名为 Physics-Aware，PDF 首页为 Wrapped-Phase-Aware。表 1–3。

[查看原文](https://www.isca-archive.org/interspeech_2026/tian26b_interspeech.pdf) · [会议目录](https://www.isca-archive.org/interspeech_2026/tian26b_interspeech.html)

</details>

### TTT-PLC

在 PLC Challenge 2022 的 966 条样本上，FRN 因果更新将 PESQ 从 2.282 提至 2.371。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Self-Supervised Test-Time Tuning for Packet Loss Concealment**

arXiv · 2026-07-02 · 论文摘录

接收端自适应 · FRN 48 kHz · 因果回放

**方法**　对已经正确收到的语音再次施加模拟遮挡，生成自监督任务。因果分支只用已结束的块更新权重，影响后续输出，不回写已播放样本。

**评测条件**　FRN 语音模型，对照冻结权重与因果回放。使用 PLC Challenge 2022 短句以及 LibriSpeech 长语音。原测试轨迹的精确 PLR 和连丢分布未核实，无新增发送比特。

**作者结果**　表 II 短句中，PESQ 2.2816 升至 2.3706，PLCMOS-NI 2.6672 升至 2.9352，STOI 0.8854 升至 0.8910。长音频的起始区段获益很小。

**计算与部署**　表 III 的单 GPU Python 实现中，冻结 FRN 的 RTF 为 0.31，因果处理为 0.66。非因果多遍方案不计入实时结论。 因果回放采用 128 帧历史和 6 轮回放。

**证据边界**　因果更新也需要反向传播。官方仓库 README 仍为占位说明，未将其计为可运行代码。未验证手机端更新峰值或通话换人后的退化。

**建议复现**　先做离线上限评估，比较冻结、仅更新少量归一化参数、全量回放。在短句、换人和静音切换处分组，独立计时更新线程对解码 P99 的影响。

**原始出处**　arXiv:2607.01823 · 表 I–III 摘录。已核对作者仓库 README，尚待实现与检查点。

[查看原文](https://arxiv.org/abs/2607.01823) · [仓库占位页](https://github.com/MLSpeech/TTT-PLC)

</details>

### Signal · Opus DRED

Signal 报告丢包率超过约 10% 时，需要 PLC 补偿的量通常减少一半或更多。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Deployment experience with Opus DRED (draft-ietf-mlcodec-opus-dred)**

IETF MLCodec · 2026-11-18 · 部署报告

初始 32 kbit/s CBR · 20 ms 子帧 · 包长最高 120 ms

**方法**　后续包携带先前语音的神经冗余表示。抖动缓冲区能在播放截止前拿到冗余时，优先利用它恢复丢失内容。属于发送端辅助恢复。

**评测条件**　2026 年 7 月以来 Signal 一对一及群组通话，CBR 配合 DTX。冗余覆盖多包，观测来自有限日志与模拟测试。未报告完整 PLR 分布、连丢包数或采样率。

**作者结果**　部署方称长包模式下旧带内 FEC 能恢复最后 20 ms，DRED 可覆盖整个丢包及部分连续丢包。丢包超过约 10% 时，需隐藏的量通常下降至少一半。没有给出受控的主观分增量。

**计算与部署**　报告称运行时加载的权重约 2 MB。固定包长时，冗余占用原有包内语音预算，仍需等待后续包到达。未披露设备功耗与尾延迟。

**证据边界**　正式部署经验与可控实验的证据强度不同。不能把隐藏量减半理解为质量提高一倍。32 kbit/s 的带宽分配无法直接套用于 1 kbit/s。

**建议复现**　同一总码率和播放截止时间，对照无冗余、少量冗余和纯接收端 PLC。报告可及时恢复比例、超时比例、无损网络音质代价与端到端时延。

**原始出处**　Signal 工程师于 2026-11-18 在 IETF MLCodec 列表发布的部署记录。日期指新经验报告，DRED 技术更早。

[查看原文](https://mailarchive.ietf.org/arch/msg/mlcodec/28rpC243t2SZLHxb2xfg-fwR6wo/) · [集成提交](https://github.com/signalapp/webrtc/commit/a75b0fbe22e233180529d1db8cd47d620f7c88cd) · [IETF 草案](https://datatracker.ietf.org/doc/draft-ietf-mlcodec-opus-dred/)

</details>

## 高频重建

### HARP

同一 DAC 主干加入分带监督后，2.6 kbit/s 语音 SI-SDR 从 3.74 升至 4.41 dB。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**HARP: Harmonic-Aware Residual Partitioning for Neural Audio Codecs**

Interspeech · 2026-07-18 · 原文核对

2.6–7.7 kbit/s · 44.1 kHz · 512 样点步长 · 约 11.6 ms

**方法**　把 RVQ 级分组，解码前 k 组的累积表示。相邻两次解码的波形差代表新增贡献，用可学习分带目标约束这部分信号。推理仍使用原有量化和解码结构。

**评测条件**　语音用 LibriTTS。另用 500 个合成音，F0 为 50–200 Hz，每个含 20 个泛音，分相位对齐和独立随机相位两组。MUSHRA 混合语音、音乐和一般音频。

**作者结果**　7.7 kbit/s 语音 SI-SDR 从 9.75 升至 10.71 dB。对齐合成音的相位相干度由 0.967 升至 0.988，幅度 RMSE 由 1.93 降至 1.83 dB。随机相位时，幅度 RMSE 反由 3.42 升至 4.03 dB。

**计算与部署**　9 个 1024 项码本，按 3/2/2/2 分组。4 张 A100 上训练耗时约为原 DAC 的 2–3 倍，推理结构保持不变。未核到 ARM 流式时延和总前瞻。

**证据边界**　20 个泛音即使加上基频，最高也仅约 4.2 kHz，无法覆盖完整 4–7 kHz。表 3 比较了学习中心和经验谱重心，两者统计口径不同。

**建议复现**　先不训练，逐级保存 D(q₁…qₖ) − D(q₁…qₖ₋₁)。用延伸到 7 kHz 的合成谐波和真实有声片段分别测峰位、相对幅度、伪峰与能量。再决定是否加入分带训练监督。

**原始出处**　arXiv:2607.16657 · DOI 10.21437/Interspeech.2026-1759 · 式 12，表 2–6。仓库提供训练、导出和权重入口。

[查看原文](https://www.isca-archive.org/interspeech_2026/yang26k_interspeech.pdf) · [代码](https://github.com/QiaoyuYang/harp-codec) · [权重](https://huggingface.co/KelvinYang/harp-codec) · [预印本](https://arxiv.org/abs/2607.16657)

</details>

### VoCodec · 清浊分配

浊音帧 LSD 从 0.740 降至 0.700 dB，清音帧却从 0.620 升至 0.645 dB。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**VoCodec: A Low-bitrate Streamable Neural Speech Codec with Voicing-driven Quantization**

Interspeech · 2026-06-04 · 原文核对

1.10 kbit/s 均值 · 16 kHz · 20 ms · 因果

**方法**　清浊检测决定每帧启用的量化级数。浊音用一级标量量化加两级向量量化，清音仅用一级标量量化，每帧另发送 1 bit 清浊标记。

**评测条件**　Jiang 等，LibriTTS test-clean，16 kHz，对比同码率 StreamCodec。另有 VCTK 48 kHz 实验，本条仅列宽带结果。码率为 50 × (11 + 20R) bit/s，R 为浊音帧比例，文中 R = 0.55。

**作者结果**　对比 StreamCodec，ViSQOL 4.048 升至 4.115，MUSHRA 69.64 升至 75.18。表 3 显示浊音谱失真改善，同时清音谱失真上升。整体 LSD 从 0.918 降至 0.896 dB。

**计算与部署**　表 1 报告 9.31 M 参数、2.62 G FLOPs。推算清音帧 11 bit、浊音帧 31 bit，瞬时等效码率 0.55–1.55 kbit/s。未见手机分段耗时。

**证据边界**　图 4 显示频谱形态，表 3 的分组 LSD 仍为宽频段指标。没有单列 4–7 kHz 谐波位置，也没有单列齿音辨识。连续浊音会提高实际码率。

**建议复现**　固定总比特数，比较等分配、清浊两档、清浊加高频摩擦音保护三组。浊音按参考 F0 匹配谱峰，清音单列 /s/、/ʃ/、/ɕ/ 的谱重心和盲听。

**原始出处**　arXiv:2606.05892v1 · DOI 10.21437/Interspeech.2026-466 · 式 6、表 1/3、图 4。与 Yang 等同名工作分开收录。

[查看原文](https://www.isca-archive.org/interspeech_2026/jiang26b_interspeech.pdf) · [音频样例](https://pb20000090.github.io/VoCodec/) · [预印本](https://arxiv.org/abs/2606.05892)

</details>

### HFSWO

相对 AP-BWE，4–8 kHz 能量比误差下降 56%。谐波峰位仍需单独验证。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**High Frequency Safeguard and Weighted Objective Scoring Bandwidth Extension**

arXiv · 2026-11-01 · 论文摘录

带宽扩展 · 无编码码率 · 含 8 至 16 kHz 扩展 · 前瞻未核实

**方法**　训练时限制高频能量占比持续过高的帧，同时以谱平坦度、谱重心和滚降点约束形态。可借用训练损失，无需完整移植带宽扩展网络。

**评测条件**　英语 VCTK 和法语 MLS。评测包含 4 至 16、8 至 16 和 16 至 48 kHz 等设置，MLS 未测 48 kHz。表 2 与 AP-BWE 比较分带误差。

**作者结果**　在 4–8 kHz，作者给出的分带能量比、K 加权响度及活跃语音能量比误差分别下降 56%、28.2% 和 58.4%。频谱示例展示高频细节。

**计算与部署**　表 4 报告约 18.3 M 参数，延迟 15.54 ms，对照 AP-BWE 为 14.93 ms。两个判别器只参与训练。计时窗口与具体硬件未核实。

**证据边界**　任务为缺带重建。分带能量和响度都无法判断谱峰是否对准参考信号的整数倍基频，跨说话人统计结论也有限。

**建议复现**　保持 CNN 和量化器不变，训练原损失、增加高频能量约束、再加频谱形态约束三组。对 4–7 kHz 做增益匹配前后双评估，检查假谐波与齿音发闷。

**原始出处**　arXiv:2611.02235 · 表 2、4 与图 2。全文索引摘录，4–8 kHz 结果不等同 4–7 kHz。

[查看原文](https://arxiv.org/abs/2611.02235)

</details>

### IBPCodec

先传低频再预测高频，摘要报告 0.35 GMAC/s，适合作为低复杂度结构对照。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**IBPCodec: A Low-Bitrate Lightweight Speech Codec With Inter-Band Prediction**

ICASSP · 2026-04-21 · 摘要核对

1–3 kbit/s · 16 kHz · 帧长和前瞻待核

**方法**　只从低频带提取主要编码特征并量化。解码端通过频带间预测模块 IBPM，从低频内容推断高频信息，降低编码侧处理量。

**评测条件**　IEEE 摘要确认 16 kHz、1–3 kbit/s。未取得足以核验数据集、分频点、损失函数或听测基线的正文。

**作者结果**　可核实的量化结果为复杂度 0.35 GMAC/s。作者称音质有竞争力，未核到同条件分数，因此不纳入音质对照图。

**计算与部署**　计算量为摘要数值，是否包含所有预处理、编码、解码及非 MAC 工作待核对。没有确认 ARM 实测。

**证据边界**　低频有足够线索时，带间预测更有希望。摩擦音的高频噪声和低频的相关性应单测，未证明该模型恢复 4–7 kHz 的真实谱峰。

**建议复现**　固定低频分支，分别加入无额外比特的带间预测和 1–2 bit 高频包络辅助。辅助比特从相同总预算内扣除，按浊音、爆破音、齿音对比。

**原始出处**　IEEE Xplore 收录 2026-04-21 · DOI 10.1109/ICASSP55912.2026.11462198 · 仅摘要。

[查看原文](https://doi.org/10.1109/ICASSP55912.2026.11462198) · [IEEE 记录](https://ieeexplore.ieee.org/abstract/document/11462198)

</details>

### HCGAN

用低频谐波矩阵预测高频结构，适合检验 4–7 kHz 谐波间距能否恢复。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**HCGAN: Harmonic-Coupled Generative Adversarial Network for Speech Super-Resolution in Low-Bandwidth Scenarios**

ICASSP · 2026-04-21 · 摘要核对

带宽扩展 · 无编码码率 · 4 或 8 kHz 输入 · 16 kHz 输出

**方法**　一支提取谱特征，另一支通过时间与谐波模块从低频谐波矩阵估计高频分量，加入 Mamba 模块降低参数量。

**评测条件**　ICASSP 会议摘要列出两种上采样条件。相关期刊版提到与 TUNet 和 NVSR 对比。数据集、步长和具体前瞻未核实。

**作者结果**　公开摘要列出约 4.7 M 参数。作者报告 LSD 和 PESQ 有改善，但未核到足以同表引用的数值。

**计算与部署**　参数量不等于计算量。手机端内存、延迟和 RTF 未确认。

**证据边界**　上采样输入仍保留低频周期线索。需要检查经历 1 kbit/s 量化后，谐波预测是否会传播原有基频错误。

**建议复现**　分别从干净低频和编解码后低频预测高频。再提供参考基频作为上限，区分低频线索丢失和高频生成能力不足。

**原始出处**　IEEE Xplore 于 2026-04-21 收录会议版，文献号 11462170。相关期刊版合并列示，未重复计数。

[查看原文](https://ieeexplore.ieee.org/abstract/document/11462170) · [期刊版本](https://doi.org/10.1109/TASLPRO.2026.3675815)

</details>

### UMelCodec

325 bit/s 下，移除量化前的低维投影后，ViSQOL 从 3.80 降至 3.68。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**UMelCodec: An Ultra-Low-Bitrate and Lightweight Mel-Domain Neural Speech Codec**

arXiv · 2026-11-19 · 原文核对

0.325 kbit/s · 16 kHz · 40 ms 码字间隔

**方法**　先编码梅尔谱，再由 MDCT 声码器合成。训练中使用抗混叠周期激活、多尺度梅尔谱判别器与低维码本检索。每秒 25 个索引，每索引 13 bit。

**评测条件**　LibriTTS test-clean 与 test-other。相同码率下与 DAC、BigCodec、FocalCodec 等比较。表 II 的三个消融分别去掉判别器、抗混叠滤波和 VQ 分解。

**作者结果**　test-clean 的完整模型 ViSQOL 为 3.80，三项单独移除后分别为 3.75、3.76 和 3.68。test-other 听测 MOS 为 3.30，FocalCodec 为 3.64。

**计算与部署**　19.67 M 参数，1 s 语音为 1.93 G MACs。Xeon E5-2680 v3 与 RTX 3090 的 RTF 分别为 0.120 与 0.006。

**证据边界**　未确认完整实时前瞻。整体重建指标改善并未直接量化 4–7 kHz 谐波。相同码率下听感和谱距离可能指向不同结论。

**建议复现**　先固定码本、训练数据和声码器，只改变投影维数与抗混叠开关。浊音分带比较峰位和谱包络，齿音比较高频谱平坦度。

**原始出处**　arXiv:2611.25569v1 · 表 I、II。样例页已核对。

[查看原文](https://arxiv.org/abs/2611.25569) · [音频样例](https://redmist328.github.io/UMelCodecDemo/) · [全文](https://arxiv.org/pdf/2611.25569)

</details>

## 端侧推理

### TinyCall

树莓派 3 B+ 上，RVQ 对照中量化占耗时的 78.7%，改用 RFSQ 后整链 RTF 低于 1。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Narrowband Voice Communication Using Streaming Neural Compression**

arXiv · 2026-09-21 · 论文摘录

2.30 kbit/s 码字 · 16 kHz · 20 ms · 额外等待 1 帧

**方法**　四级残差有限标量量化分配 15、15、8、8 bit，避免大码本最近邻查找。解码器缓存 5 个潜变量，用当前帧重建前一帧的重叠相加信号。

**评测条件**　LibriSpeech 与 EmoVoice-DB，16 kHz。在 Raspberry Pi 3 Model B+ 上用 ExecuTorch 测流式性能，RVQ 对照采用输入长度 3、解码缓存 5。

**作者结果**　流式 RFSQ 的 PESQ/STOI 为 1.2994/0.8013，RVQ 为 1.4214/0.8418。移除一帧等待后，PESQ 为 1.2600。质量与速度的取舍可直接用来设计消融。

**计算与部署**　773,824 参数。RVQ 对照每步耗时 61.66 ms，其中量化 48.50 ms，RTF 3.09。RFSQ 在所测缓存配置均低于 1，未确认手机 P99。

**证据边界**　这是 ARM 单板机，结果受码本搜索实现影响。46 bit/帧高于目标预算，不能按码率比例直接外推质量或速度。

**建议复现**　在 A78 上同帧长比较优化后的 RVQ 与 RFSQ，统一单线程、频率、预热和输出质量要求。分别计时距离计算、查表、码字打包和状态拷贝。

**原始出处**　arXiv:2609.25379 · 表 2、图 3。按论文索引摘录整理，未核对全文版本记录。

[查看原文](https://arxiv.org/abs/2609.25379)

</details>

### T-Mimi

Galaxy S22 上，每 80 ms 音频的平均解码耗时从 42.1 ms 降至 4.4 ms。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**T-Mimi: A Transformer-based Mimi Decoder for Real-Time On-Phone TTS**

arXiv · 2026-01-27 · 原文核对

仅 TTS 解码 · 24 kHz · 每块 80 ms

**方法**　用窗口式 Transformer 和线性投影替换解码器的反卷积上采样，配合量化感知训练，减少移动端不易高效执行的操作。

**评测条件**　Samsung Galaxy S22 的 TTS 系统。CNN-Mimi 窗长 5、窗长 2 与 T-Mimi 对比。另用 200 对样本、每对 10 名评价者比较浮点模型。

**作者结果**　三者耗时为 42.1、18.0、4.4 ms。按每次输出 80 ms 计算，T-Mimi 平均解码 RTF 约 0.055。浮点人评胜率差 2.32 个百分点，95% 区间跨零。

**计算与部署**　T-Mimi 磁盘占用 68.7 MB，CNN 对照 81.0 MB。测试同时改变结构与精度，不能把全部加速归于单个算子。

**证据边界**　只测 TTS 解码，未测通话编码、量化、调度抖动或双工。浮点听测也不能替代最终混合精度版本的听测。

**建议复现**　以同一 CNN 解码器为起点，按反卷积与线性投影、浮点与量化交叉成四组。保留相同帧长和状态规模，分别记录逐层耗时、P99 与峰值内存。

**原始出处**　arXiv:2601.20094v1 · 表 1–3、§4.2.3。

[查看原文](https://arxiv.org/abs/2601.20094) · [全文](https://arxiv.org/pdf/2601.20094)

</details>

### VoCodec · LRAC

LRAC 盲测补充结果中，1 kbit/s 干净语音 MUSHRA 为 65.20，挑战基线为 17.92。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**VoCodec: An Efficient Lightweight Low-Bitrate Speech Codec**

arXiv · 补充实验 · 2026-01-19 · 原文核对

1.0 / 6.0 kbit/s · 24 kHz · 10 ms 帧移 · 总延迟 30 ms

**方法**　Yang 等的频域路径利用 ConvNeXt 与 iSTFT 合成，避免解码器反卷积。RVQ 每级有 1024 个码字，每秒 100 帧，每级占 1 kbit/s。

**评测条件**　2025 LRAC 系统的 2026 年论文补充了盲测结果。Track 1 对照官方基线，独立评估干净语音、真实轻噪和混响、同时说话与可懂度。

**作者结果**　表 3 的 1 kbit/s 模式中，干净语音 MUSHRA 17.92 升至 65.20，轻噪和混响 DMOS 1.31 升至 2.74，同时说话 DMOS 1.26 升至 1.70。

**计算与部署**　3.47 M 参数，整体 349.29 MMAC/s，接收端 144.82 MMAC/s。30 ms 包含 10 ms 缓冲和 20 ms 算法延迟。带前端增强的 Track 2 为另一配置。

**证据边界**　原模型在 2025 报告已有披露，此处只将新增盲测作为更新。挑战基线在该档较弱，未见 ARM 按帧实测。与清浊分配的同名论文无关。

**建议复现**　在相同算力预算下，比较时域上采样和复谱加 iSTFT。将网络耗时与 FFT、重叠相加、状态搬运分列，再比较 4–7 kHz 清辅音恢复。

**原始出处**　2026-01-19 是 arXiv:2601.13055v1 更新日期。§3.2、表 3–4 对照 2025 LRAC 技术报告。

[查看原文](https://arxiv.org/abs/2601.13055) · [音频样例](https://acceleration123.github.io/) · [2025 原报告](https://crowdsourcing.cisco.com/lrac-challenge/2025/assets/files/2025_lrac_challenge_technical_report_track1_nju-aalab_and_track2_leyan.pdf)

</details>

### ContextCodec

骁龙 8 Gen 3 CPU 上 RTF 为 0.4886，测量输入为整段 10 秒语音。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**ContextCodec: Content-Focused Context Guidance for Ultra-Low Bitrate Speech Coding**

arXiv · 2026-06-09 · 论文摘录

0.5 / 1.0 kbit/s · 16 kHz · 非流式 · 10 s 输入

**方法**　将声学信息与音素内容引导分开建模，借助音素对齐进行监督。把内容特征注入解码各阶段，以有限标量量化和自回归修正提高可懂度。

**评测条件**　VCTK 6000 句及 Common Voice 21.0 的 10 种语言，每种 300 句。Whisper-Turbo 设置语言后计算 WER。运行速度为预热后十次平均。

**作者结果**　500 至 1000 bit/s 时，VCTK WER 从 5.85% 降至 2.25%，多语言 WER 从 52.11% 降至 28.31%。不同语言与语料的差距很大。

**计算与部署**　78.61 M 参数，作者列出 22.55 GMACs，A100 的 RTF 为 0.0029，骁龙 8 Gen 3 CPU 的 RTF 为 0.4886。编码和解码时间未拆分。

**证据边界**　作者将流式实现列作后续工作。10 秒整段平均不能外推成每 20 ms 处理 9.77 ms，缺少逐帧 P99、核型和峰值内存。

**建议复现**　先按相同文本和说话人比较整段、80 ms 分块与连续 20 ms 驱动，记录质量损失和逐帧耗时。再单独验证音素监督对中文擦音混淆的影响。

**原始出处**　arXiv:2606.10591 · 表 1、3 及结论摘录。

[查看原文](https://arxiv.org/abs/2606.10591)

</details>

### 手机解码能耗

同一 Android 手机测得，EnCodec 6 kbit/s 每秒音频的增量解码能量为 0.257 J。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**Measurement-Based Bitrate-Energy-Quality Analysis of Neural Audio Codec Decoders on Laptop and Phone Platforms**

arXiv · 2026-09-28 · 论文摘录

3 / 6 / 16 kbit/s · 24 kHz · 仅解码 · 稳态

**方法**　在每个平台上扣除空闲功耗，除以解码音频时长。另建模网络每比特能耗，计算码率降低能抵消解码增耗所需的条件。

**评测条件**　VCTK 语音按 ViSQOL 共同范围内的邻近工作点配对。Android 16，XNNPACK 与 MediaCodec，电池放电遥测。手机与电脑的计量边界不同。

**作者结果**　手机上每秒音频的增量解码能量中位数，EnCodec 6 kbit/s 为 0.257 J，HILCodec 3 kbit/s 为 1.74 J，DAC 6 kbit/s 为 4.08 J，AAC-LC 16 kbit/s 为 0.00909 J。

**计算与部署**　仅解码，不含编码和实际射频发送。文中估算 EnCodec 相对 AAC-LC 的能耗平衡点约 24.8 mJ/kbit。未取得逐帧 P99。

**证据边界**　匹配工作点并非严格同分、同码率或同运行库。不能据此认定低码率会让整机更省电，也不能据此判断实时性。

**建议复现**　在同台手机、相同音频路由和温度下分别跑空闲、解码、编码、全双工四组。记录每秒音频焦耳数、RTF 和峰值 RSS，网络能耗单列。

**原始出处**　arXiv:2609.34524 · 日期按 JST 索引记录。语音匹配点与测量方法据论文摘录。

[查看原文](https://arxiv.org/abs/2609.34524) · [JST 索引](https://jglobal.jst.go.jp/en/detail?JGLOBAL_ID=202602215119387655)

</details>

### ZipCodec

桌面 i7 每个 160 ms 步长的 P99 为 124.68 ms，适合借鉴尾延迟测法。

<details><summary>研究方法、实验条件、复现建议与来源</summary>

**ZipCodec: Ultra-Low-Frame-Rate Streaming Speech Coding**

arXiv · 2026-09-10 · 论文摘录

0.80 kbit/s · 16 kHz · 160 ms 块 · 6.25 Hz

**方法**　将 16 个 10 ms 特征帧组成一个块。用 64 维、每维 4 级的球面标量量化，得到 128 bit/块。项目提供流式推理和 ONNX 导出示例。

**评测条件**　40.96 秒流，batch 1。CPU 为 i7-10875H，GPU 为 RTX 3070。计时排除了录放缓冲、传输、重采样和网络等过程。

**作者结果**　CPU 和 GPU 的每步 P99 分别为 124.68 和 12.71 ms。作者速度口径分别约 1.33× 和 13.96× 实时。取倒数换成耗时除以音频时长，CPU 约 0.75。 表 2 的 LibriSpeech test-clean 重合成结果为 UTMOS 3.89、dWER 2.83。

**计算与部署**　842 M 参数，GPU 单流峰值约 3.33 GiB。理论成块等待 160 ms。未给出相同设置下的手机结果。

**证据边界**　流式吞吐达标仍可能存在较长交互延迟。160 ms 步长的尾延迟不能直接与 20 ms 通话帧比较，均值倒数也不是 P99。

**建议复现**　借用其按步计时方式，固定测试时长和缓存预热，分别记录输入积累、编码、量化、解码与输出等待。另报实际超期比例。

**原始出处**　arXiv:2609.11642 · 性能结果据论文摘录。代码与权重入口已核对作者仓库。

[查看原文](https://arxiv.org/abs/2609.11642) · [代码](https://github.com/lucadellalib/zipcodec) · [权重](https://huggingface.co/lucadellalib/zipcodec) · [项目页](https://lucadellalib.github.io/zipcodec-web/)

</details>
