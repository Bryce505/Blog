---
draft: true
reviewNotes:
  - "正文过短: 3848/13096=29% < 40%"
  - "空壳章节（正文不足 120 字）: ['免疫应答产生的抗体：多克隆与类型差异']"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,336 字符（原文 16,470，比例 26%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原特性、抗体亲和力与免疫应答"
date: 2026-12-24
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理了 ELISA 设计中几项前置理论：抗原的尺寸与表位结构决定了可供抗体结合的表面位点数量，亲和力与亲合力分别刻画单价结合能与整体结合强度，而免疫途径决定了血清中抗体类型与组成的异质性。以下按「抗原—抗体—免疫应答」的顺序归纳。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理了 ELISA 设计中几项前置理论：抗原的尺寸与表位结构决定了可供抗体结合的表面位点数量，亲和力与亲合力分别刻画单价结合能与整体结合强度，而免疫途径决定了血清中抗体类型与组成的异质性。以下按「抗原—抗体—免疫应答」的顺序归纳。

## 抗原尺寸与 Fab 结合位点数量的估算

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

需要记住这一估算成立的前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。也就是说，这样的计算基于整个表面具有抗原性（这很少真实）和分子达到最大结合这两个假设。

这一估算的用途是：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)，即计算使某一抗原饱和所需的抗体量，或测定抗体结合水平随可用表面的变化。

## 表位、表位型与副位点

**epitope**：antigenic site。

**epitype**：抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAb，它们界定重叠或相互关联的表位）所识别；可视作识别与同一抗原位点反应的、特异性略有不同的抗体的区域。原文为：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。

**paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单价结合能与整体结合强度

**affinity（binding affinity）** 是单个 epitope 与 paratope 之间的能量，指抗原 epitope 与抗体 paratope 在单一结合位点上的相互作用强度；“The binding energy between an antibody molecule and an antigen determinant is termed affinity” (Crowther, 2009)。Affinity 由非共价相互作用介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡解离常数（K_D）定义。

**avidity（functional affinity）** 是与抗原的整体结合能，即抗体在其每一个结合位点上总结合强度的度量。原文将其表述为抗体群体与不同抗原位点结合时各单价亲和力的加和平均：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)；也可视作血清中异质性抗体与各种抗原位点（epitope）之间所有不同亲和力的总和：“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)。

Avidity 有三个影响因素：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

## 血清稀释对亲合力与抗原区分能力的影响

必须认识到，血清的 avidity 在稀释时可能发生变化，因为操作者可能在稀释过程中去掉某些抗体群体：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。

> “As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

## 免疫应答产生的抗体：多克隆与类型差异

机体应对抗原刺激产生的抗体是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图 (Crowther, 2009)。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

## 免疫与疫苗接种中检测策略的选择

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）是给予抗原，由机体产生保护性抗体。

疫苗注射方式：sc 皮下注射或 im 肌内注射；这种方式可以诱导产生多种抗体类型（isotype）。因此，必须考虑用总抗体检测、isotype-specific assay，还是检测抗原清除来评估疫苗接种效果。

口服或吸入免疫时，免疫分析工作者必须判断：isotype-specific 抗体（尤其是 IgA）的检测能否比总抗体检测更深入地反映疫苗接种的获益；“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。

## 适用边界与尚未解决的问题

几项概念各有其适用边界。由球形表面积除以每 20 nm^2 推算最大 Fab 结合位点数，成立的前提是整个表面都具有抗原性且分子达到最大结合；对大多数抗原而言，这两个前提只能视为上限估计。Affinity 只描述单一 epitope–paratope 结合位点上的相互作用强度，avidity 才反映抗体整体的结合强度，并受 binding affinity、valency 与抗体/抗原结构排列三者共同决定。

由此引出的实际问题是：血清是异质性抗体群体，稀释会改变其 avidity，进而影响不同抗血清之间比较抗原差异的能力，这一变量在比较实验中需加以控制。另一个尚未解决的选择是检测项目的取舍：免疫途径（sc/im 与口服/吸入）决定诱导出的 isotype 组成，而用总抗体检测、isotype-specific 检测还是抗原清除检测来评价免疫效果，需要根据目的来判断。