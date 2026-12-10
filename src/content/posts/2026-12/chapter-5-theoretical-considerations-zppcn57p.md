---
draft: true
reviewNotes:
  - "正文过短: 3474/13045=27% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,395 字符（原文 16,405，比例 21%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力/亲合力与免疫应答"
date: 2026-12-10
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理 ELISA 理论基础的几个层面，包括抗原尺寸与可结合位点数量的估算、epitope / epitype / paratope 的定义边界、affinity 与 avidity 的区别，以及免疫应答本身如何决定抗体类型与检测形式的选择。论述主要依据 Crowther（"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理 ELISA 理论基础的几个层面，包括抗原尺寸与可结合位点数量的估算、epitope / epitype / paratope 的定义边界、affinity 与 avidity 的区别，以及免疫应答本身如何决定抗体类型与检测形式的选择。论述主要依据 Crowther（2009）第 5 章。

## 抗原大小如何决定可结合位点的上限

分子越大，复杂性越高。一个 Fab 的结合面积约为 20nm^2，大致相当于一个 epitope 的表面积；由此可通过计算分子的球形表面积，再把表面积除以 20，获得 Fab 结合位点的最大数量。

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（Crowther, 2009, p. 127）

也就是说，该估算隐含两个前提：整个表面都具有抗原性（实际很少成立），且分子达到最大结合。正因为它是上限而非实测值，其用途主要在于反向推算：

> "calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface"（Crowther, 2009, p. 127）

## 表位相关的三个定义：epitope、epitype、paratope

**epitope**（抗原决定簇）即 antigenic site。

**epitype** 指抗原上由一组密切相关抗体所界定的区域，这组抗体识别非常相似的化学结构（例如定义重叠或相互关联表位的 mAb），可视为同一抗原位点上反应抗体特异性略有差异的区域。

> "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site"（Crowther, 2009, p. 128）

**paratope** 则是抗体上结合抗原表位的部分。

## 亲和力（affinity）与亲合力（avidity）不是同一件事

### affinity：单一位点上的结合能

affinity 是单个 epitope 与 paratope 之间的结合能，即抗原表位与抗体互补位在**单一位点**上的相互作用强度。

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009, p. 136）

这种结合由非共价相互作用介导，包括氢键、静电键、范德华力和疏水相互作用，并以平衡解离常数（K<sub>D</sub>）来定义。

### avidity：整体结合强度，也称功能性亲和力

avidity 是与抗原的总结合能，即抗体在每个结合位点上结合强度的总量度，又称 functional affinity。

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites"（Crowther, 2009, p. 130）

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)"（Crowther, 2009, p. 137）

影响 avidity 的因素有三个：结合亲和力（binding affinity）、效价（valency），以及抗体与抗原的结构排布。

## 稀释会改变血清的表观亲合力

血清的 avidity 会随稀释而变化，原因是稀释可能把某些抗体群体稀释掉。

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies"（Crowther, 2009, p. 137）

典型情形是：血清中同时存在**少量高亲和力抗体**与**大量低亲和力抗体**。在稀释程度不大的免疫分析条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；继续稀释后，高亲和力抗体的浓度不断下降，最终只剩低亲和力抗体。

这一现象在使用免疫分析比较不同抗血清与抗原的差异活性时尤其重要：任何血清的稀释都可能影响其区分抗原的能力，这取决于异质性抗体群体的动态，即各抗体分子的相对浓度与亲和力。

## 免疫应答产生的抗体类型与检测形式的选择

动物受抗原刺激后产生的是多克隆抗体，且抗体类型并不限于 IgG，各抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）指直接注射中和抗体；主动免疫（active immunization）则是给予抗原，使机体产生保护性抗体。

疫苗经 sc（皮下）或 im（肌内）注射，可诱导产生多种抗体类型（isotype）。因此在评估疫苗接种效果时，必须先考虑采用总抗体检测、isotype-specific assay，还是检测抗原清除的 assay。

口服或吸入免疫则把问题引向黏膜抗体，尤其是 IgA：

> "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody"（Crowther, 2009, p. 140）

## 小结

上述概念构成一条相互制约的链条：由抗原尺寸推算出的结合位点数只是理论上限，其两个前提（全表面具抗原性、最大结合）在实际中很少同时成立；affinity 描述单一位点，avidity 描述异质性抗体群体与多个抗原位点的整体结合，两者不能互换；而 avidity 会随稀释改变，使血清浓度本身成为影响结果的因素；免疫途径与佐剂决定了出现的 isotype，进而决定检测应当测总抗体还是特定 isotype。本笔记只做概念层面的梳理，未涉及具体实验参数；落到某个实际检测体系时，这些概念仍需结合该体系自身的滴定与验证来判断。

## 依据与出处

（减法模式下无新增内容，故不列出处。）