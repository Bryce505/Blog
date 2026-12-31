---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 4061/13045=31% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,603 字符（原文 16,405，比例 28%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与 avidity 的辨析"
date: 2026-12-31
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文整理 ELISA 理论层面的几组核心概念：抗原分子的尺寸如何限定可结合的位点数目，epitope、epitype、paratope 与 affinity、avidity 各自指什么，以及免疫应答的异质性为什么会反过来影响检测设计。内容按「抗原—抗体—检测策略」的顺序组织，指向"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文整理 ELISA 理论层面的几组核心概念：抗原分子的尺寸如何限定可结合的位点数目，epitope、epitype、paratope 与 affinity、avidity 各自指什么，以及免疫应答的异质性为什么会反过来影响检测设计。内容按「抗原—抗体—检测策略」的顺序组织，指向的是同一件事：把免疫学上的结合强度概念，换算成免疫分析中可操作的判断。

## 抗原分子的大小如何限定可结合的 Fab 数目

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；据此可以通过计算分子的球形表面积，再把表面积除以 20，获得 Fab 结合位点的最大数量。

> [!note] 估算的前提
> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009, p. 127)。也就是说，这一估算默认整个表面都具有抗原性（这种情况很少为真）且分子以最大数量结合。

因此它的用途并不在于预测真实结合数，而在于反向的推算：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009, p. 127)。即用该上限值来估算饱和某一试剂所需的抗体量，或测量抗体结合量随可及表面积的变化。

## 表位、表位型与 paratope 的界定

三个术语指向同一结合界面的不同侧面：

- **epitope**：antigenic site，即抗原上被抗体识别的位点。
- **paratope**：抗体上结合抗原表位的部分。
- **epitype**：并非单一表位，而是一组化学结构非常相近的抗体（例如识别重叠或相互关联表位的 mAb）所界定的抗原区域；“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009, p. 128)。换言之，它描述的是针对同一抗原位点、特异性上略有差别的抗体群体。

## affinity 与 avidity：单价结合能与总结合强度

**affinity（binding affinity）** 描写单一结合位点上的作用强度：

1. 是单个 epitope 与 paratope 之间的能量；
2. 指抗原表位与抗体 paratope 在 singular binding site 上的相互作用强度；
3. 由非共价相互作用介导，包括氢键、静电作用、Van der Waals 力和疏水相互作用，并由平衡解离常数（K_D）定义。

**avidity（functional affinity）** 则是抗体整体的结合强度：

1. 是与抗原的总结合能；
2. 抗体各结合位点总结合强度的度量，亦称 functional affinity；
3. 受三个因素影响：binding affinity、valency，以及抗体与抗原在给定情形下的结构排布。

两者的区别可以直接从原文的定义看出。关于 affinity：“The binding energy between an antibody molecule and an antigen determinant is termed affinity” (Crowther, 2009, p. 136)。关于 avidity，一方面“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009, p. 130)；另一方面，“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009, p. 137)。

## 免疫应答产生的是多克隆、异质的抗体混合物

抗原刺激后机体产生的是多克隆抗体，抗体类型并不仅限于 IgG。各类抗体类型产生的时间顺序见下图 (Crowther, 2009, p. 135)。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

这一点在解读血清学数据时尤其重要：血清中的 avidity 是诸多异质抗体与不同表位亲和力的总和，而不是某一个亲和力常数的读数。

## 稀释会改变血清的 avidity

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009, p. 137)。

其机制在于高、低亲和力抗体群体之间的相对浓度差：“As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies” (Crowther, 2009, p. 137)。

由此引出的实际结论是：“Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules)” (Crowther, 2009, p. 137)。

## 免疫途径与检测策略的选择

免疫方式分为两类：passive immunization，即直接给予中和抗体；active immunization，即给予抗原以诱导产生保护性抗体。疫苗注射方式为 sc-皮下注射或 im-肌内注射；这种方式可以诱导产生多种抗体类型（isotype），因此必须考虑是否使用总抗体检测、isotype-specific assay 或检测抗原清除的检测来评估疫苗接种效果。

在口服或吸入免疫的情形下，检测策略的选择变得更为具体：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。

## 小结与适用边界

归结起来，这批概念的用途在于划清三条界线。其一是**几何上限与实际结合**的界线：以球形表面积除以 20nm^2 得到的只是 Fab 结合位点数的最大估计，它成立的前提（整个表面具有抗原性、分子结合达到最大）很少同时满足，因此更适合用于推算饱和用量或结合量随表面积的变化。其二是**单价与总体**的界线：affinity 描述单个 epitope 与 paratope 之间的非共价作用，由 K_D 定义；avidity 描述多个结合位点、多种抗体的总效应，取决于 binding affinity、valency 以及抗体与抗原的结构排布。其三是**操作变量与测量结果**的界线：血清 avidity 随稀释而改变，稀释会削弱血清区分不同抗原的能力，因此在以不同抗血清比较抗原活性时，稀释方案本身就是变量。检测设计层面尚待逐案决定的问题，是总抗体检测、isotype-specific 检测（如 IgA）或抗原清除检测三者的取舍；这取决于免疫途径与所要评估的终点。