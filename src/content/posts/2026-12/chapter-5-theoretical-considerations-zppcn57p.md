---
draft: true
reviewNotes:
  - "正文过短: 3229/13045=25% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,049 字符（原文 16,405，比例 19%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与亲合力，以及免疫后抗体的产生"
date: 2026-12-12
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的建立与结果判读依赖一组比操作步骤更底层的前提：抗原表面究竟能提供多少个可被抗体识别的位点，抗体与抗原之间的结合强度如何被定义和度量，以及免疫后产生的抗体在类型构成上意味着什么。本文按抗原性考量、表位相关概念、亲和力与亲合力的区分及其在稀释中的变化、抗体产生与检测策略"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的建立与结果判读依赖一组比操作步骤更底层的前提：抗原表面究竟能提供多少个可被抗体识别的位点，抗体与抗原之间的结合强度如何被定义和度量，以及免疫后产生的抗体在类型构成上意味着什么。本文按抗原性考量、表位相关概念、亲和力与亲合力的区分及其在稀释中的变化、抗体产生与检测策略选择这几条线索整理。

## 抗原性考量：分子大小决定可结合位点数的上限

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这一估算有明确的前提限制：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”（Crowther, 2009）。即该计算假定整个表面都具有抗原性（实际上很少成立），且分子达到最大结合。

在应用层面，这类计算可用于估算使任一（抗原）试剂饱和所需的抗体量，或测定抗体结合量随可用表面变化的函数（Crowther, 2009）。

## 表位、表位型与互补位：三个容易混用的名词

- **epitope**：抗原位点（antigenic site）。
- **Epitype**：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”（Crowther, 2009）。即表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAb，它们定义重叠或相互关联的表位）识别；表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单一结合位点强度与整体结合强度

### affinity（binding affinity）

亲和力有三层表述：其一，单个 epitope 与 paratope 之间的能量；其二，抗原表位与抗体 paratope 在**单一结合位点**上的相互作用强度；其三，亲和力由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡解离常数（K_D）定义。

### avidity（functional affinity）

亲合力指与抗原的总结合能。“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”（Crowther, 2009）；它是抗体在每个结合位点上总结合强度的度量，也称功能亲和力（functional affinity）。

其影响因素有三个：1）binding affinity，2）valency，3）所涉及抗体与抗原的结构排布。

## 稀释会改变血清的表观亲合力

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies”（Crowther, 2009）。

一个典型情形是血清中同时存在**少量高亲和力抗体**与**大量低亲和力抗体**。在血清不被大幅稀释的免疫分析条件下，高、低亲和力抗体竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度会被降低，直至只剩低亲和力抗体。当操作者用免疫分析、以不同抗血清对抗原的差异活性来比较抗原时，这类问题很重要：任何血清的稀释都会影响其区分抗原的能力，原因在于异质抗体群体的动力学，即各个抗体分子的相对浓度与亲和力（Crowther, 2009）。

## 抗体的产生：多克隆背景、isotype 与免疫途径

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型的产生时间顺序见下图：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\
(Crowther, 2009)

### 被动免疫与主动免疫

passive immunization：直接打中和抗体；active immunization：服用抗原，产生保护性抗体。

### 免疫途径对检测策略的影响

疫苗注射方式为 sc（皮下注射）或 im（肌内注射）；这种方式可以诱导产生多种抗体类型（isotype），因此必须考虑是使用总抗体检测、isotype-specific assay，还是检测抗原清除，来评估疫苗接种效果。

口服或吸入免疫则引出另一个判断：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”（Crowther, 2009, p. 140）。即检测 isotype（尤其是 IgA）特异性抗体，是否比检测总抗体更能反映疫苗接种带来的收益。

## 小结

上述几组概念构成了 ELISA 设计与解释的边界条件：以球形表面积除以 20nm^2 得到的 Fab 结合位点数只是上限，因为它同时假定整个表面具有抗原性且结合达到饱和，而这两点在真实抗原上均难成立；affinity 描述单一结合位点的强度并由 K_D 定义，avidity 则是多个位点、多个抗体群体亲和力的总和，受 binding affinity、valency 与结构排布三者影响。由此带来的实践后果是，血清的 avidity 会随稀释而改变——稀释本身就在改变抗体群体的组成，因而以不同稀释度的抗血清比较抗原时需要格外谨慎。在免疫学一侧，抗原刺激产生的是多克隆、非单一 isotype 的抗体应答，注射途径与免疫方式决定了 isotype 构成，也就决定了应当选择总抗体检测、isotype-specific 检测还是抗原清除作为评价指标。