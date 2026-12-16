---
draft: true
reviewNotes:
  - "正文过短: 4070/13045=31% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,495 字符（原文 16,405，比例 27%）超出 9,023～15,585 字符的区间"
title: "ELISA 理论基础：抗原表位、抗体亲和力与 avidity"
date: 2026-12-16
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理了 ELISA 反应所依赖的几项基础概念：抗原分子尺寸与可及表位数量的关系、epitope、epitype 与 paratope 的界定、affinity 与 avidity 的区别，以及免疫接种后抗体类型的产生规律如何影响检测形式的选择。内容按从抗原到抗体的顺序展开"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理了 ELISA 反应所依赖的几项基础概念：抗原分子尺寸与可及表位数量的关系、epitope、epitype 与 paratope 的界定、affinity 与 avidity 的区别，以及免疫接种后抗体类型的产生规律如何影响检测形式的选择。内容按从抗原到抗体的顺序展开，并补充了血清稀释这一容易被忽略的变量对 avidity 的影响。

## 抗原尺寸决定可结合位点数：一个只给出上限的估算

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；因此，可以通过先计算分子的球形表面积，再把表面积除以 20，获得 Fab 结合位点的最大数量。

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)

上述计算基于两个前提：整个表面具有抗原性（实际上很少如此），以及分子达到最大结合。正因如此，该估算给的是上限值，在实际工作中的用途是：

> “calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)

即推算饱和一定量抗原所需的抗体量，或测量抗体结合量随可用表面的变化。

## 表位相关术语：epitope、epitype 与 paratope

**epitope** 即 antigenic site（抗原位点）。

**epitype**：

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)

也就是说，表位型是抗原上的一个区域，由一组识别化学结构非常相似的近缘抗体（例如定义重叠或相互关联表位的 mAb）所识别；它可以看作识别同一抗原位点、但特异性略有差异的一群抗体所对应的区域。

**paratope**：抗体上结合抗原表位的部分。

## 亲和力与 avidity：单点结合能和整体结合强度

**affinity（binding affinity）** 指单个 epitope 与 paratope 之间的结合能。也就是说，它表示抗原 epitope 与抗体 paratope 在单一结合位点上的相互作用强度。亲和力由非共价相互作用介导，包括氢键、静电作用、范德华力与疏水相互作用，并以解离平衡常数（K_D）定义。

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

**avidity（functional affinity）** 指与抗原的整体结合能，它是抗体在每个结合位点上总结合强度的量度，也称为 functional affinity。

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)

> “Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)

avidity 有三个影响因素：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question。

## 血清稀释会改变 avidity，也会改变抗原鉴别能力

> “It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)

也就是说，稀释可能把血清中的某些抗体群体一并稀释掉，因此 avidity 并非血清的固定属性。

> “As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

其含义是：当血清中只有少量高亲和力抗体、同时有大量低亲和力抗体时，在稀释程度不大的免疫分析条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度会不断下降，直至只剩低亲和力抗体。因此，当用不同抗血清对抗原的差异活性进行比较时，任何血清的稀释都可能改变其区分抗原的能力。这种区分能力取决于异质性抗体群体的动态，包括各抗体分子的相对浓度与亲和力。

## 免疫应答中的抗体类型与检测形式的选择

对抗原刺激的应答产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

**passive immunization**：直接注射中和抗体；**active immunization**：给予抗原，产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射）；这种方式可以诱导产生多种抗体类型（isotype）。因此，必须考虑用总抗体检测、isotype-specific assay 还是检测抗原清除来评估疫苗接种效果。

口服或吸入免疫时：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)

即需要判断：针对 isotype-specific 抗体（尤其是 IgA）的检测，是否能比总抗体检测更深入地反映疫苗接种的获益。

## 小结：这些理论前提的适用边界

上述几条概念各有其成立条件：由表面积除以 20 得到的 Fab 结合位点数只是上限，前提是整个分子表面都具有抗原性且结合达到最大，而这两点在真实抗原上很少同时成立。affinity 描述的是单个 epitope 与单个 paratope 之间的结合能，avidity 则是异质性抗体群体与多个抗原位点结合的总和，由亲和力、价数以及抗体与抗原的结构排布共同决定。由于稀释会改变血清中各亲和力抗体群体的相对浓度，avidity 与血清区分不同抗原的能力都会随稀释条件漂移；在评估疫苗接种效果时，先确定检测形式（总抗体、isotype-specific 还是抗原清除）与免疫途径相匹配，是必要的取巧空间最小的环节。