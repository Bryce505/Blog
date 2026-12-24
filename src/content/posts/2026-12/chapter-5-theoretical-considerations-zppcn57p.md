---
draft: true
reviewNotes:
  - "正文过短: 3490/13045=27% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,406 字符（原文 16,405，比例 21%）超出 9,023～15,585 字符的区间"
title: "ELISA 检测的理论基础：抗原特性、抗体亲和力与检测方案选择"
date: 2026-12-24
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理了 ELISA 方法设计背后的几组基础概念：抗原的尺寸如何决定可结合位点的数量、表位与表位型如何界定、亲和力与亲合力（affinity 与 avidity）的区别及其影响因素，以及免疫接种途径和抗体类型（isotype）会如何影响检测方案的选择。全文按“抗原—抗体—免"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理了 ELISA 方法设计背后的几组基础概念：抗原的尺寸如何决定可结合位点的数量、表位与表位型如何界定、亲和力与亲合力（affinity 与 avidity）的区别及其影响因素，以及免疫接种途径和抗体类型（isotype）会如何影响检测方案的选择。全文按“抗原—抗体—免疫应答—方法选择”的顺序展开。

## 抗原尺寸与抗体结合位点数量的估算

抗原分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

需要留意这一估算本身的前提——"Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally" (Crowther, 2009)。也就是说，它假定了整个表面都具有抗原性（这很少成立），并且抗体按最大数量结合，因此结果只能看作上限。

这一算法在实际中的用途是："calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface" (Crowther, 2009)——即估算饱和某一抗原所需的抗体量，或测定抗体结合量随可用表面积的变化关系。

## 表位、表位型与互补位：术语的界定

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。

在这两者之外还有 epitype 的概念："An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site" (Crowther, 2009)。

## 亲和力与亲合力：单位点结合能 vs 整体结合强度

### affinity（结合亲和力）

1. 单一 epitope 与 paratope 之间的能量；
2. 亲和力是抗原 epitope 与抗体 paratope 在**单个结合位点**上相互作用的强度；
3. 亲和力由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并以平衡解离常数（K_D）定义。

### avidity（亲合力，即 functional affinity）

1. 与抗原本体的整体结合能；"The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites" (Crowther, 2009)；
2. 抗体在所有结合位点上总结合强度的度量称为 avidity，也称 functional affinity；
3. 三个影响因素：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question。

这两组定义在血清层面还有另一种表述："The binding energy between an antibody molecule and an antigen determinant is termed affinity." (Crowther, 2009)；而"Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)" (Crowther, 2009)。

## 血清稀释如何改变亲合力与抗原判别能力

血清的亲合力并不是一个固定值。"It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies" (Crowther, 2009)。

具体机制在于血清中抗体群体的异质性：设想一份血清，其中对某一复杂抗原表现为高亲和力的抗体数量很少，而低亲和力抗体数量很多。在血清**未大幅稀释**的免疫测定条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体优先反应**；一旦稀释，高亲和力抗体的浓度下降，最终只剩下低亲和力抗体。因此，"The dilution of any serum can affect its ability to discriminate between antigens" (Crowther, 2009)，这一点在操作者用免疫测定比较不同抗血清与不同抗原的反应差异时尤为重要。

## 免疫接种后的抗体类型与检测方案选择

抗原刺激产生的抗体是多克隆的，抗体类型并不仅限于 IgG；各抗体类型的产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->
(Crowther, 2009)

被动免疫（passive immunization）是直接注射中和抗体；主动免疫（active immunization）是给予抗原、诱导机体产生保护性抗体。疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这两种途径可以诱导产生多种抗体类型（isotype）；因此必须考虑：用总抗体检测、isotype-specific assay，还是用抗原清除的检测来评估疫苗接种效果。

对于口服/吸入免疫，问题进一步聚焦到同种型上："The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody" (Crowther, 2009, p. 140)。

## 小结：这些概念在方法设计中的位置

以上几组概念各自划出了一条边界。结合位点数量的估算建立在“整个表面都具有抗原性”和“分子取最大结合”两个假设之上，只能作为上限使用；affinity 描述的是单个位点的非共价相互作用，avidity 则是群体与多位点的总和，并且会随稀释改变，因而会连带改变血清区分不同抗原的能力；免疫途径决定了产生的抗体类型，也就决定了检测应当测总抗体还是特定 isotype（例如口服/吸入免疫中的 IgA）。把这些前提和边界先确定下来，抗体用量估算、稀释度选择与检测格式的选择才有依据。