---
draft: true
reviewNotes:
  - "正文过短: 2477/13045=19% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,175 字符（原文 16,405，比例 13%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与免疫应答的检测选择"
date: 2026-12-19
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的可靠性建立在几个基础概念之上：抗原大小与可结合位点数目、表位与互补位的定义、亲和力与亲合力（avidity）的区别，以及免疫后抗体类型的产生规律。本文按「抗原—抗体识别—结合强度—免疫应答的检测选择」的顺序，把这些概念整理成可直接用于实验判断的依据。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的可靠性建立在几个基础概念之上：抗原大小与可结合位点数目、表位与互补位的定义、亲和力与亲合力（avidity）的区别，以及免疫后抗体类型的产生规律。本文按「抗原—抗体识别—结合强度—免疫应答的检测选择」的顺序，把这些概念整理成可直接用于实验判断的依据。

## 抗原尺寸如何决定可结合位点的上限

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

需要说明的是，这样的计算是基于整个表面具有抗原性（很少是真实的）和分子最大结合的事实[依据]——即该估算给出的是上限，而不是实际的表位数。因此它的用途是指导性的：可以据此 calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface（Crowther, 2009）。

## 表位、表位型与互补位

**epitope** 即 antigenic site。

**epitype** 指抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAb，它们定义重叠或相互关联的表位）识别；epitype 可视为识别与同一抗原位点反应的、特异性略有不同抗体的区域（Crowther, 2009）。

**paratope** 是抗体上结合抗原表位的部分。

## 亲和力与亲合力：从单个位点到总体结合能

### affinity

亲和力是单个 epitope 与 paratope 之间的结合能，即抗原表位与抗体互补位在**单一结合位点**上的相互作用强度。它由**非共价作用**介导，包括氢键、静电作用、范德华力与疏水相互作用，并以平衡**解离常数（K_D）**来定义。

### avidity

Avidity（functional affinity，功能亲和力）测量抗体在所有结合位点上的总结合强度，代表与抗原的总体结合能。它由三个因素决定：1) binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

对异质性抗体群体而言，avidity 可以看作是血清中包含的异质性抗体与各种抗原位点（epitope）之间所有不同亲和力的总和（Crowther, 2009）。

### 稀释为什么会改变血清的 avidity

血清的 avidity 在稀释时可能发生变化，因为操作者可能把某些抗体群体稀释掉了（Crowther, 2009）。典型情形是：血清中同时存在**少量高亲和力抗体**与**大量低亲和力抗体**；在血清**未大幅稀释**的免疫测定条件下，两类抗体竞争抗原位点，**高亲和力抗体优先反应**；稀释后高亲和力抗体的浓度下降，剩下的只有低亲和力抗体。当用免疫测定按不同抗血清的差异活性来**比较抗原**时，这类问题很重要；由于异质性抗体群体的动态（各抗体分子的相对浓度与亲和力），**任何血清的稀释都可能影响其区分抗原的能力**（Crowther, 2009）。

## 免疫应答产生的抗体及其检测策略

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各类抗体类型产生的时间顺序见下图（Crowther, 2009）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）指直接给予中和抗体；主动免疫（active immunization）指给予抗原、诱导产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）。因此必须考虑：是用总抗体检测、isotype-specific assay，还是检测抗原清除来评估疫苗接种效果。

对于口服/吸入免疫，免疫测定者必须决定：isotype-specific antibodies 的检测（特别是 IgA）是否比 total antibody 的检测能更深入地反映疫苗接种的获益（Crowther, 2009, p. 140）。

## 小结与适用边界

上述概念构成 ELISA 设计与数据解释的前提：位点数估算只提供上限，因为「整个表面均具抗原性」与「最大结合」这两个假设很少同时成立；亲和力描述单价位点的相互作用、以 K_D 表征，而 avidity 描述抗体群体层面的总体结合强度，受亲和力、价数与抗原–抗体结构排布三者共同影响。由此推出的实践约束是明确的：异质性血清在稀释过程中会改变其 avidity 与区分抗原的能力，跨稀释度、跨抗血清比较抗原时需要把这一效应纳入判断；免疫途径与免疫方式决定产生的 isotype 谱，检测策略（总抗体、isotype-specific 或抗原清除）应与之匹配，而不能默认 IgG 是唯一相关对象。