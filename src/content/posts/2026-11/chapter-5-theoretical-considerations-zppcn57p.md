---
draft: true
reviewNotes:
  - "正文过短: 2361/13045=18% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,561 字符（原文 16,405，比例 16%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答如何决定检测设计"
date: 2026-11-29
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "抗原与抗体的结合是 ELISA 全部信号的来源，但决定一个 assay 表现的往往不是滴定和显色条件，而是抗原本身的表位数量、抗体的亲和力性质，以及免疫策略带来的抗体谱差异。这篇笔记从抗原（分子大小、位点数量估算、表位相关术语）、抗体（affinity 与 avidity 的区别"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

抗原与抗体的结合是 ELISA 全部信号的来源，但决定一个 assay 表现的往往不是滴定和显色条件，而是抗原本身的表位数量、抗体的亲和力性质，以及免疫策略带来的抗体谱差异。这篇笔记从抗原（分子大小、位点数量估算、表位相关术语）、抗体（affinity 与 avidity 的区别、多克隆应答的 isotype 组成）与免疫方式（免疫途径如何约束检测形式的选择）三个层面，梳理 ELISA 设计中被跳过的那部分理论前提。

## 抗原分子大小如何决定可结合位点的数量

分子越大，其复杂性也就越高。

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

需要强调的是，这个算法给出的是**上限**：“这样的计算是基于整个表面具有抗原性(很少是真实的)和分子最大结合的事实”。

它的实际用途在于：据此估算饱和某一抗原所需的抗体量，或测定抗体结合量随可用表面的变化（calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface）。

## 表位相关的三个术语：epitope、epitype、paratope

epitope 即 antigenic site，是抗原上被抗体识别的位点。

epitype 指抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAb，它们定义重叠或相互关联的表位）识别；表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

paratope 是抗体上结合抗原表位的部分。这三个术语区分的是“抗原侧的识别面”与“抗体侧的识别面”，在讨论交叉反应和抗体配对时经常被混用。

## affinity 与 avidity：单点结合能与整体结合强度

**affinity（结合亲和力）**指单一 epitope 与 paratope 之间的能量，也就是抗原表位与抗体 paratope 在**单个结合位点**上的相互作用强度。Affinity 由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡**解离常数（K<sub>D</sub>）**定义。

**avidity（功能性亲和力，functional affinity）**则指与抗原的整体结合能。它代表的是“a population of antibodies binding to different antigenic sites”所有单个亲和力之和所对应的平均结合能；换言之，avidity 是一个抗体在每一个结合位点上总结合强度的量度，也因此被称为 functional affinity。

avidity 受三个因素影响：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

## 多克隆应答：抗体类型并不限于 IgG

机体应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各类抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

这一点直接决定了后续检测的形式：如果假定样本中只有 IgG，就会漏掉免疫应答早期出现或其他途径诱导的其他 isotype。

## 血清稀释为什么会改变 avidity 与抗原鉴别能力

一个容易被忽略的事实是：血清的 avidity 在稀释时可能会发生变化，因为操作者可能把某些抗体群体稀释掉了。

典型情形是血清中同时存在**少量高亲和力抗体**与**大量低亲和力抗体**。在血清**未大幅稀释**的 immunoassay 条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体优先反应**；一旦稀释，高亲和力抗体的浓度被降低，最终只剩下低亲和力抗体。

这类问题在用 immunoassay **比较不同抗血清对抗原的差异活性**时尤其重要：任何血清的稀释都可能影响其区分抗原的能力，其根源在于异质性抗体群体的动力学（各抗体分子的相对浓度与亲和力）。

## 免疫方式与检测策略的匹配

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）是给予抗原、由机体产生保护性抗体。

疫苗注射多采用 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）。因此必须考虑：评估疫苗接种效果时，是使用总抗体检测、isotype-specific assay，还是检测抗原清除。

口服或吸入免疫则带来另一个判断：the immunoassayist must decide whether an assay for **isotype-specific antibodies**, notably IgA, may provide deeper insight into the benefits of vaccination than an **assay for total antibody**。

## 小结

三个层面的结论各自有明确的适用边界。抗原表面积除以 20nm^2 得到的位点数量只是理论上限，真实抗原表面很少全部具有抗原性，也很少达到最大结合；affinity 是单个结合位点层面的分子参数，而 avidity 是群体与功能层面的参数，会随稀释而改变，因此用不同稀释度的血清比较抗原时必须谨慎；免疫途径决定了 isotype 的组成，进而约束了检测应当测总抗体还是测特定 isotype。尚未解决的问题也很清楚：表位数量估算缺乏对“真实抗原性表面比例”的修正，而血清 avidity 随稀释漂移的程度取决于异质性抗体群体的具体构成，无法从单一稀释点外推。