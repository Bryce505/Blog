---
draft: true
reviewNotes:
  - "正文过短: 3213/13096=25% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,004 字符（原文 16,470，比例 18%）超出 9,058～15,646 字符的区间"
title: "免疫检测的理论基础：抗原表位、抗体亲和力与免疫应答"
date: 2026-12-23
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的反应信号取决于抗原与抗体之间的结合；要理解这一结合，并解释检测条件为什么会影响结果，需要先弄清几个基本概念。本文围绕抗原侧的表位数量估算与表位定义、抗体侧的亲和力（affinity）与亲合力（avidity）之分、血清稀释对亲合力的影响，以及免疫应答产生的抗体类型及"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的反应信号取决于抗原与抗体之间的结合；要理解这一结合，并解释检测条件为什么会影响结果，需要先弄清几个基本概念。本文围绕抗原侧的表位数量估算与表位定义、抗体侧的亲和力（affinity）与亲合力（avidity）之分、血清稀释对亲合力的影响，以及免疫应答产生的抗体类型及其检测方式，整理这一章的理论要点。

## 抗原分子大小如何限制可用的 Fab 结合位点数

分子越大，其复杂性也就越高。

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

不过这一估算有一个前提：它基于“整个表面都具有抗原性”和“分子达到最大结合”这两个假设，而前者很少成立（Crowther, 2009）。因此，与其把这一计算当作真实表位计数，不如把它当作饱和用量和负载量估算的起点：原文给出的用途是 calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface（Crowther, 2009）。

## 表位、表位型与 paratope

在原子与亚基尺度上，几个术语需要区分：

- **epitope** 指抗原上的抗原位点（antigenic site）；
- **paratope** 指抗体上结合抗原表位的部分；
- **epitype** 则是 Crowther 给出的一个更细的概念：an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes)；它可以被视为同一抗原位点上由特异性略有差异的一组抗体所界定的区域（Crowther, 2009）。

## 亲和力与亲合力：单价结合能与整体结合强度

### affinity：单个结合位点的结合强度

affinity 有三层含义：（1）单个表位与 paratope 之间的能量；（2）抗原表位与抗体 paratope 在 at a singular binding site 上的相互作用强度，其基础是非共价作用，包括氢键、静电作用、范德华力和疏水相互作用，并由平衡解离常数（KD）定义。Crowther 的表述是：the binding energy between an antibody molecule and an antigen determinant is termed affinity（Crowther, 2009）。

### avidity：功能亲和力

avidity 又称 functional affinity，指抗体在各个结合位点上的总体结合强度，也就是与抗原的总结合能。它由三个因素决定：1）binding affinity，2）valency，3）抗体与抗原的结构排布。原文的概括是：the avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites（Crowther, 2009）。

### 两者在抗血清中的关系

在多克隆血清的语境下，avidity 可理解为血清中异质性抗体与各种抗原位点（表位）之间所有不同亲和力的总和（Crowther, 2009）。亲和力描述的是单个位点上的相互作用强度，亲合力描述的是整个抗体群体、多个位点的叠加结果；这层区分，正是下面讨论稀释问题的基础。

## 稀释为什么会改变血清的亲合力

需要认识到一点：血清的 avidity 在稀释时可能发生变化，因为操作者可能把某些抗体群体稀释掉（Crowther, 2009）。

原文举的例子很直观：一份血清中可能同时含有少量针对某复杂抗原的高亲和力抗体和大量低亲和力抗体。在血清未被大幅稀释的免疫检测条件下，高亲和力抗体与低亲和力抗体竞争抗原位点，高亲和力抗体优先反应；稀释后，高亲和力抗体的浓度不断下降，最终剩下的只有低亲和力抗体。这一点在使用免疫检测、通过不同抗血清的差异活性来比较抗原时尤为重要：由于异质性抗体群的动态（各抗体分子的相对浓度与亲和力），任何血清的稀释都可能影响其区分不同抗原的能力（Crowther, 2009）。

## 免疫应答产生的抗体类型与检测设计

抗体应对抗原刺激而多克隆产生，并且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图（Crowther, 2009）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫与主动免疫的区别在于：被动免疫是直接给出中和抗体，主动免疫是给予抗原、由机体产生保护性抗体。

给药的免疫途径决定了抗体的类型组成。sc-皮下注射或 im-肌内注射可以诱导产生多种抗体类型（isotype），因此必须考虑是使用总抗体检测、isotype-specific assay，还是检测抗原清除来评估疫苗接种效果。

口服或吸入免疫时，问题更具体：the immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody（Crowther, 2009）。

## 结论与适用边界

这一章提供的是解释 ELISA 反应的框架，不能直接用来进行定量推算：用球形表面积除以 20 得到的只是 Fab 结合位点数的上限，其前提是“整个表面都具有抗原性”和“达到最大结合”，前者很少成立（Crowther, 2009）。同样，affinity 是一个单价位点的结合能，avidity 是抗体群体对多个位点的整体结合强度；用血清做检测时，不能只凭亲和力来推断整体结合行为，且稀释本身就会改变亲和力与亲合力之间的平衡，进而影响抗血清区分不同抗原的能力（Crowther, 2009）。抗体类型的多样性还意味着，检测形式的选择（总抗体、isotype-specific 还是抗原清除）会决定能观察到什么；sc/im 与口服/吸入途径适用不同判断，尤其需要单独考察 IgA。

尚未展开的部分也很明确：KD 的实测方法、亲和力与亲合力的定量比较，以及表位数量估算在具体抗原上的修正，都没有在本章展开，需要结合具体的检测体系另行确定。