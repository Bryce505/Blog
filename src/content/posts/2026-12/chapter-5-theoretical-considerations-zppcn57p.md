---
draft: true
reviewNotes:
  - "正文过短: 2573/13096=20% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,846 字符（原文 16,470，比例 17%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答"
date: 2026-12-01
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的检测性能并不是由试剂盒参数单方面决定的，它首先取决于抗原本身能被多少抗体识别、抗体与抗原之间的结合能有多强，以及所用抗血清的组成是否均一。这篇笔记按「抗原—抗体—免疫应答」三层梳理这些理论前提，并指出稀释、免疫途径等操作变量如何反过来改变检测结果。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的检测性能并不是由试剂盒参数单方面决定的，它首先取决于抗原本身能被多少抗体识别、抗体与抗原之间的结合能有多强，以及所用抗血清的组成是否均一。这篇笔记按「抗原—抗体—免疫应答」三层梳理这些理论前提，并指出稀释、免疫途径等操作变量如何反过来改变检测结果。

## 抗原的尺寸与可及表位数

分子越大，其复杂性也就越高；Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；这种计算的前提是“整个表面具有抗原性（很少是真实的）和分子最大结合”（Crowther, 2009）。

也就是说，这样算出的只是一个上限。实际可及的表位数通常远低于几何估算值，因为分子表面并非处处都具有抗原性，抗体之间还存在空间位阻。

这一估算的实用价值在于：可以据此 calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface（Crowther, 2009）。前者用于确定包被或饱和所需的抗体用量，后者用于把结合量换算成表面覆盖度。

## 表位、表位型与互补位

三个术语常被混用，但指的不是同一件事：

- **epitope**：即 antigenic site，抗原上被抗体识别的位点；
- **epitype**：表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAbs，它们定义重叠或相互关联的表位）识别。表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域（Crowther, 2009）；
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单点结合能与总体结合强度

### affinity

亲和力有三个等价表述：单一 epitope 与 paratope 之间的能量；在**单个结合位点**上抗原表位与抗体互补位之间的相互作用强度；由氢键、静电作用、范德华力和疏水作用等**非共价**相互作用介导，并以平衡**解离常数（K<sub>D</sub>）**来定义。

"The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009）

### avidity

亲合力又称 functional affinity，指与抗原的总体结合能：

"The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites."（Crowther, 2009）

"Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)."（Crowther, 2009）

它由三个因素决定：1）结合亲和力；2）价数（valency）；3）抗体与抗原的结构排布。

## 抗原刺激下产生的是多克隆抗体

免疫刺激后产生的是多克隆抗体，且抗体类型并不仅限于 IgG。不同抗体类型出现的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

(Crowther, 2009)

这意味着以「抗体」为被测量的检测，实际测到的是一个随时间变化、组成并不均一的混合物。

## 稀释会改变血清的表观亲合力

"It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies."（Crowther, 2009）

典型情形是：血清中高亲和力抗体含量低、低亲和力抗体含量高。在稀释不大的免疫分析条件下，两者竞争抗原位点，高亲和力抗体优先反应；随着稀释进行，高亲和力抗体浓度不断下降，直至体系中只剩低亲和力抗体。

这一效应在用免疫分析比较不同抗血清对不同抗原的差异性活性时尤为关键。"The dilution of any serum can affect its ability to discriminate between antigens"——因为异质性抗体群体的动力学（各抗体分子的相对浓度与亲和力）会随稀释而改变（Crowther, 2009）。

## 免疫途径决定应当选什么检测策略

- **被动免疫（passive immunization）**：直接给予中和抗体；
- **主动免疫（active immunization）**：给予抗原，由机体产生保护性抗体。

疫苗经 sc（皮下）或 im（肌内）注射，可诱导产生多种抗体类型（isotype）。因此评估疫苗接种效果时，必须先决定是采用总抗体检测、isotype-specific assay，还是检测抗原清除。

口服或吸入免疫则引出另一个问题："The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody."（Crowther, 2009, p. 140）

## 小结

抗原尺寸给出可及表位数的上限而非实测值；affinity 描述单个位点的结合能并可以 K<sub>D</sub> 表征，avidity 则是异质抗体群体对多个表位结合能的总和，受亲和力、价数与结构排布三者共同支配。由此衍生出两个在方法设计中必须交代的前提：一是多克隆血清的组成随时间与免疫途径而变，二是稀释本身就会改变血清的表观亲合力与抗原区分能力。这两点若不控制，跨样品、跨稀释度的比较就失去了共同的基准。