---
draft: true
reviewNotes:
  - "正文过短: 4111/13045=32% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,077 字符（原文 16,405，比例 25%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答如何影响检测设计"
date: 2026-12-08
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的很多设计决策——包被多少抗原、抗体用多大浓度、血清样本稀不稀释、测总抗体还是测某一 isotype——背后都落在几个基础概念上：抗原的大小与表位数量、epitope 与 paratope 的定义、affinity 与 avidity 的区别，以及抗原刺激后抗体应答的"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的很多设计决策——包被多少抗原、抗体用多大浓度、血清样本稀不稀释、测总抗体还是测某一 isotype——背后都落在几个基础概念上：抗原的大小与表位数量、epitope 与 paratope 的定义、affinity 与 avidity 的区别，以及抗原刺激后抗体应答的类型与动力学。本文按这几条线索整理 Crowther（2009）在理论章节中给出的界定与推论，并指出每个概念在方法学上的适用边界。

## 抗原大小决定复杂性，也决定表位数量的上限估算

分子越大，其复杂性也就越高。这一条直接决定了抗原上有多少个可供抗体结合的位点。

### 用表面积除以 Fab 占据面积来估算结合位点数

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积。通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这个算法有明确的前提，作者本人对此作了限定：

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（这样的计算是基于整个表面具有抗原性——很少是真实的——和分子最大结合的事实）(Crowther, 2009)

也就是说，除出来的数字是**上限**而非实测值：真实抗原表面只有部分区域具有抗原性，抗体也未必达到最大结合。

### 这个估算在实验中的用途

> "calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface" (Crowther, 2009)

即用于估算饱和一定量抗原所需的抗体量，或把抗体结合水平作为可用表面的函数来测量。

## epitope、epitype 与 paratope：三个需要分开使用的术语

**epitope** 即 antigenic site，指抗原上被抗体识别的位点；**paratope** 指抗体上结合抗原表位的部分。两者是结合界面的两侧。

**Epitype** 是一个容易被忽略的细分概念：

> "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site" (Crowther, 2009)

即：表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如定义重叠或相互关联表位的 mAbs）所识别；它可以看作同一抗原位点上、识别抗体特异性略有差异的区域。在讨论 mAb 配对与表位分组时，epitope 与 epitype 不应混用。

## affinity 与 avidity：单一位点结合能 vs 整体结合强度

### affinity 的定义与物理来源

affinity（binding affinity）有三层表述：一是单个 epitope 与 paratope 之间的能量；二是抗原表位与抗体 paratope 在**单一位点**上的结合强度；三是由**非共价相互作用**介导，包括氢键、静电作用、范德华力和疏水相互作用，并由**平衡解离常数（K_D）**定义。

归纳起来：

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity."（抗体分子与抗原决定簇之间的结合能称为亲和力）(Crowther, 2009)

### avidity 是功能亲和力，受三个因素支配

avidity 又称 functional affinity，指抗体与抗原的整体结合能：

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites" (Crowther, 2009)

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)"（亲和力可以看作是血清中包含的异质性抗体与各种抗原位点之间所有不同亲和力的总和）(Crowther, 2009)

抗体的每一个结合位点上的总结合强度即 avidity。其影响因素有三个：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

注意这里的表述口径：单个抗体分子的 avidity 由亲和力、价数和分子构型共同决定；而针对血清这类异质抗体群使用时，avidity 是对整个群体的平均描述。

## 稀释会改变血清的表观 avidity

这是多克隆血清类样本最容易出错的地方：

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies"（重要的是要认识到血清的亲和力在稀释时可能会发生变化，因为操作者可能会稀释掉某些群体的抗体）(Crowther, 2009)

书中的例子说明了机制。设一份血清中同时含有**少量高亲和力抗体**和**大量低亲和力抗体**：

- 在**不高度稀释**的免疫分析条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体优先反应**；
- 稀释后，高亲和力抗体的浓度不断下降，直至体系中只剩低亲和力抗体。

由此得到的实际后果是：用免疫分析比较不同抗血清与抗原的差异活性时，稀释度本身就会影响血清区分不同抗原的能力，其根源在于异质抗体群的动力学（各抗体分子的相对浓度与亲和力）。这一点在解读滴度、交叉反应性数据时必须纳入考虑。

## 免疫途径与抗体 isotype 决定该设计什么样的检测

抗体是应对抗原刺激而产生的，且抗体类型并不仅限于 IgG，各 isotype 的出现有时间顺序：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）是直接注射中和抗体；主动免疫（active immunization）是给予抗原、由机体产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）。因此评估疫苗接种效果时，必须先确定采用哪一种读出：总抗体检测、isotype-specific assay，还是检测抗原清除。

口服或吸入免疫则有另一层考虑：

> "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody" (Crowther, 2009, p. 140)

即：同型抗体（特别是 IgA）的检测是否比总抗体检测更能反映疫苗接种的收益。黏膜途径给药时，这个选择往往比总抗体滴度更有解释力。

## 小结与边界

上述概念构成一条自洽的链条：抗原的大小与表面性质决定表位数量的上限估算（且仅为上限），epitope/paratope 界定结合的分子界面，affinity 描述单一位点、以 K_D 度量的非共价结合能，avidity 则是叠加了价数与构型的整体（或群体平均）结合强度。两个边界条件需要在实操中始终记着：其一，血清类样本的 avidity 会随稀释改变，因为稀释本身在改变抗体群的组成；其二，免疫途径规定了 isotype 的分布，因而规定了检测形式的选择。表位数量估算的"全表面具有抗原性、抗体最大结合"这两条前提，在实际抗原上很少成立，所以它只能作为抗原包被量设计的起点，不能替代滴定实验。

## 依据与出处

无（减法模式：本文内容全部来自引子笔记，未引入外部来源）。