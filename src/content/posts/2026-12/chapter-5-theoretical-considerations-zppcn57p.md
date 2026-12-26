---
draft: true
reviewNotes:
  - "正文过短: 2848/13096=22% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,603 字符（原文 16,470，比例 16%）超出 9,058～15,646 字符的区间"
title: "ELISA 检测的理论基础：抗原特性、抗体亲和力与免疫应答"
date: 2026-12-26
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的很多设计判断——包被多少抗体、用什么稀释度、测总抗体还是特定 isotype——都建立在对抗原与抗体相互作用的基本认识上。本文梳理抗原尺寸与可结合位点数、表位相关定义、亲和力与亲合力的区别，以及免疫应答产生的抗体类型这几个环节，并指出它们各自的前提条件与适用边界。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的很多设计判断——包被多少抗体、用什么稀释度、测总抗体还是特定 isotype——都建立在对抗原与抗体相互作用的基本认识上。本文梳理抗原尺寸与可结合位点数、表位相关定义、亲和力与亲合力的区别，以及免疫应答产生的抗体类型这几个环节，并指出它们各自的前提条件与适用边界。

## 抗原尺寸如何决定可结合位点数

分子越大，其复杂性也就越高。

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把这个表面积除以 20，就可以获得 Fab 结合位点的最大数量。但这一算法有明确前提：

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”

也就是说，该计算假设整个表面都具有抗原性（这很少成立），且分子达到最大结合（Crowther, 2009）。因此得到的只是一个上限估计，而不是实测值。

在实际应用上，这一估算可用于计算使某一免疫原饱和所需的抗体量，或测定抗体结合水平随可用表面变化的关系（Crowther, 2009）。

## 表位、表位型与互补位

**epitope**（表位）即 antigenic site；**paratope**（互补位）指抗体上结合抗原表位的部分。

**epitype**（表位型）则是另一个层次的概念：

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”

即表位型是抗原上的一个区域，由一组化学结构识别非常相似的密切相关的抗体（例如定义重叠或相互关联表位的 mAb）所界定；它可以视为同一抗原位点上、抗体特异性略有差异的区域（Crowther, 2009）。

## 亲和力与亲合力：单点结合能与总体结合强度

### 亲和力（affinity）

亲和力是单一 epitope 与 paratope 之间的结合能，指在**单个结合位点**上抗原表位与抗体互补位之间相互作用的强度，也就是抗体分子与抗原决定簇之间的结合能（Crowther, 2009）。

亲和力由**非共价作用**介导，包括氢键、静电作用、范德华力和疏水相互作用，并以平衡解离常数（K_D）来定义。

### 亲合力（avidity）

亲合力又称 functional affinity，是与抗原的总体结合能，即抗体在每个结合位点上总结合强度的量度。它可以视为血清中异质性抗体与各种抗原位点（表位）之间所有不同亲和力的总和（Crowther, 2009）；更一般地说：

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”

亲合力受三个因素影响：结合亲和力、价数（valency），以及抗体与抗原的结构排布。

### 稀释会改变血清的表观亲合力

血清的亲合力在稀释时可能发生变化，因为稀释会去除某些抗体群体（Crowther, 2009）。典型情形是：血清中同时存在少量对某一复杂抗原的高亲和力抗体和大量低亲和力抗体；在稀释不大的条件下两者竞争抗原位点，高亲和力抗体优先反应；一旦稀释使高亲和力抗体浓度下降，剩下的就只有低亲和力抗体。当操作者用免疫测定比较不同抗血清对抗原的差异活性时，这一问题尤其需要重视——任何血清的稀释都可能影响其区分抗原的能力，原因在于异质性抗体群体的动力学（各抗体分子的相对浓度与亲和力）（Crowther, 2009）。

## 抗体类型与免疫途径对检测形式的要求

抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图（Crowther, 2009）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫是直接注射中和抗体；主动免疫则是给予抗原，由机体产生保护性抗体。

vaccine 的注射方式为 sc（皮下注射）或 im（肌内注射），这类方式可以诱导产生多种抗体类型（isotype），因此必须考虑是用总抗体检测、isotype-specific assay，还是用检测抗原清除的方法来评估疫苗接种效果。口服或吸入免疫时同样面临这一选择：免疫分析法开发人员需要判断，检测 isotype-specific 抗体（尤其是 IgA）是否比检测总抗体更能深入了解疫苗接种的获益（Crowther, 2009, p. 140）。

## 小结：这些概念给 ELISA 设计划定的边界

抗原可结合位点数的计算建立在“整个表面都具有抗原性”与“达到最大结合”两个假设之上，因而只能作为上限估计；亲合力不能等同于单点亲和力，并且血清稀释会改变异质性抗体群的相对组成，用不同稀释度的抗血清比较抗原时必须考虑这一点；免疫途径会诱导多种 isotype，检测形式（总抗体、isotype-specific 或抗原清除）需要据此选择。这些都是方法设计的前提条件，而不是可以照搬的常数——它们决定了一次 ELISA 的结果在什么意义上成立，也决定了不同稀释度、不同抗血清之间的数据能否相互比较。