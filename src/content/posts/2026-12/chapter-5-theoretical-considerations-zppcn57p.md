---
draft: true
reviewNotes:
  - "正文过短: 3427/13045=26% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,912 字符（原文 16,405，比例 24%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答"
date: 2026-12-26
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记围绕 ELISA 的底层理论展开，先讨论抗原的物理尺寸如何决定可供抗体结合的位点数量，再梳理 epitope、epitype、paratope 与 affinity／avidity 等关键概念的界定，最后回到抗体的产生过程，说明免疫途径与抗体 isotype 如何影响检测"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记围绕 ELISA 的底层理论展开，先讨论抗原的物理尺寸如何决定可供抗体结合的位点数量，再梳理 epitope、epitype、paratope 与 affinity／avidity 等关键概念的界定，最后回到抗体的产生过程，说明免疫途径与抗体 isotype 如何影响检测方案的选择。

## 抗原分子大小对可结合位点数的限制

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量。

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（Crowther, 2009）

也就是说，这样的计算基于两个前提：整个表面具有抗原性（这很少是真实的），以及分子以最大方式结合。

这一估算的用途，Crowther 的表述是：用于 "calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface"（Crowther, 2009）。

## 表位相关概念的界定

**epitope** 即 antigenic site；**paratope** 是抗体上结合抗原表位的部分。介于两者之间的概念还有 **epitype**：

> "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site"（Crowther, 2009）

即表位型是抗原上的一个区域，由一组化学结构非常相似的抗体识别（例如定义重叠或相互关联表位的 mAbs）；它也可以看作识别同一抗原位点、但特异性略有差异的抗体所覆盖的区域。

## affinity 与 avidity：从单一结合位点到总体结合能

**affinity（binding affinity）** 指单个 epitope 与 paratope 之间的结合能，是 singular binding site 上的相互作用强度；它由非共价作用介导，包括氢键、静电作用、van der Waals 力和疏水相互作用，并以解离常数（K<sub>D</sub>）定义。

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009）

**avidity** 又称 functional affinity，衡量抗体在全部结合位点上的总体结合强度：

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites"（Crowther, 2009）

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)"（Crowther, 2009）

其影响因素有三个：结合亲和力（binding affinity）、价数（valency），以及抗体与抗原的结构排布。

需要注意稀释带来的影响：

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies"（Crowther, 2009）

> "As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules)."（Crowther, 2009）

因此，用不同抗血清比较抗原的差异活性时，血清稀释度本身就会改变其分辨抗原的能力。

## 抗体产生与免疫途径对检测设计的影响

应对抗原刺激，机体产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

（Crowther, 2009）

在免疫方式上，passive immunization 是直接给予中和抗体，active immunization 则是给予抗原以产生保护性抗体。疫苗注射常用 sc（皮下注射）或 im（肌内注射），这类途径可诱导产生多种抗体 isotype；评估疫苗接种效果时，必须考虑是使用总抗体检测、isotype-specific assay，还是检测抗原清除。

对于口服或吸入免疫，问题的选择更明确：

> "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody"（Crowther, 2009, p. 140）

## 小结

这篇笔记提供的是 ELISA 建立的几个前置判断：抗原尺寸只给出可结合位点数的上限，真实表位数量取决于表面抗原性与实际结合状态；亲和力描述单一位点的结合能，亲合力则是异质抗体群体对多个表位的总体结合能，且会随稀释而改变；抗体应答产生的 isotype 组成又取决于免疫途径，从而决定用总抗体还是 isotype-specific 检测。这几项判断共同界定了后续滴度确定与试剂选择的理论边界。