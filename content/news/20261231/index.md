---
title: 实验室开放词汇语义分割研究成果获 AAAI 2027 录用
date: 2026-12-31
summary: 论文 Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation 被 AAAI 2027 接收。
---

近日，实验室的开放词汇语义分割研究论文《Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation》获第 41 届国际人工智能大会（AAAI 2027）录用。

鲁东大学为第一署名单位，实验室硕士研究生刘守龙为第一作者，盛国瑞博士为通讯作者。中国科学院计算技术研究所、中国科学院大学的闵巍庆副研究员和蒋树强研究员为合作作者。

开放词汇语义分割让模型能够根据类别名称，逐像素标出图中的物体，即使这些类别在训练时未被预先指定。为提高分割精度，模型可以检索带有标注的相似图像作为参考。但检索也可能带来误判。以图 1 的街景为例，参考图像标注了汽车和行人等类别，却没有自行车。模型如果把“未检索到”理解为“画面中不存在”，就会漏掉路口的自行车。

针对这一问题，研究团队提出功能性证据路由方法（FER-Seg）。该方法从图像的多个区域寻找共同线索，判断参考样本可能遗漏了哪些类别，再根据样本与当前图像的匹配程度调整样本权重。模型以类别名称的语义为参照，仅修正有证据支持的候选类别，保持其余类别的预测概率之比不变。

 ![FER-Seg 方法概览](FER-Seg-overview.png)
 
图 1　FER-Seg 方法框架。右下图橙色区域为模型识别出的自行车（原论文图 2）。

在 COCO-Object、ADE20K 等五个基准数据集上，研究团队采用相同的 OpenCLIP 特征和检索样本进行对比。与基线方法 RNS 相比，FER-Seg 的平均交并比（mIoU）提高了 1.28 至 3.42 个百分点，平均类别准确率（mAcc）提高了 3.32 至 7.15 个百分点。进一步分析表明，对于图像中实际存在、检索样本却未覆盖的类别，分割效果改善最为明显。

 ![FER-Seg 分割结果对比](FER-Seg-results.png)
 
图 2　各组从左至右为人工标注、RNS 和 FER-Seg，绿色数值为单图 mIoU 提升值（节选自原论文图 3）。

AAAI 是中国计算机学会（CCF）推荐的人工智能领域 A 类国际学术会议。本届会议将于 2027 年 2 月 16 日至 23 日在加拿大蒙特利尔举行。

[论文全文（arXiv）](https://arxiv.org/abs/2612.21705)　　[开源代码（GitHub）](https://github.com/LTaiQin/FER-Seg)
