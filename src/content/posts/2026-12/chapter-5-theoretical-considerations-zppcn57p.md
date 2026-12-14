---
draft: true
reviewNotes:
  - "正文过短: 3317/13045=25% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,530 字符（原文 16,405，比例 22%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体结合力与免疫应答"
date: 2026-12-14
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理自 Crowther《The ELISA Guidebook》第五章，讨论的是 ELISA 在方法学上成立的几个前提：抗原一侧的分子大小与表位数量、表位相关术语的界定、抗体一侧的亲和力与亲合力之别，以及免疫应答本身如何决定抗体的多克隆性与同种型构成。全文按「抗原—抗体"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理自 Crowther《The ELISA Guidebook》第五章，讨论的是 ELISA 在方法学上成立的几个前提：抗原一侧的分子大小与表位数量、表位相关术语的界定、抗体一侧的亲和力与亲合力之别，以及免疫应答本身如何决定抗体的多克隆性与同种型构成。全文按「抗原—抗体—免疫应答—检测策略」的顺序组织，最后归拢这些理论前提在方法开发中的落点。

## 抗原性由分子大小与可及表面积共同决定

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量。

这个算法给出的是上限。Crowther 对此的限定是："Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（Crowther, 2009）。整个表面都具有抗原性、且分子达到最大结合，这两个条件在真实体系里都很少同时成立，因此算出的位点数只能当作理论上限看待。

它的实际用途有两处：一是 "calculate how much antibody is needed to saturate any agent"，二是 "measure the level of antibody attachment as a function of available surface"（Crowther, 2009）。

## 表位、表位型与互补位：三个容易混淆的术语

**epitope** 即 antigenic site，是抗原上被抗体识别的位点。**paratope** 则是抗体上结合抗原表位的部分，与 epitope 构成一对互补结构。

夹在两者之间、最容易被忽略的是 **epitype**（表位型）。Crowther 的定义是："An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site"（Crowther, 2009）。换言之，表位型描述的不是单个抗体—抗原配对，而是一组化学结构高度相似的抗体所共同界定的一块区域，这块区域内的抗体针对同一抗原位点、特异性略有差异。

## 亲和力与亲合力：单一位点与整体结合

### affinity

亲和力指的是单一结合位点上的相互作用强度：它是抗原 epitope 与抗体 paratope 在单个位点上的结合强度，本质是抗原决定簇与抗体分子之间的结合能（Crowther, 2009）。这种结合由非共价作用介导，包括氢键、静电作用、范德华力和疏水相互作用，并以平衡解离常数（K<sub>D</sub>）来定义。

### avidity

亲合力又称功能亲和力（functional affinity），衡量的是抗体在所有结合位点上的总结合强度。Crowther 给的表述是："The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites"，即血清中异质性抗体与各抗原位点之间所有不同亲和力的总和（Crowther, 2009）。

影响亲合力的有三个因素：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

## 免疫应答产生的抗体是多克隆的

应对抗原刺激产生的抗体是多克隆的，且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

Crowther, 2009

这一点的直接后果是：讨论「抗体的亲和力」时，所指的往往不是一个均一的数值，而是一个分布。

## 血清稀释会改变表观亲合力

亲合力之所以不能当作抗体的固有常数，是因为稀释会改变抗体群的组成。Crowther 举的例子是：一份血清中可能同时存在 "a low quantity of antibodies showing high affinity" 和 "a high quantity of low-affinity antibody"。在该血清稀释度不高时，高亲和力与低亲和力抗体竞争抗原位点，"the high-affinity antibodies would react preferentially"；一旦稀释，高亲和力抗体的浓度先被稀释到不再占优，体系里剩下的实际是低亲和力抗体（Crowther, 2009）。

由此得出的结论是："The dilution of any serum can affect its ability to discriminate between antigens"，其根源在于异质性抗体群的动力学，即各抗体分子的相对浓度与亲和力（Crowther, 2009）。Crowther 特别提示，"Such problems are important" 出现在用免疫分析、以不同抗血清对抗原做差异活性比较的场合（Crowther, 2009）。

## 免疫途径决定抗体谱，也决定检测策略

被动免疫（passive immunization）是直接注射中和抗体；主动免疫（active immunization）则是给予抗原、由机体产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）；因此必须考虑用哪种检测来评估疫苗接种效果，可选的有总抗体检测、isotype-specific assay，或检测抗原清除的检测。

口服或吸入免疫走的是另一条路径。此时免疫分析方法的设计者需要取舍："The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody"（Crowther, 2009）。也就是说，局部免疫后针对特定同种型（尤其是 IgA）的检测，可能比总抗体检测更能反映疫苗带来的保护。

## 这些理论前提在方法开发中的落点

把上述几条放在一起，可以看出几个边界。第一，由分子表面积推算的 Fab 结合位点数只是上限，真实表位数取决于整个表面是否都具有抗原性、以及分子能否达到最大结合。第二，亲和力（单一位点、由 K<sub>D</sub> 表征）与亲合力（所有位点的总结合强度，受 binding affinity、valency 和抗体—抗原结构排布三者影响）不是同一个量，不能互相替代。第三，血清类样品的亲合力会随稀释而改变，因为稀释改变的是异质性抗体群的相对组成，这会直接影响用不同抗血清比较抗原时的结论。第四，免疫途径与同种型构成决定了检测对象的选择——总抗体、isotype-specific 抗体，还是抗原清除，三者回答的不是同一个问题。

这些都属于方法设计阶段的前置判断，而非测定后的解释性说明；它们不解决具体的固相包被、封闭或信号放大问题。