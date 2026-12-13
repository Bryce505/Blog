---
draft: true
reviewNotes:
  - "正文过短: 2902/13045=22% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,151 字符（原文 16,405，比例 19%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与 Avidity 的界定"
date: 2026-12-13
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的成败不只取决于操作细节，更取决于对抗原—抗体相互作用本身的理解。本文从抗原的大小与表位数量、epitope/epitype/paratope 的术语界定、affinity 与 avidity 的区别出发，再落到抗体应答的类型与稀释对血清表观亲和力的影响，梳理一套可用"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的成败不只取决于操作细节，更取决于对抗原—抗体相互作用本身的理解。本文从抗原的大小与表位数量、epitope/epitype/paratope 的术语界定、affinity 与 avidity 的区别出发，再落到抗体应答的类型与稀释对血清表观亲和力的影响，梳理一套可用于解释检测结果、设定试剂浓度的理论框架。

## 抗原大小如何决定可结合的 Fab 数量

分子越大，其复杂性也就越高。Fab 与抗原结合的面积大概是 20 nm²，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一估算有明确的前提限制：

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009, p. 127)

即该计算假定整个表面都具有抗原性（这很少是真实的），并且分子达到最大结合。

在实际应用上，这一计算可用来完成两件事：

> “calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009, p. 127)

## epitope、epitype 与 paratope 的界定

三个术语在讨论抗体特异性时经常被混用，需要分开：

- **epitope**：即 antigenic site，抗原上被抗体识别的位点。
- **epitype**：抗原上的一个区域，由一组化学结构非常相似的抗体（例如定义重叠或相互关联表位的 mAb）所识别；可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes).” (Crowther, 2009, p. 128)

- **paratope**：抗体上结合抗原表位的部分。

与之对应，抗体的结合强度分两个层次：单一结合位点的 affinity 与整体的 avidity。

## affinity 与 avidity：从单一结合位点到整体结合能

**affinity（binding affinity）** 指单一 epitope 与 paratope 之间的结合能量，也就是抗原 epitope 与抗体 paratope 在单一结合位点上的相互作用强度。该相互作用由非共价作用介导，包括氢键、静电作用、范德华力与疏水相互作用，并以平衡解离常数（K_D）定义。

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009, p. 136)

**avidity** 又称 functional affinity，指抗体与抗原的总结合能，是抗体在全部结合位点上总结合强度的度量。

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009, p. 130)

影响 avidity 的因素有三个：1) 各结合位点的 binding affinity；2) 抗体的效价（valency）；3) 抗体与抗原的结构排布。

## 抗体应答的异质性与检测形式的选择

抗原刺激机体产生的是多克隆抗体，且抗体类型并不仅限于 IgG，各 isotype 出现的时间顺序如下图所示：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）则是给予抗原、由机体自身产生保护性抗体。

经 sc（皮下）或 im（肌内）途径接种，可诱导产生多种 isotype。此时必须考虑检测策略：是测定总抗体、采用 isotype-specific assay，还是通过检测抗原清除来评估疫苗接种效果。

经口服或吸入途径免疫时，问题进一步聚焦到黏膜抗体：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)

即在特定情形下，针对 IgA 等同型抗体的检测可能比总抗体检测更能说明疫苗带来的保护作用。

## 稀释如何改变血清的表观 avidity

血清的 avidity 并非固定值，稀释本身即可改变它，因为稀释会去除某些抗体群体：

> “It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009, p. 137)

典型的场景是血清中同时存在少量高亲和力抗体与大量低亲和力抗体。在稀释倍数不大的免疫测定条件下，两类抗体竞争抗原位点，高亲和力抗体会优先反应；随稀释进行，高亲和力抗体的浓度不断下降，最终只剩下低亲和力抗体。由于异质性抗体群体的动力学（各抗体分子的相对浓度与亲和力），任何血清的稀释都可能影响其区分不同抗原的能力。在用免疫测定比较抗原与不同抗血清的差异活性时，这一点尤其需要留意。

## 小结

这套理论框架的核心在于区分两个层次：单个 epitope–paratope 相互作用的 affinity，与由亲和力、效价和结构排布共同决定的 avidity。抗原表面积除以 20 nm² 的算法只给出结合位点数的上限，其成立依赖“全表面具抗原性”与“最大结合”两个很少同时满足的假设，因此更适合用于试剂饱和量的估算而非精确计量。多克隆血清的 avidity 还会随稀释而漂移，使得检测形式（总抗体、isotype-specific 还是抗原清除）与稀释方案的选择直接决定结果的可解释性。