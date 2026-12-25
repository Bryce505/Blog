---
draft: true
reviewNotes:
  - "正文过短: 3857/13045=30% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,854 字符（原文 16,405，比例 23%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原特性、抗体亲和力与亲合力及免疫应答"
date: 2026-12-25
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的检测表现取决于抗原、抗体和免疫应答三方面的理论前提。本文围绕抗原尺寸与可结合位点估算、表位与互补位定义、亲和力与亲合力的区别，以及血清稀释和免疫接种对抗体群的影响，梳理这些概念之间的边界。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的检测表现取决于抗原、抗体和免疫应答三方面的理论前提。本文围绕抗原尺寸与可结合位点估算、表位与互补位定义、亲和力与亲合力的区别，以及血清稀释和免疫接种对抗体群的影响，梳理这些概念之间的边界。

## 抗原尺寸与可结合位点数量的估算

分子越大，其复杂性越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一估算依赖两个前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。也就是说，它假定整个表面都具有抗原性，且分子达到最大结合，而前者很少成立。

在应用层面，该类计算可用于“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)。

## 表位、表位型与互补位：抗原—抗体识别的结构单位

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。epitype 则是抗原上的一个区域，由一组化学结构非常相似的抗体识别，例如定义重叠或相互关联表位的 mAbs，可视为识别与同一抗原位点反应、特异性略有不同的抗体的区域。

原文定义如下：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。

## 抗体亲和力与亲合力：从单一位点到整体结合强度

affinity 是单一表位与互补位之间的结合能，即抗原表位与抗体互补位在单个结合位点上的相互作用强度。亲和力由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并以平衡解离常数 K<sub>D</sub> 定义。

“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

avidity 又称 functional affinity，指抗体与抗原的整体结合能，即抗体在每个结合位点上总结合强度的量度。“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)。亲合力受三个因素影响：binding affinity、valency，以及抗体与抗原的结构排列。

“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)。

## 血清稀释如何改变抗体的功能亲合力

血清的 avidity 在稀释时可能发生变化，因为操作者可能稀释掉某些抗体群体。“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。

原文给出的例子是：“As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

## 免疫应答与抗体类型：检测设计需要区分的问题

应对抗原刺激产生的抗体为多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\
(Crowther, 2009)

被动免疫直接给予中和抗体；主动免疫则给予抗原以产生保护性抗体。疫苗注射方式包括 sc-皮下注射或 im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype，因此必须考虑是否使用总抗体检测、isotype-specific assay 或检测抗原清除的检测来评估疫苗接种效果。

口服/吸入免疫时，“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009)。也就是说，免疫分析人员需要判断同型抗体（特别是 IgA）检测是否比总抗体检测更能揭示疫苗接种带来的益处。

## 这些理论考量的边界与未决问题

Fab 结合位点数量的估算基于“整个表面具有抗原性”和“分子最大结合”两个前提，而前者很少成立。亲和力描述单一结合位点的结合能；亲合力则是整体或功能亲和力，受 binding affinity、valency 和结构排列影响，并可能随血清稀释而改变。免疫应答产生多克隆、多 isotype 抗体，因此疫苗接种效果评估需在总抗体、isotype-specific assay 和抗原清除检测之间作出选择。这些前提和选择共同界定了 ELISA 中抗原—抗体反应解读的边界。