---
draft: true
reviewNotes:
  - "正文过短: 2912/13096=22% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,718 字符（原文 16,470，比例 17%）超出 9,058～15,646 字符的区间"
title: "ELISA 检测的理论基础：抗原表位、抗体亲和力与亲合力"
date: 2026-12-31
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理了 ELISA 检测所依赖的几条理论前提：抗原的尺寸与表位结构、抗体亲和力与亲合力的区别，以及免疫应答如何产生不同类型的抗体。全篇按「抗原—抗体—结合强度—免疫方式与检测选择」的顺序组织，最后归拢这些参数的适用边界。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理了 ELISA 检测所依赖的几条理论前提：抗原的尺寸与表位结构、抗体亲和力与亲合力的区别，以及免疫应答如何产生不同类型的抗体。全篇按「抗原—抗体—结合强度—免疫方式与检测选择」的顺序组织，最后归拢这些参数的适用边界。

## 抗原尺寸与可结合位点数

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量。

这一估算有明确的前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”（Crowther, 2009, p. 127）——即整个表面都具有抗原性（这一点很少成立），且分子处于最大结合状态。在此前提下，这类计算可用于估算使某一抗原达到饱和所需的抗体量，或测定抗体附着量随可用表面变化的关系（Crowther, 2009, p. 127）。

## 表位、表位型与互补位

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。

epitype（表位型）指一组化学结构非常相似的抗体所识别的抗原区域，例如识别重叠或相互关联表位的 mAb：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”（Crowther, 2009, p. 128）。也就是说，它对应同一抗原位点附近、抗体特异性略有差异的那片区域。

## 亲和力与亲合力

亲和力（affinity）是单一表位与互补位之间的结合能，即抗原表位与抗体互补位在单个结合位点上的相互作用强度。该作用由非共价相互作用介导，包括氢键、静电作用、Van der Waals 力与疏水作用，并以平衡解离常数（K_D）定义。

亲合力（avidity）即 functional affinity，指抗体与抗原的总结合强度：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”（Crowther, 2009, p. 130）；也可视为血清中异质性抗体与各抗原位点之间所有亲和力的总和（Crowther, 2009, p. 137）。

亲合力受三个因素影响：1) the binding affinity，2) valency，3) 所涉及的抗体与抗原的结构排布。

## 血清稀释会改变亲合力的表现

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies”（Crowther, 2009, p. 137）。

典型的例子是：血清中同时含有少量针对某一复杂抗原的高亲和力抗体和大量低亲和力抗体。在血清未被大幅稀释的免疫测定条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度持续下降，最终体系中只剩下低亲和力抗体（Crowther, 2009, p. 137）。由于异质性抗体群体的相对浓度与各自亲和力始终在变化，任何血清的稀释都会影响其区分不同抗原的能力——在用免疫测定以不同抗血清比较抗原活性时，这一点尤为重要（Crowther, 2009, p. 137）。

## 免疫途径与抗体类型：检测方式的选择

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫是直接给予中和抗体；主动免疫则是给予抗原、由机体产生保护性抗体。

sc（皮下注射）或 im（肌内注射）的免疫方式可诱导产生多种抗体 isotype，因此必须考虑：评估疫苗接种效果时，采用总抗体检测、isotype-specific assay，还是检测抗原清除的检测。口服或吸入免疫则提出另一个问题：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”（Crowther, 2009, p. 140）。

## 这些理论参数的适用边界

上述几项参数都带有前提条件，不能直接无条件套用：用表面积除以 20 得到的位点数只是上限，因为它假设整个表面都具有抗原性且结合达到最大，而这一假设很少成立（Crowther, 2009, p. 127）；血清的亲合力并非固定属性，会随稀释改变其组成而漂移（Crowther, 2009, p. 137）；抗体类型的选择则取决于免疫途径与所要评价的问题，是总抗体、isotype-specific 抗体还是抗原清除（Crowther, 2009, p. 140）。在把这些参数用于 ELISA 设计或结果解释之前，需要先确认它们各自的前提是否满足。