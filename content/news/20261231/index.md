---
title: 论文 FER-Seg 被 AAAI 2027 接收
date: 2026-12-31
summary: 论文 Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation 被 AAAI 2027 接收。
---

论文 **Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation**（FER-Seg）被 AAAI 2027 接收。

论文作者依次为 Shoulong Liu、Weiqing Min、Guorui Sheng 和 Shuqiang Jiang。其中，鲁东大学计算机科学与人工智能学院的 Shoulong Liu 为第一作者，Guorui Sheng 为通讯作者；Weiqing Min 和 Shuqiang Jiang 来自中国科学院计算技术研究所人工智能安全国家重点实验室及中国科学院大学。

开放词汇分割旨在为训练时未固定的类别赋予像素级语义标签。检索增强方法利用带像素标注的示例进行查询自适应，但当检索支持集漏掉查询图像中真实存在的类别时，将其视作完整监督可能抑制该类别的预测。

针对这一问题，论文提出功能性证据路由方法 FER-Seg，将证据贡献与类别级决策权限分离：通过区域共识发现支持集中缺失的类别，利用查询与支持样本的一致性校准检索证据，并以文本锚定约束后验变化、保持类别身份。随后在来源约束下重组后验，只对获授权的候选类别进行修正，同时保留非候选类别之间的关系。

![FER-Seg 方法总览（论文图 2）](FER-Seg-overview.png)

*图：FER-Seg 方法总览（来源：论文图 2）。*

论文报告，在五个匹配基准上，FER-Seg 相比检索式基线提升 1.28–3.42 个 mIoU 点和 3.32–7.15 个 mAcc 点。受控分析表明，增益来自证据来源的路由，而非增加模型容量或通用置信度规则。

[论文（arXiv）](https://arxiv.org/abs/2612.21705) | [代码（GitHub）](https://github.com/LTaiQin/FER-Seg)
