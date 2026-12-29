---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 3630/13045=28% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,485 字符（原文 16,405，比例 21%）超出 9,023～15,585 字符的区间"
title: "ELISA 检测的理论基础：抗原表位、抗体亲和力与亲合力"
date: 2026-12-29
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理自 ELISA 理论章节的核心内容，按四条线索展开：抗原一侧的分子大小与表位定义；抗体一侧的亲和力（affinity）与亲合力（avidity）的区分；抗体应答产生的多克隆性及其在稀释下的表现；免疫途径对检测指标选择的影响。它不讨论具体操作步骤，只交代这些概念如何约束"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理自 ELISA 理论章节的核心内容，按四条线索展开：抗原一侧的分子大小与表位定义；抗体一侧的亲和力（affinity）与亲合力（avidity）的区分；抗体应答产生的多克隆性及其在稀释下的表现；免疫途径对检测指标选择的影响。它不讨论具体操作步骤，只交代这些概念如何约束 ELISA 的读数与判断。

## 抗原大小如何限制可用的结合位点

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一估算的适用边界需要单独说明。Crowther 指出，“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” —— 也就是说，它同时假设整个表面都具有抗原性（这很少真实）并且分子达到最大结合 (Crowther, 2009, p. 127)。因此该数字只能作为上界参考，而非实际表位数。

即便如此，这个思路在实验设计上仍有用：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009, p. 127)。即用它来估算饱和某抗原所需的抗体量，或测定抗体结合量随可用表面变化的规律。

## 表位、表位型与互补位：几个容易混淆的定义

**epitope** 即 antigenic site。**paratope** 是抗体上结合抗原表位的部分。

介于两者之间还有一个容易忽略的概念 **epitype**：它是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAb，它们定义重叠或相互关联的表位）识别；可以把 epitype 看作识别同一抗原位点、但特异性略有差异的一组抗体所对应的区域 (Crowther, 2009, p. 128)。区分 epitope 与 epitype 的意义在于：同一抗原位点在不同抗体眼中并非完全等同，抗体组合的细微差异会改变所“看到”的区域。

## 亲和力与亲合力：单一结合位点与整体结合强度

**affinity（binding affinity）** 的要点有三：它是单个表位与互补位之间的能量；指抗原表位与抗体互补位在单个结合位点上相互作用的强度；由非共价相互作用介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡解离常数（K_D）定义。

**avidity（functional affinity）** 指的是与抗原的总结合能。它是平均结合能，来自一群抗体结合不同抗原位点时全部单个亲和力之和 (Crowther, 2009, p. 130)；Avidity 是抗体每个结合位点总结合强度的度量，也称 functional affinity。其影响因素有三：1) the binding affinity, 2) valency, 3) the structural arrangement of the antibody and antigen in question。

换言之，亲和力描述的是占据单个位点的结合强度，亲合力描述的是整个分子（乃至整个血清）对多价抗原的整体结合强度，因此亲合力同时受亲和力、价数和空间排列三者约束。

## 抗体应答的多克隆性与抗体类型

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\
(Crowther, 2009, p. 135)

Crowther 在抗体水平上重申了这两个概念：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009, p. 136)；而“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)”，即亲合力可以看作是血清中包含的异质抗体与各种抗原位点（表位）之间所有不同亲和力的总和 (Crowther, 2009, p. 137)。

## 血清稀释如何改变亲合力的表现

既然亲合力是异质抗体群体亲和力的总和，它就不是血清的固有常数：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009, p. 137)。

Crowther 举的例子是：血清中含少量对抗原复合物呈高亲和力的抗体，以及大量低亲和力抗体。在血清未大幅稀释的免疫检测条件下，高、低亲和力抗体会竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度会被降低，直到最后只剩低亲和力抗体。这类问题之所以重要，是因为操作者可能用免疫检测比较不同抗血清与抗原的差异性反应，而任何血清的稀释都可能影响其区分不同抗原的能力——原因在于异质性抗体群体的动力学，即各个抗体分子的相对浓度与亲和力 (Crowther, 2009, p. 137)。

实践含义是：血清稀释度本身就是一个影响判断的变量，比对不同抗血清或不同抗原时，需要把稀释度作为实验条件固定或明确报告。

## 免疫途径与检测指标的选择

**被动免疫**指直接注射中和抗体；**主动免疫**指给予抗原，使机体产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射）；这种方式可以诱导产生多种抗体类型（isotype），因此必须考虑是否使用总抗体检测、isotype-specific assay 或检测抗原清除的检测来评估疫苗接种效果。

对于口服/吸入免疫，问题更为具体。Crowther 的表述是：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” —— 免疫检测的开发者必须决定，同型抗体（尤其是 IgA）的检测是否能比总抗体检测更深入地反映疫苗接种的获益 (Crowther, 2009, p. 140)。

## 结语：这些概念各自约束什么

这几部分内容对应 ELISA 设计中不同层面的判断：表位数量与空间排列决定了可结合位点的上界，但球形表面积除以 20nm^2 的估算同时依赖“整个表面均具抗原性”和“分子达到最大结合”两个不成立的前提，只能作上界参考；affinity 是单个位点层面的 K_D 度量，avidity 才是血清或多价抗体在多表位上的整体表现，并受亲和力、价数与结构排列共同影响；由于血清是异质抗体群体，稀释会改变群体的相对组成，从而改变 avidity 及抗体区分抗原的能力；免疫途径（sc/im 与口服/吸入）则决定了需要考虑的抗体类型，进而决定检测用总抗体、isotype-specific 还是抗原清除。这些是概念层面的边界条件，具体的滴度确定与试剂配比属于另一章节的内容。

## 依据与出处

（本篇为减法模式，未新增实质内容，故不列出来源条目。）