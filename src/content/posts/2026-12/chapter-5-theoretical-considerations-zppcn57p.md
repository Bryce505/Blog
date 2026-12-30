---
draft: true
reviewNotes:
  - "正文过短: 2574/13045=20% < 40%"
  - "空壳章节（正文不足 120 字）: ['抗体应答的多样性：多克隆与抗体类型']"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,816 字符（原文 16,405，比例 17%）超出 9,023～15,585 字符的区间"
title: "ELISA 检测的理论基础：抗原性、抗体亲和力与抗体应答"
date: 2026-12-30
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理了 ELISA 检测赖以成立的几条理论前提：抗原分子大小如何决定可结合位点数、表位相关概念如何界定、亲和力与亲合力如何区分，以及免疫应答与免疫方式如何影响抗体类型的选择。以下按「抗原—抗体结合—免疫应答—检测设计」的顺序归纳。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理了 ELISA 检测赖以成立的几条理论前提：抗原分子大小如何决定可结合位点数、表位相关概念如何界定、亲和力与亲合力如何区分，以及免疫应答与免疫方式如何影响抗体类型的选择。以下按「抗原—抗体结合—免疫应答—检测设计」的顺序归纳。

## 抗原分子大小如何决定可结合位点数的估算

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一计算建立在两个假设之上：「Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally」(Crowther, 2009)。即便整个表面都具有抗原性（实际上很少成立），且分子也达到最大结合，该估算仍然只能给出位点数的上限，而非真实值。

估算的价值在于反向使用：计算使某种试剂达到饱和所需的抗体量，或测定抗体结合水平随可用表面变化的关系 (Crowther, 2009)。

## 表位、表位型与 paratope 的定义边界

三个术语分指抗原侧与抗体侧的不同对象，容易在写作中混用。

- **epitope**：即 antigenic site，抗原上被抗体识别的部位。
- **epitype**：抗原上的一个区域，由一组化学结构非常相似的抗体所识别；例如 mAbs 可定义重叠或相互关联的表位，因此 epitype 可视为识别针对同一抗原位点、特异性略有不同的抗体的区域 (Crowther, 2009)。
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单点结合能与整体结合强度

### 亲和力的分子基础

亲和力（binding affinity）指单个 epitope 与 paratope 之间的结合能，即在单一结合位点上抗原表位与抗体 paratope 相互作用的强度；「The binding energy between an antibody molecule and an antigen determinant is termed affinity」(Crowther, 2009)。它由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并由平衡解离常数（K~D~）定义。

### 亲合力的构成与影响因素

亲合力（avidity，亦称 functional affinity）描述的是整体结合能：抗体分子在各个结合位点上的总结合强度。它「represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites」(Crowther, 2009)；就血清而言，「Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)」(Crowther, 2009)。

亲合力受三方面因素影响：1) binding affinity；2) valency；3) 抗体与抗原的结构排列。

### 稀释会改变血清的亲合力

血清的亲合力在稀释时可能发生变化，因为操作者可能稀释掉某些抗体群体 (Crowther, 2009)。设血清中同时存在少量高亲和力抗体与大量低亲和力抗体：在血清未大幅稀释的免疫检测条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；稀释后高亲和力抗体的浓度不断下降，最终只剩低亲和力抗体。

同类问题在用免疫检测比较不同抗血清对抗原的差异活性时尤为重要——血清的任意稀释都可能影响其区分不同抗原的能力，这取决于异质性抗体群体的动态（各抗体分子的相对浓度与亲和力）(Crowther, 2009)。

## 抗体应答的多样性：多克隆与抗体类型

应对抗原刺激时，机体产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图 (Crowther, 2009)。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

## 免疫方式与疫苗评估中的检测策略

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）则给予抗原，由机体产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射）。这类途径可诱导产生多种抗体类型（isotype），因此必须考虑用总抗体检测、isotype-specific assay，还是检测抗原清除的assay来评估疫苗接种效果。

对于口服或吸入免疫，「The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody」(Crowther, 2009, p. 140)。

## 小结：这些概念划出的边界

把上述内容归拢起来，ELISA 理论层面的几个边界条件大致如下：按表面积推算的 Fab 结合位点数只是上限，其两项前提（全表面具抗原性、最大结合）在真实体系中通常不成立；epitope、epitype、paratope 分别落在抗原位点、抗体识别区域与抗体结合部位，定义不可互换；affinity 描述单一结合位点的结合能并可由 K~D~ 定义，avidity 则是对异质性抗体群体的整体结合强度的度量，受亲和力、价数和结构排列三方面影响；由于 avidity 取决于抗体群体的组成，稀释本身就能改变血清对待测抗原的反应与区分能力，这一点在以不同抗血清比较抗原时构成方法学上的风险。免疫途径决定了会产生哪些 isotype，进而决定了疫苗评估应当选择总抗体检测、isotype-specific 检测（如口服、吸入途径下的 IgA），还是抗原清除检测。