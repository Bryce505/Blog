---
draft: true
reviewNotes:
  - "正文过短: 3585/13045=27% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,523 字符（原文 16,405，比例 21%）超出 9,023～15,585 字符的区间"
title: "ELISA 检测的理论基础：抗原表位、抗体亲和力与免疫应答"
date: 2026-12-21
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文整理 ELISA 检测的理论基础，围绕抗原大小与表位定义、affinity 与 avidity 的区别，以及免疫后抗体类型和检测选择展开。内容按抗原特性、抗体结合、血清异质性与免疫应答的顺序组织，便于在方法设计和结果解释时核对理论前提。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文整理 ELISA 检测的理论基础，围绕抗原大小与表位定义、affinity 与 avidity 的区别，以及免疫后抗体类型和检测选择展开。内容按抗原特性、抗体结合、血清异质性与免疫应答的顺序组织，便于在方法设计和结果解释时核对理论前提。

## 抗原大小如何决定 Fab 结合位点数量的上限

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009).

这样的计算是基于整个表面具有抗原性(很少是真实的)和分子最大结合的事实。

这一估算可用于：

> “calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009).

因此，由分子尺寸推导出的 Fab 结合位点数只是一个上限，其前提——整个表面均具有抗原性、且分子达到最大结合——在实际情况中很少成立。

## 表位、表位型与 paratope：抗原识别的基本定义

epitope：antigenic site；paratope：抗体上结合抗原表位的部分。

Epitype 的定义为：

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009).

表位型是抗原上的一个区域，由一组化学结构非常相似的抗体(例如, mAbs ,它们定义重叠或相互关联的表位)识别。表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

## affinity 与 avidity：单点结合能与总体结合强度

affinity（binding affinity）包括三层含义：

- 单个 epitope 与 paratope 之间的能量；
- 在单个结合位点上，抗原表位与抗体 paratope 之间相互作用的强度；
- 由非共价相互作用介导，包括氢键、静电键、范德华力和疏水相互作用，并以平衡解离常数（K<sub>D</sub>）定义。

avidity 又称 functional affinity，指与抗原的总体结合能：

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009).

抗体在每个结合位点的总结合强度称为 avidity，也称 functional affinity。其三个影响因素为：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question.

## 抗体应答的异质性：稀释为什么会改变血清 avidity

应对抗原刺激产生多克隆抗体，且抗体类型并不仅限于IgG；抗体类型产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\
(Crowther, 2009)

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

抗体分子与抗原决定簇之间的结合能称为亲和力。

> “Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009).

Avidity 可视为血清中异质性抗体与各抗原位点（表位）之间所有不同亲和力的总和。

> “It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009).

血清的 avidity 在稀释时可能发生变化，因为操作者可能稀释掉某些抗体群体。例如，血清中可能同时存在少量高亲和力抗体和大量低亲和力抗体；在血清未大幅稀释时，高、低亲和力抗体竞争抗原位点，高亲和力抗体优先反应；稀释后高亲和力抗体浓度降低，最终只剩低亲和力抗体。这类问题在用免疫分析比较不同抗血清对抗原的差异活性时很重要；稀释任何血清都可能影响其区分抗原的能力，原因在于异质性抗体群体的动力学，包括各抗体分子的相对浓度和亲和力 (Crowther, 2009)。

## 免疫途径与抗体 isotype：疫苗效果评估应选哪种检测

被动免疫（passive immunization）直接给予中和抗体；主动免疫（active immunization）通过给予抗原来产生保护性抗体。

疫苗注射方式：sc-皮下注射或im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype；必须考虑是否使用总抗体检测，isotype-specific assay或检测抗原清除的检测来评估疫苗接种效果；

口服/吸入免疫时：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140).

免疫学家必须决定同型抗体(特别是IgA )的检测是否能比总抗体的检测更深入地了解疫苗接种的好处。

## 理论要点与适用边界

上述内容给出的是 ELISA 理论层面的边界：由分子尺寸估算的 Fab 结合位点数依赖“整个表面均具抗原性”和“最大结合”两个很少成立的前提；epitope、epitype 与 paratope 区分了抗原位点及抗体识别区域；affinity 描述单个结合位点的结合能，avidity 则是异质性抗体群体与多个抗原位点结合的总和或功能亲和力。血清 avidity 会随稀释改变，稀释可能影响血清区分抗原的能力；免疫途径和抗体 isotype 又决定了疫苗效果评估中总抗体、isotype-specific assay 与抗原清除检测之间的选择。