---
draft: true
reviewNotes:
  - "正文过短: 4278/13045=33% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,377 字符（原文 16,405，比例 27%）超出 9,023～15,585 字符的区间"
title: "ELISA 检测的理论基础：抗原表位、抗体亲和力与免疫应答"
date: 2026-12-17
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理了 ELISA 检测赖以成立的理论前提：抗原的分子大小如何决定可结合表位的上限、epitope 与 epitype 的定义边界、亲和力（affinity）与 avidity 的区别，以及免疫途径如何决定抗体应答的类型构成。内容按「抗原 → 抗体 → 结合强度 → 免疫"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理了 ELISA 检测赖以成立的理论前提：抗原的分子大小如何决定可结合表位的上限、epitope 与 epitype 的定义边界、亲和力（affinity）与 avidity 的区别，以及免疫途径如何决定抗体应答的类型构成。内容按「抗原 → 抗体 → 结合强度 → 免疫应答与稀释效应」的顺序组织。

## 抗原分子大小与最大表位数的估算

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一算法有明确前提：

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally" (Crowther, 2009)

即：这样的计算基于「整个表面都具有抗原性」（这很少是真实的）和「分子达到最大结合」两个前提。

其用途在于估算饱和某种抗原所需的抗体量，或测定抗体结合水平随可用表面积的变化：

> "calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface" (Crowther, 2009)

## 表位、表位型与抗体结合部位

- **epitope**：antigenic site；
- **epitype**：一个互补的概念，指受同一组密切相关抗体识别的抗原区域：

> "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site" (Crowther, 2009)

即：表位型是抗原上的一个区域，由一组化学结构非常相似的抗体识别（例如 mAbs，它们所定义的表位彼此重叠或相互关联）；表位型也可视为同一抗原位点上特异性略有差异的一组抗体所识别的区域。

- **paratope**：抗体上结合抗原表位的部分。

## 亲和力（affinity）与 avidity：单点结合能与总体结合强度

**affinity（结合亲和力）** 指单个结合位点上 epitope 与 paratope 之间的结合能：

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity." (Crowther, 2009)

它由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并以平衡解离常数（K_D）定义。

**avidity（功能性亲和力，functional affinity）** 则是抗体在所有结合位点上的总结合强度：

> "The measure of the total binding strength of an antibody at every binding site is termed avidity. Avidity is also known as the functional affinity."

在血清这类异质抗体群体中：

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites" (Crowther, 2009)

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)" (Crowther, 2009)

avidity 取决于三个因素：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question.

## 稀释对血清 avidity 的影响

由于血清中的抗体是异质的，稀释操作会改变参与竞争的抗体群体构成：

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies" (Crowther, 2009)

> "As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules)." (Crowther, 2009)

## 免疫方式与抗体应答的多样性

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG。抗体类型产生的时间顺序见下图：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

不同免疫途径产生的抗体类型（isotype）各异，直接影响检测策略：

- **passive immunization**：直接注射中和抗体；
- **active immunization**：给予抗原，使其产生保护性抗体；
- **疫苗注射方式**：sc-皮下注射或 im-肌内注射，可诱导产生多种抗体 isotype；因此必须考虑是以总抗体检测、isotype-specific assay，还是以抗原清除检测来评估疫苗接种效果；
- **口服/吸入免疫**：

> "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody" (Crowther, 2009, p. 140)

即：免疫分析人员必须判断，同型抗体（特别是 IgA）的检测是否能比总抗体检测更深入地反映疫苗接种的获益。

## 小结：这些理论前提在 ELISA 中的落点

表位数上限的估算可作为饱和抗体用量与表面积-结合关系的起点，但其「整个表面具抗原性」与「最大结合」两个假设在多数真实抗原上并不成立；epitope 与 epitype 的区分提示，单克隆抗体对同一区域的特异性识别存在重叠与微妙差异；affinity 描述单一结合位点，avidity 描述异质抗体群体的总体结合强度，二者受结合亲和力、价数与抗原-抗体结构排布共同支配；稀释会改变血清的 avidity，从而改变其区分不同抗原的能力，这是比较不同抗血清活性的检测中必须控制的变量；免疫途径决定 isotype 构成，检测对象是总抗体、特定 isotype 还是抗原清除，需在方法设计时一并确定。