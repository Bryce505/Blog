---
draft: true
reviewNotes:
  - "正文过短: 3899/13096=30% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,800 字符（原文 16,470，比例 23%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与亲合力"
date: 2026-12-16
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理 ELISA 检测赖以成立的上游理论：抗原分子大小与表位数量上限、epitope／epitype／paratope 的定义、affinity 与 avidity 的区分，以及免疫应答产生的抗体类型如何反过来决定检测方案的选择。按「抗原—抗体—免疫应答」的顺序组织，涉及"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理 ELISA 检测赖以成立的上游理论：抗原分子大小与表位数量上限、epitope／epitype／paratope 的定义、affinity 与 avidity 的区分，以及免疫应答产生的抗体类型如何反过来决定检测方案的选择。按「抗原—抗体—免疫应答」的顺序组织，涉及的判断均引自 Crowther (2009) 的相关章节。

## 抗原分子大小如何限定 Fab 结合位点的数量

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

需要注意这个估算的前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。即整个表面都具有抗原性（很少是真实的）且分子达到最大结合，两条假设在真实抗原上通常都不成立，因此它给出的是位点数上限而非实际表位计数。

这一定位决定了它的用途有限但明确：用于估算饱和给定抗原所需的抗体量，或测定抗体结合水平随可用表面的变化（Crowther, 2009）。

## 表位、表位型与互补位：几个容易混淆的定义

**epitope**：antigenic site。

**epitype**：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。即表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAbs，它们定义重叠或相互关联的表位）识别，可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

**paratope**：抗体上结合抗原表位的部分。

## 亲和力：单个表位与互补位之间的结合强度

亲和力（affinity, binding affinity）指单个表位与互补位之间的结合能——“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)——它是抗原表位与抗体互补位在**单个结合位点**上相互作用的强度。

其作用力为非共价相互作用，包括氢键、静电作用、范德华力与疏水相互作用，并以平衡解离常数（K<sub>D</sub>）来定义。

## 亲合力：多价结合整体表现出的功能亲和力

亲合力（avidity）又称 functional affinity，是抗体在每个结合位点上总结合强度的量度，描述的是与抗原的整体结合能。对多克隆血清而言，它反映的是群体层面的平均行为：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)；“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)。

其三个影响因素为：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question。

## 血清稀释会改变亲合力，也会改变抗原区分能力

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。

原因在于血清中抗体的异质性：同一份血清中可能同时含有**少量高亲和力抗体**和**大量低亲和力抗体**。在不作大幅稀释的条件下，两类抗体会竞争抗原位点，高亲和力抗体优先反应；稀释后高亲和力抗体的浓度被逐步降低，最终只剩下低亲和力抗体在反应。这一效应在用免疫测定比较不同抗血清对 antigens 的差异活性时尤为重要——任何血清的稀释都可能影响其区分抗原的能力，取决于异质性抗体群体中各个抗体分子的相对浓度与亲和力之间的动态关系（Crowther, 2009）。

## 免疫应答产生的抗体类型及其对检测方案的影响

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

(Crowther, 2009)

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）是给予抗原、由机体产生保护性抗体。

疫苗的注射方式为 sc（皮下）或 im（肌内），这类途径可诱导产生多种抗体类型（isotype）；因此评估疫苗接种效果时必须考虑：是用总抗体检测、isotype-specific assay，还是检测抗原清除。对于口服或吸入免疫，问题会更具体：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。

## 结论与适用边界

这几部分理论是一条连续的链条：抗原的物理尺寸给出表位数量的上限，表位定义决定抗体识别界面的描述粒度，affinity 描述单位点的结合能而 avidity 描述多价与多克隆背景下的整体结合强度，抗体类型及其产生途径则决定检测端应当测什么。

两条边界值得在使用时记住：由表面积推算 Fab 结合位点数依赖两个很少成立的假设，只能作为上限估计；血清的亲合力并非固定属性，稀释会改变异质性抗体群体的相对组成，从而影响抗原之间的区分能力。至于酶反应动力学与浓度—反应关系，属于本笔记范围之外的环节。

## 依据与出处

1. 文献：Crowther, 2009（Chapter 5 Theoretical Considerations，引子笔记引用的 Zotero 条目 `3DHUR9B8`）—— 引用要点：Fab 结合位点数的表面计算基于整个表面均有抗原性且分子最大结合这两条很少成立的假设；计算可用于估算饱和抗原所需抗体量或抗体结合随可用表面的变化
2. 文献：Crowther, 2009（同上）—— 引用要点：epitype 是由一组结构相近的抗体所识别的抗原区域，反映同一抗原位点上抗体特异性的细微差异
3. 文献：Crowther, 2009（同上）—— 引用要点：抗体分子与抗原决定簇之间的结合能称为 affinity；avidity 是抗体群体对不同抗原位点各个亲和力的总和/平均结合能
4. 文献：Crowther, 2009（同上）—— 引用要点：血清的 avidity 会随稀释改变，因为稀释可能去除某些抗体群体，稀释可影响血清区分抗原的能力
5. 文献：Crowther, 2009（同上, p. 140）—— 引用要点：免疫测定工作者须决定 isotype-specific 抗体（尤其是 IgA）检测是否比总抗体检测更能揭示疫苗接种的收益