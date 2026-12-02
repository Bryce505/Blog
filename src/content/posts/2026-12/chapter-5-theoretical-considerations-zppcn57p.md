---
draft: true
reviewNotes:
  - "正文过短: 3178/13096=24% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,444 字符（原文 16,470，比例 21%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与 avidity"
date: 2026-12-02
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理 ELISA 赖以成立的几组基础概念：抗原一侧的分子大小与表位，抗体一侧的亲和力（affinity）与亲合力（avidity），以及血清稀释和免疫方式如何改变这两者。按「抗原—抗体—结合强度—检测策略」的顺序展开，把这些概念在方法设计上的边界归拢到末尾。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理 ELISA 赖以成立的几组基础概念：抗原一侧的分子大小与表位，抗体一侧的亲和力（affinity）与亲合力（avidity），以及血清稀释和免疫方式如何改变这两者。按「抗原—抗体—结合强度—检测策略」的顺序展开，把这些概念在方法设计上的边界归拢到末尾。

## 抗原性：分子大小决定可结合位点的上限

分子越大，其复杂性也就越高。

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（Crowther, 2009, p. 127）

也就是说，这样的计算基于两个前提：整个表面具有抗原性（很少是真实的），以及分子达到最大结合。

这一模型的实际用途有两个方向：计算饱和任意一种试剂所需的抗体量，或者测定抗体结合水平随可用表面积的变化。

> "calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface"（Crowther, 2009, p. 127）

## 表位、表位型与抗体结合位点

**epitope**：即 antigenic site。

**epitype**：抗原上被一组化学结构识别高度相似的抗体（例如彼此定义重叠或相互关联表位的 mAb）所识别的一个区域。

> "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site"（Crowther, 2009, p. 128）

即：表位型可视为识别与同一抗原位点反应的、特异性略有差别的抗体的一片区域。

**paratope**：抗体上结合抗原表位的部分。

## affinity：单个结合位点的结合强度

affinity 指单个 epitope 与 paratope 之间的结合能，即抗原表位与抗体 paratope 在单一结合位点上相互作用的强度。

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009, p. 136）

亲和力由非共价相互作用介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡解离常数（K_D）定义。

## avidity：整体结合强度与三个影响因素

avidity 又称 functional affinity，指与一个抗原的总结合能，是抗体在每一个结合位点上总结合强度的量度。

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites"（Crowther, 2009, p. 130）

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)"（Crowther, 2009, p. 137）

影响 avidity 的因素有三个：结合亲和力（binding affinity）、价数（valency），以及所讨论的抗体与抗原的结构排布。

## 稀释会改变血清的 avidity

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies"（Crowther, 2009, p. 137）

原因在于血清抗体群的异质性。设血清中同时存在少量对某一复杂抗原高亲和力的抗体和大量低亲和力抗体：在稀释不大的免疫分析条件下，高、低亲和力抗体会竞争抗原位点，高亲和力抗体优先反应；继续稀释时，高亲和力抗体的浓度不断下降，直至体系中只剩低亲和力抗体。

当操作者用免疫分析比较不同抗血清对同一抗原的差异活性时，这一问题尤其需要注意：任何血清的稀释都会影响其鉴别抗原的能力，取决于异质抗体群的动力学，即各个抗体分子的相对浓度与亲和力。

## 抗体的产生方式与检测策略的选择

机体应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）是直接注射中和抗体；主动免疫（active immunization）是接种抗原，由机体自身产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）；因此必须考虑评估疫苗接种效果时究竟采用总抗体检测、isotype-specific assay，还是检测抗原清除。

口服或吸入免疫则带来另一种选择：

> "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody"（Crowther, 2009, p. 140）

即：免疫分析工作者必须判断，同型抗体（尤其是 IgA）的检测是否比总抗体检测更能深入反映疫苗接种的获益。

## 收尾

这几组概念的适用边界可以归纳为三点。第一，用表面积除以 20nm^2 估算 Fab 结合位点数，只是上限估计，其成立依赖「整个表面都具有抗原性」和「分子最大结合」两个很少同时满足的前提。第二，affinity 描述单一结合位点，avidity 描述血清这一异质抗体群对抗原的整体结合，两者不可互相替代；avidity 受亲和力、价数与结构排布共同影响。第三，稀释本身就是一个变量——它会筛掉高亲和力抗体群体，从而改变血清鉴别抗原的能力，因此在比较不同抗血清时必须固定并交代稀释条件。

尚未解决的问题同样清楚：表位型（epitype）的划分依赖于所用抗体组的相似程度，并非抗原的固有属性；而在疫苗效果评价中，选择总抗体、isotype-specific 抗体还是抗原清除作为终点，仍需逐个体系判断，没有通用的取舍规则。