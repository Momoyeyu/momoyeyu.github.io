---
title: Jev 实测
date: 2026-11-11
updated: 2026-12-02
description: 从判断的计算形式、概率校准的数学和输入复用的成本结构，讲清 Jev 这条技术路线的工作原理。
tags: [LLM, Jev, System-One, RLCD, 推理]
category: LLM
episode: 6
draft: true
lang: zh_CN
---

# 前言

打开 [TypeSafe 的发布页](https://typesafe.ai/blog/introducing-system-one-models-and-jev)，快近 200 倍、便宜 400 多倍、零幻觉——几组指标直接把预期拉满；而随后的独立评测很快暴露出选项敏感性、与强模型高度相关的共性错误等问题。撇开宣传和争议，更值得搞清楚的是一个底层问题：**把「判断」从「生成」中拆出来单独建模，在计算、概率和成本上究竟发生了什么变化？**

本文把 Jev 作为一条技术路线的代表来分析，即**专为判断而非生成设计的模型**。TypeSafe 的 Jev 是目前最完整的商业实现，开源社区的 judgment model 与论文里的 decision model 也沿着同一思路演进。接下来我们结合 `jev-1.14.0` 的公开文档与源码，从一次判断的读出架构出发，推导概率与置信度的数学含义，再算清成本结构与能力边界。

# 模型架构

## 读出方式

先回顾常规自回归生成模型的读出方式。在位置 $t$，模型根据隐藏状态 $h_t$，通过输出投影在词表 $V$ 上给出下一个 token 的概率分布：

$$
P(x_{t+1}=v\mid x_{\le t})=\operatorname{softmax}(W_V h_t)_v,\qquad v\in V.
$$

每步解码只能在数万规模的词表中采样一个 token，再拼回上下文计算下一步。即便业务只需要一段结构化 JSON，模型也得把字段名、引号、数字和标点逐个生成出来。

判断模型改变了这一读出形式。记共享状态为 $s$，第 $i$ 个问题为 $q_i$，其候选选项集合及定义为 $C_i$。模型将状态编码一次后，判断头为每个候选产出 logit，并直接在这个小集合上做归一化：

$$
p_i=\operatorname{softmax}\big(g_\theta(h_s,h_{q_i},C_i)\big),\qquad |C_i|=n,\ n\le 255.
$$

两者的分水岭在读出端。生成模型需要串行解码 $L$ 步，直接给候选打分的模型一次前向就能读出整份分布。上面的公式描述的是读出方式，Jev 的内部网络没有公开。

在此基础上，Jev 提供的几种原语都可以归约到同一框架下。

**Noul** 是 $n=2$ 时的二元特例。记 `yes` 与 `no` 的 logit 分别为 $z_1, z_0$，两项 softmax 自然退化为 sigmoid：

$$
p(\text{yes})=\frac{e^{z_1}}{e^{z_1}+e^{z_0}}=\sigma(z_1-z_0).
$$

二元分布只有一个自由度，概率本身就已经完整描述了分布，因此 Noul 直接返回 `yes` 的概率，无需额外提供置信度字段。

**Score** 则是将有序等级分布压缩为位置期望。设共有 $m$ 个等级（从 0 开始编号），第 $j$ 档概率为 $r_j$，则输出分值为：

$$
v=\sum_{j=0}^{m-1}j\,r_j.
$$

以三档概率 $[0.1, 0.3, 0.6]$ 为例，$v=0\times0.1+1\times0.3+2\times0.6=1.5$，反映的是分布落在标尺上的重心。需要注意的是，[官方接口](https://docs.typesafe.ai/primitives/score)对每一档的判据做独立评估，模型并不知道档位序号与相邻档位的内容，因此每档标准都必须能独立判定，不能写成「比上一档更紧急」这类相对描述。

下图对比了生成模型的串行解码循环与判断模型的单步归一化读出：

![生成模型逐步生成 token，判断模型在候选集上一次归一化并输出分布](/img/posts/llm-jev/readout.svg)

## 共享状态

一次典型的 Jev 请求包含一份共享状态 `state` 和一组问题 `questions`。以客服工单处理为例，工单正文只需传入一次，退款意图、重复扣款、紧急程度作为三个独立问题同时提交。

![同一 state 进入三个独立判断头并行输出分布，有依赖的问题由程序分轮处理](/img/posts/llm-jev/state-questions.svg)

沿着上图走一遍流程：共享状态进入模型后，三个判断头各自输出概率分布；随后业务代码再查数据库、套用退款规则，决定最终动作。模型给出的「有退款意图」只是上游信号，如果账务记录里根本不存在重复扣款，依然不会触发自动退款。

> **放在同一个请求里的多个问题，会互相参考彼此的判断结果吗？**

Jev 在同一次请求里独立评价各道题。模型不会拿着「退款意图」的结论去辅助判断「紧急程度」。如果后一题依赖前一题的输出，例如先定位订单，再核查支付状态，就由程序接过上一轮结果，分轮调用。

## 工单对照

用开源 [d1-omni-600M](https://huggingface.co/LiquidAI/d1-omni-600M) 跑同一张工单。客户说同一笔订单扣了两次钱，要求退回一笔，而且今天还要付款。三组问题的结果如下。

| 判断 | 原语 | 输出 |
| --- | --- | --- |
| 是否要求退款 | Noul | 是 99.9% |
| 是否重复扣款 | Choice | 重复 85.2%，未重复 14.8% |
| 紧急程度 | Score | 常规 5.4%，当天处理 77.3%，立即处理 17.3%，期望分 1.12 |

在单张 RTX 4090 D 上，三题合在一次请求平均 19.3 ms，拆成三次串行请求平均 53.6 ms，各跑五轮。两种方式实际读入的 token 都是 231 个。d1 的文本路径会把每道题和同一份工单分别编码，再把这些序列组批。因此它也能一次返回三份判断，模型仍会读三遍工单。

用 48 条合成工单进一步交换 Choice 的选项定义。其中重复扣款和未重复各 24 条，每类用八种表述，各换三个订单号。选项名称和顺序保持不动，交换定义后按新定义还原模型选择，再看判断是否翻转。

| 选项名称 | 语义翻转 | 交换前答对 | 交换后答对 |
| --- | ---: | ---: | ---: |
| `duplicate_charge` / `no_duplicate` | 17/48 | 40/48 | 33/48 |
| `0` / `1` | 1/48 | 37/48 | 36/48 |

有语义的名称在定义一致时多答对了三题，撞上互换后的定义时却更容易把判断带偏。数字标签在这组工单上更稳定，仍然有答错的时候。设计选项时，最省事的办法是让名称和判据说同一件事。

# 概率校准

## 校准误差

接口直接返回了概率，但数值本身并不自动等同于可信概率。统计意义上的**校准**（Calibration）要求很明确：把所有预测概率约为 0.8 的样本收集起来，其中实际发生的比例应当也接近 80%。

衡量校准质量最常用的两个指标是期望校准误差（ECE）和 Brier score。将样本 $(p_k, y_k)$ 按预测概率分桶，第 $m$ 桶记为 $B_m$，桶内平均预测概率为 $\bar p_m$，实际正例频率为 $\bar y_m$，则：

$$
\mathrm{ECE}=\sum_m\frac{|B_m|}{N}\,\big|\bar y_m-\bar p_m\big|,
$$

$$
\mathrm{BS}=\frac{1}{N}\sum_{k=1}^{N}(p_k-y_k)^2.
$$

看一个直观的例子：假设有 4 条样本，真实标签为 $[1, 1, 0, 0]$，对比两组预测结果：

| 预测 | 准确率 | Brier score | ECE |
| --- | ---: | ---: | ---: |
| 全部 0.9 | 50% | $(0.01+0.01+0.81+0.81)/4=0.41$ | 0.40 |
| 全部 0.6 | 50% | $(0.16+0.16+0.36+0.36)/4=0.26$ | 0.10 |

两组预测的准确率完全相同，但 0.9 组明显过度自信，Brier score 和 ECE 都显著更差。如果只看准确率，这种系统性的过度自信就会被彻底掩盖，这也是准确率与校准必须分开评估的原因。

TypeSafe 提出的 [RLCD](https://docs.typesafe.ai/introduction/machine-learning-primer)（Reinforcement Learning for Calibrated Decisions），正是把预测概率与真实频率的一致性直接写进训练目标，而非等模型训完后再做温度缩放（temperature scaling）这类事后修补。与 [RLHF](../llm-ppo/) 围绕人类偏好优化回复不同，RLCD 直接优化的是概率数值本身的统计校准度。

![可靠性图与两组预测对照：准确率相同，0.9 组的 Brier 与 ECE 更差](/img/posts/llm-jev/calibration-error.svg)

## 置信度

需要注意的是，Jev 返回的 `confidence` 字段与概率校准是两回事。对于有 $n$ 个选项的 Choice，记最大候选概率为 $p_{\max}$，官方的[计算公式](https://docs.typesafe.ai/confidence)为：

$$
c=\frac{p_{\max}-1/n}{1-1/n},\qquad n\ge2.
$$

这只是对 $p_{\max}$ 的线性重标定：均匀分布（$p_{\max}=1/n$）映射为 0，one-hot 分布映射为 1。以三分类为例，最高概率 0.8 对应的置信度为 $c=(0.8-1/3)/(2/3)=0.7$。

因此，**confidence 衡量的是分布的集中程度，而不是答对的概率**。像前面 0.9 组那样过度自信的模型，算出的 confidence 远高于 0.6 组，实际校准误差反而更差。此外，选项数固定时 $c$ 与 $p_{\max}$ 一一对应，两者携带的是完全相同的信息。

![confidence 是 p_max 的线性重标定：均匀分布为 0，one-hot 为 1，0.8 对应 0.70](/img/posts/llm-jev/confidence-rescale.svg)

## 代码实现

下面用 Python 标准库实现这几个指标，代入前面的例子核对结果：

```python
from math import isclose, isfinite


def check_probs(probs):
    if not probs or any(not isfinite(p) or p < 0 or p > 1 for p in probs):
        raise ValueError("概率必须在 [0, 1] 内")
    if not isclose(sum(probs), 1.0, rel_tol=0, abs_tol=1e-9):
        raise ValueError("概率之和必须为 1")


def choice_confidence(probs):
    check_probs(probs)
    n = len(probs)
    if not 2 <= n <= 255:
        raise ValueError("Choice 需要 2–255 个选项")
    return (max(probs) - 1 / n) / (1 - 1 / n)


def score_value(probs):
    check_probs(probs)
    if not 2 <= len(probs) <= 10:
        raise ValueError("Score 需要 2–10 个等级")
    return sum(level * p for level, p in enumerate(probs))


def brier(preds):
    return sum((p - y) ** 2 for p, y in preds) / len(preds)


def ece(preds):
    total = 0.0
    for lo, hi in [(0, 0.75), (0.75, 1.01)]:
        bucket = [(p, y) for p, y in preds if lo <= p < hi]
        if not bucket:
            continue
        conf = sum(p for p, _ in bucket) / len(bucket)
        acc = sum(y for _, y in bucket) / len(bucket)
        total += len(bucket) / len(preds) * abs(acc - conf)
    return total


print(f"Choice confidence: {choice_confidence([0.8, 0.15, 0.05]):.2f}")
print(f"Score: {score_value([0.1, 0.3, 0.6]):.2f}")
over = [(0.9, 1), (0.9, 1), (0.9, 0), (0.9, 0)]
flat = [(0.6, 1), (0.6, 1), (0.6, 0), (0.6, 0)]
print(f"0.9 组: Brier={brier(over):.2f}, ECE={ece(over):.2f}")
print(f"0.6 组: Brier={brier(flat):.2f}, ECE={ece(flat):.2f}")
```

运行输出为 `Choice confidence: 0.70`、`Score: 1.50`、`0.9 组: Brier=0.41, ECE=0.40`、`0.6 组: Brier=0.26, ECE=0.10`，与手算一致。

## 置信度与校准

从一份[公开审计记录](https://zenodo.org/records/23676316)里随机抽了 200 条留出样本。任务是判断金融推文的情绪，分看跌、看涨和中性三类；记录使用 Jev 1.13。公开文件保存的是选中标签的最高概率 $p_{\max}$。我按前面的三分类公式换算出 Choice 的 $c$，用它分桶，再对照每组的平均最高概率和实际准确率。

| 置信度 $c$ | 样本数 | 平均 $c$ | 平均最高概率 | 实际准确率 |
| --- | ---: | ---: | ---: | ---: |
| $<0.50$ | 23 | 0.335 | 55.7% | 52.2% |
| $0.50\text{–}0.70$ | 22 | 0.607 | 73.8% | 18.2% |
| $0.70\text{–}0.90$ | 31 | 0.805 | 87.0% | 58.1% |
| $\ge 0.90$ | 124 | 0.986 | 99.1% | 86.3% |

![Jev 金融情绪分类的分桶可靠性图，横轴为平均最高概率，纵轴为实际准确率](/img/posts/llm-jev/calibration-measured.svg)

全组答对 141 条，准确率为 70.5%。只接收 $c\ge 0.90$ 的答案，准确率升到 86.3%，覆盖率降到 62%。最高一桶仍然错了 17 条，实际准确率比平均最高概率低 12.8 个百分点。阈值确实能筛掉一部分错误，想把它变成业务上的准确率要求，就要先用同类标注数据量一遍。

# 成本分析

## 输出开销

把一次生成式 LLM 调用的端到端耗时粗略拆成三部分：网络传输与排队 $T_{\mathrm{io}}$、输入 prefill $T_{\mathrm{in}}$，以及 $L_{\mathrm{out}}$ 步串行解码：

$$
T_{\mathrm{LLM}}\approx T_{\mathrm{io}}+T_{\mathrm{in}}+
\sum_{t=1}^{L_{\mathrm{out}}}T_{\mathrm{dec},t}.
$$

判断模型直接消去了最后的求和项，一次前向即可返回整份分布。当任务要求模型吐出包含字段名、标签和完整概率的 JSON 时，题目越多、$L_{\mathrm{out}}$ 越长，自回归解码的延迟劣势就会被迅速放大；反之，若任务只需要返回一个简短标签，这段差距就会明显收窄。因此，脱离输出形态去谈速度倍数没有意义。

![生成 JSON 需要逐 token 解码，判断模型一次前向输出整份分布](/img/posts/llm-jev/output-cost.svg)

## 输入复用

再看输入侧的开销。设共享状态与公共提示占 $S$ 个 token，第 $i$ 个问题新增 $Q_i$ 个 token，共 $N$ 道题。逐题拆开发送的总输入量为 $NS+\sum_i Q_i$，合并为一次请求则只需 $S+\sum_i Q_i$。

![逐题请求重复发送 state，合并请求只发一份；官方缓存的输入量、费用与耗时对照](/img/posts/llm-jev/input-reuse.svg)

在 Jev 这类复用共享输入的实现里，合并请求能减少长前缀的处理量。共享状态 $S$ 越长、单题 $Q_i$ 越短，费用比越接近 $N$；如果输入的大头都在问题本身，复用收益就会小得多。

## 代码实现

Jev 当前公开单价为每百万输入 token 0.042 美元，输出不计费。记 $a=0.042/10^6$，两种调用方式的账单分别为：

$$
B_{\mathrm{batch}}=a\left(S+\sum_i Q_i\right),\qquad
B_{\mathrm{separate}}=a\left(NS+\sum_i Q_i\right).
$$

```python
from decimal import Decimal

price = Decimal("0.042") / 1_000_000
state_tokens = 10_000
question_tokens = [100] * 13

batch = state_tokens + sum(question_tokens)
separate = len(question_tokens) * state_tokens + sum(question_tokens)
print(f"示例输入: {batch} / {separate} tokens")
print(f"示例费用比: {Decimal(separate) / batch:.2f}x")

# 官方 Parallel questions 缓存记录的每轮输入量
recorded_batch = 11_838
recorded_separate = 145_002
print(f"官方合并费用: ${recorded_batch * price:.9f}")
print(f"官方拆分费用: ${recorded_separate * price:.9f}")
print(f"官方费用比: {Decimal(recorded_separate) / recorded_batch:.2f}x")
```

在 10,000 token 状态配 13 道百字问题的假设下，合批与拆分的输入量分别为 11,300 和 131,300 token，费用比为 11.62 倍；用官方缓存数据复算，单轮费用分别为 0.000497196 美元与 0.006090084 美元，费用比为 12.25 倍。两组结果都印证了同一个规律：共享状态占比越高，合批节省越趋近于问题数 $N$。

# 实验结果

## 官方工作流

官网宣传的 **193.6 倍快、444.6 倍便宜** 来自[四类工作流基准](https://evals.typesafe.ai/)，参考真值为强模型的共识概率。

查阅[官方 adapter 源码](https://github.com/typesafe-ai/system-one-adapter-python/tree/e1d4cc938204b22fc5a3c3aca7044072fe3f712d)可以看到，对照组并没有采用低效的逐题调用，而是把多道问题合并进一次 LLM 请求，借助原生严格 schema 让 LLM 直接输出所有候选概率。即便如此，要求生成模型写出完整概率分布，相比只返回最优标签仍会额外消耗大量输出 token，这部分成本差异会直接放大基准中的速度与价格倍率。

## 阈值稳定性

[Parallel questions](https://docs.typesafe.ai/cookbooks/parallel_questions) 使用 Jev 1.14 针对同一份 GDPR 材料回答 13 个问题，合并请求与逐题串行各运行五轮。基于[官方公开缓存](https://raw.githubusercontent.com/typesafe-ai/typesafe-public-examples/main/cookbooks/parallel_questions/parallel_questions_cache.json)重新核算输入量、耗时与费用，结果如下：

| 每轮 13 题 | 合并成一次请求 | 逐题串行请求 |
| --- | ---: | ---: |
| 输入 token | 11,838 | 145,002 |
| 平均耗时 | 0.239 秒 | 2.809 秒 |
| 费用 | 0.000497 美元 | 0.006090 美元 |

合批把输入成本压缩到了约 1/12，端到端等待也从 2.8 秒降到 0.24 秒。如果业务端改用并发发起 13 次单题请求，虽然能追近延迟，但重复传输共享材料的输入费用依然省不下来。

更关键的问题在于：**省下重复输入后，下游业务做出的决策是否稳定？** 取出其中 8 道二元题逐条回放，以 $p(\text{yes})\ge\tau$ 作为触发条件（每种调用方式各 5 轮、共 40 次判断），把 10 次输出里出现「时而触发、时而不触发」的题目记为「跨线」：

| 阈值 | 合并请求触发次数 | 单题请求触发次数 | 跨线的题 |
| --- | ---: | ---: | ---: |
| 0.50 | 20/40 | 20/40 | 0/8 |
| 0.83 | 17/40 | 18/40 | 1/8 |
| 0.90 | 15/40 | 15/40 | 0/8 |

在 $\tau=0.83$ 处跨线的题目，问的是「是否必须在 72 小时内向监管机构报告个人数据泄露」。合并与单题调用的平均 `yes` 概率分别为 0.830 和 0.832，几乎完全一致，但因为均值恰好压在阈值线上，五次合并调用里只有两次触发，五次单题调用里只有三次触发——即便在同一调用方式内部，动作也已经不稳定了。

将阈值提高到 0.90 后，这道题的十次输出全部不再触发，动作恢复一致，代价是触发覆盖面随之收窄。因此，线上设定阈值不能只看平均概率，还要排查落在阈值附近的边界样本，权衡误触发与漏触发各自的业务成本。

## 合批与并发

在同一张 RTX 4090 D 上用 FP16 的 d1-omni-600M 跑这 13 道题。把 GDPR 材料截到 2,048 个 token，三组使用同一份文本和题目。请求发到本机 HTTP 服务，并发组同时发出 13 次单题请求。预热后各跑五轮，延迟取均值，显存取 PyTorch CUDA 分配峰值。

| 请求方式 | 平均端到端耗时 | 模型读入 token | 显存峰值 |
| --- | ---: | ---: | ---: |
| 合并成一次请求 | 0.360 秒 | 27,440 | 8.86 GiB |
| 13 次串行请求 | 0.387 秒 | 27,440 | 1.80 GiB |
| 13 次并发请求 | 0.950 秒 | 27,440 | 2.65 GiB |

合批比串行平均快约 27 ms，显存峰值也最高。并发组的五轮落在 0.428 到 1.121 秒之间，平均慢于串行。在这个单卡服务里，13 次 HTTP 请求可以同时到达，但仍各自调用模型。三组送进编码器的都是 27,440 个 token。回头看 Jev 的结果，合并不仅少发了请求，计入的输入也从 145,002 降到 11,838。**把请求并发出去、把计算组批、让模型只读一份共享状态，是三种不同的节省。**

## 独立评测

两篇独立研究从不同侧面检验了 Jev 的行为表现：

- [Rubric Judges v3](https://arxiv.org/html/2609.29769v3) 在 7 个公开基准、9 组面板（共 5,003 个样本与判据配对）上对比了多类裁判模型。Jev 确实能以更低成本承担大部分评分任务；但在有序评分上，机器裁判彼此之间的一致性往往高于它们与人类标注的一致性——换用判断式接口，并没有自动消除模型原有的评判偏差。
- [选项名称研究 v3](https://arxiv.org/html/2609.26758v3) 做了一组对抗测试：刻意将选项名称与定义互换。在 1,200 个英文判断中，Jev 的 `yes/no` 条件出现了 32.5% 的语义翻转，而 `0/1` 对照组只有 2.08%，且所有输出在格式上都完全合法。

综合官方基准与独立评测，Jev 在结构化、多问题共享长上下文的概率判断场景下具备明确的效率与成本优势；但这些数据主要刻画的是特定工作流和压力测试下的表现，在具体业务落地时，仍需要结合真实数据评估其与人类标准的一致性，以及接口定义对结果的影响。

# 能力边界

## 类型与语义

宣传中常提的「不会幻觉」，准确来说指的是**输出空间受限**：程序不会收到凭空编造的新类别，但依然可能收到一个格式合法、语义错误的选项。

前面的名称交换实验把这一点放大得很清楚：原本 `yes` 代表「需要人工处理」，互换定义后 `yes` 变成了「不需要」。当模型顺着惯常词义去选 `yes` 时，返回值完全满足 schema 校验，实际触发的业务动作却截然相反。

![交换选项名称与定义后，相同的合法标签可能对应相反的业务含义](/img/posts/llm-jev/option-semantics.svg)

从机制上看这并不意外：判断头依赖选项名称和描述文本来理解语义，schema 约束的只是输出形状。工程上要保证选项命名与定义语义一致，避免让模型在词面含义与自定义规则之间打架。[官方文档](https://docs.typesafe.ai/model-jaggedness)也明确指出，选项排列顺序与 `state` 中的对抗内容同样可能改变预测结果。

## 推理与上下文

回到工单场景，「客户有没有退款意图」属于典型的语义直觉判断，非常适合交给 Jev；而「两笔账单金额相加是否超过限额」则属于确定性计算，本来就该由代码完成。把需要十步推理的复杂逻辑包装成一句是非题，并不会让它自动变成 System One 任务。

上下文长度同样不是越长越好。长 `state` 虽然提高了多题复用效率，但无关噪声越多，判断准确率也会跟着下滑。Jev 默认单次请求上限为 64k（单题连同 state 上限 32k），显式开启长上下文后可扩展至 262k；不过支持装得下不代表用得好，实践中先做检索过滤、再送入相关片段，往往比整段原文直接塞进去更稳妥。

## 级联判断

工程里最常见的用法是两级级联：先用 Jev 做低成本筛选，只在置信度不足（$c<\tau$）时回退到更强的通用模型。记前级单价为 $C_J$，后备单价为 $C_F$，单题期望成本为：

$$
E[\text{cost}]=C_J+P(c<\tau)\,C_F.
$$

路由阈值 $\tau$ 越高，回退比例 $P(c<\tau)$ 越大，成本优势就越薄。而级联究竟能不能换来准确率提升，则取决于后备模型是否恰好擅长纠正前级做错的样本。

![阈值路由的期望成本公式，以及后备模型与前级错误重叠对收益的限制](/img/posts/llm-jev/cascade.svg)

先用有标注的业务数据做校准，再定路由阈值。金融情绪的例子里，$c\ge 0.90$ 只能把接受组的准确率提到 86.3%，因此要同时看接受组答得多准、覆盖多少样本。

Rubric Judges 的实验给出了一个值得警惕的信号：在 Jev 最自信却答错的子集上，快速档 LLM 有 96.0% 重复了同一个错误。高置信度错误本来就很难被阈值拦下，即便送进后备模型，同源偏差也常常导致结果原样复现。评估级联方案时，需要同时衡量省下的调用量和残留的共性错误。对于高风险环节，还可以补充外部证据、增加确定性规则校验，或引入人工复核。

# 结语

Jev 的优势在共享长材料、同时回答多道短问题时最清楚。程序直接拿到选项概率，合并请求还能摊薄输入；到了需要跨题推理或自动执行高风险动作的地方，决定效果的是判据、证据和阈值。

工单和金融情绪两组实验把这点落到了数字上。选项有明确含义，模型就可能跟着名称走；置信度很高，接受的答案也仍然会错。接进业务前，先让名称和定义对齐，再用标注数据检验阈值挡掉了哪些错误、还留下多少请求。

# 参考资料

https://typesafe.ai/blog/introducing-system-one-models-and-jev

https://docs.typesafe.ai/models

https://docs.typesafe.ai/concepts/system-one

https://docs.typesafe.ai/primitives/choice

https://docs.typesafe.ai/primitives/score

https://docs.typesafe.ai/primitives/noul

https://docs.typesafe.ai/introduction/machine-learning-primer

https://docs.typesafe.ai/confidence

https://docs.typesafe.ai/cookbooks/parallel_questions

https://docs.typesafe.ai/model-jaggedness

https://typesafe.ai/blog/dont-call-it-a-decision-model

https://typesafe.ai/blog/jev-1-14

https://evals.typesafe.ai/

https://github.com/typesafe-ai/system-one-adapter-python/tree/e1d4cc938204b22fc5a3c3aca7044072fe3f712d

https://raw.githubusercontent.com/typesafe-ai/typesafe-public-examples/main/cookbooks/parallel_questions/parallel_questions_cache.json

https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/

https://zhuanlan.zhihu.com/p/2088646609622062108

https://openreview.net/forum?id=c2HwfxMNe8

https://arxiv.org/html/2609.26758v3

https://arxiv.org/html/2609.29769v3

https://huggingface.co/LiquidAI/d1-omni-600M

https://zenodo.org/records/23676316
