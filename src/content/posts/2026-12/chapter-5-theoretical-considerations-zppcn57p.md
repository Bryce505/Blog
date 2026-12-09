---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 2786/13045=21% < 40%"
  - "空壳章节（正文不足 120 字）: ['免疫应答产生的是多克隆抗体，且不限于 IgG']"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,526 字符（原文 16,405，比例 15%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、亲和力与抗体应答如何影响检测设计"
date: 2026-12-09
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的每一步设计都建立在几条最基础的理论前提上：抗原有多大、能被多少抗体同时结合，抗体识别的是哪一个位点，亲和力与亲合力在稀释条件下如何变化，以及免疫途径决定了血清中出现哪些抗体类型。这篇笔记沿「抗原—抗体—免疫应答」的顺序梳理这些前提，并说明它们各自对应到检测设计上的哪"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的每一步设计都建立在几条最基础的理论前提上：抗原有多大、能被多少抗体同时结合，抗体识别的是哪一个位点，亲和力与亲合力在稀释条件下如何变化，以及免疫途径决定了血清中出现哪些抗体类型。这篇笔记沿「抗原—抗体—免疫应答」的顺序梳理这些前提，并说明它们各自对应到检测设计上的哪一项决定。

## 抗原大小如何决定可结合位点的数量

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"
>
> 这种计算的前提是「整个表面都具有抗原性」（这很少成立）以及「分子达到最大结合」（Crowther, 2009, p. 127）。

这一估算的用途在于两件事："calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface"（Crowther, 2009, p. 127）。也就是说，它给出的是饱和抗体用量与表面结合量关系的上限框架，并不是对真实表位数量的预测：真实抗原表面只有一部分具备抗原性，结合也未必达到饱和。

## 从 epitope 到 paratope：几个必须区分的术语

**epitope**（表位）即 antigenic site，是抗原上被抗体识别的位点。

**epitype**（表位型）指抗原上的一个区域，由一组化学结构非常相似的抗体识别，例如定义重叠或相互关联表位的 mAb；因此表位型可以视为识别同一抗原位点、但特异性略有差异的抗体所对应的区域（Crowther, 2009, p. 128）。

**paratope** 则是抗体上结合抗原表位的部分。epitope 与 paratope 是一对互补的概念，前者在抗原上，后者在抗体上。

## affinity 与 avidity：单一位点与整体结合

**affinity（亲和力）** 定义为单一结合位点上，抗原表位与抗体 paratope 之间相互作用的强度。这种结合由非共价相互作用介导，包括氢键、静电作用、范德华力与疏水相互作用，并由平衡解离常数（K_D）来定义。Crowther 的表述是："The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009, p. 136）

**avidity（亲合力，也称 functional affinity）** 指与抗原的整体结合能。它表示一群抗体与不同抗原位点结合时，各个单独亲和力之和所对应的平均结合能（Crowther, 2009, p. 130）；也可以看作血清中异质性抗体与各种抗原位点之间所有不同亲和力的总和（Crowther, 2009, p. 137）。影响 avidity 的因素有三个：binding affinity、valency，以及抗体与抗原的结构排布。

这里有一个在实验中容易被忽视的推论：血清的 avidity 可能在稀释过程中发生变化，因为操作者可能把某些抗体群体稀释掉（Crowther, 2009, p. 137）。典型情形是血清中同时存在「少量高亲和力抗体」与「大量低亲和力抗体」：在稀释程度不大的免疫测定条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度下降，最后只剩下低亲和力抗体。因此，用免疫测定比较抗原与不同抗血清的差异活性时，这一效应尤其重要，任何血清的稀释都可能影响其区分抗原的能力（Crowther, 2009, p. 137）。

## 免疫应答产生的是多克隆抗体，且不限于 IgG

应对抗原刺激产生的是多克隆抗体，抗体类型并不仅限于 IgG。各抗体类型产生的时间顺序见下图（Crowther, 2009, p. 135）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

## 免疫途径如何决定检测策略

**passive immunization** 是直接注射中和抗体；**active immunization** 则是给予抗原，由机体产生保护性抗体。

常规疫苗注射方式为 sc（皮下注射）或 im（肌内注射）。这种方式可以诱导产生多种抗体类型 isotype，因此必须考虑究竟是用总抗体检测、isotype-specific assay，还是检测抗原清除的检测来评估疫苗接种效果。

口服或吸入免疫则带来另一层选择：免疫测定方法的建立者必须判断，针对同型抗体（特别是 IgA）的检测，是否比总抗体检测更能深入反映疫苗接种的益处（Crowther, 2009, p. 140）。

## 这些前提在检测设计中的落点

把上述内容归拢起来，可以落到三个判断上：第一，用表面积除以 20nm^2 得到的位点数只是上限，实际的饱和抗体用量与表面结合量都受「并非整个表面都具抗原性」「结合未必达到最大」两条限制；第二，affinity 描述单一位点，avidity 描述整体结合，后者随稀释而变，因此比较不同抗血清或不同抗原时，稀释方案本身就是变量；第三，免疫途径决定了血清中存在哪些 isotype，也就决定了应当选择总抗体检测还是 isotype-specific 检测。笔记所讨论的是 Crowther 框架下的通用理论前提，具体检测体系中的适用边界仍需结合各自的抗原与抗血清体系来判断。