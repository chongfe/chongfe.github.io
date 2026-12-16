---
title: "FlexQK: Attention Normalization Without Erasing Magnitude"
description: "保留压缩后的 Key 幅值并对过大幅值施加二次惩罚；1K 训练的 1B 模型在 8K 下困惑度较 QK-Norm 降低 26.1%，4K 检索准确率提升至 8 倍。"
date: 2026-12-16
category: 科研
tags: [Attention, QK-Norm, Hopfield Networks]
draft: false
---

## 简述

把 8 个干扰项的 key 放大 8 倍，会怎样？

2K 上下文里，普通点积给了它们 95.6% 的注意力。用 FlexQK，占比反而从 0.24% 降到 0.003%。

受 Hopfield 启发，我们让每个头自己学出 key 多大才合适。初始化时，64 维单头的理论容量约为 QK-Norm 的 7.4 倍。

同样用 1K 训练 1B 模型，FlexQK 的 8K 困惑度比 QK-Norm 低 26.1%，4K 检索准确率是它的 8 倍。

![FlexQK 概览](/images/blog/flexqk/FlexQK.png)

## 论文与代码

- 论文主页：[chongfe.github.io/FlexQK](https://chongfe.github.io/FlexQK/)
- 预印本 PDF：[FlexQK.pdf](https://chongfe.github.io/FlexQK/FlexQK.pdf)
- 算子代码：[github.com/chongfe/FlexQK](https://github.com/chongfe/FlexQK)
