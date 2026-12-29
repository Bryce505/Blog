---
draft: true
reviewNotes:
  - "正文过短: 4074/13096=31% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,064 字符（原文 16,470，比例 25%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与免疫应答对检测设计的影响"
date: 2026-12-29
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文梳理 ELISA 检测所依赖的几条理论前提：抗原分子大小与可及表位数量之间的关系、表位相关概念的界定、亲和力（affinity）与亲合力（avidity）的区分，以及免疫途径和血清稀释如何改变抗体的结合行为。这些内容构成后续讨论具体 ELISA 方法学与结果解释的基础。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文梳理 ELISA 检测所依赖的几条理论前提：抗原分子大小与可及表位数量之间的关系、表位相关概念的界定、亲和力（affinity）与亲合力（avidity）的区分，以及免疫途径和血清稀释如何改变抗体的结合行为。这些内容构成后续讨论具体 ELISA 方法学与结果解释的基础。

## 抗原分子大小与可结合表位数量的估算

分子越大，其复杂性与可形成的抗原结构也就越高。Fab 与抗原的结合面积约为 20 nm²，大体相当于一个 epitope 的表面积；据此，通过计算分子的球形表面积并除以 20，可以得到该分子上 Fab 结合位点最大数量的估算值。

> Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally

也就是说，这种计算建立在两个假设之上：整个表面都具有抗原性（这很少是真实情况），并且分子已达到最大结合。

需要强调的是，该估算给出的是上限，而非实际可及的表位数。它的用途在于：估算使某一试剂达到饱和所需的抗体量，或测定抗体附着水平随可用表面积变化的关系。

> calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface

## 表位、表位型与互补位：三个易混淆的概念

**epitope**（抗原表位）指抗原上的抗原性位点；与之对应的 **paratope**（互补位）是抗体上实际结合抗原表位的部分。两者之间还存在一个中间层次的概念：

> An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site

即：表位型是抗原上的一个区域，由一组识别高度相似化学结构的抗体（例如 mAb，它们定义的是相互重叠或关联的表位）来识别；可将其理解为：在与同一抗原位点反应的抗体中，因这些抗体的特异性略有差异而界定的区域。

## 亲和力与亲合力：单点结合能与整体结合强度

**affinity**（affinity，结合亲和力）指的是单个表位与互补位之间的结合能，是**单一结合位点**上抗原表位与抗体互补位之间相互作用的强度。它由非共价相互作用介导，包括氢键、静电作用、范德华力与疏水相互作用，并可由平衡解离常数（K_D）来定义：

> The binding energy between an antibody molecule and an antigen determinant is termed affinity.

**avidity**（亲合力，即 functional affinity）则是抗体在**所有结合位点**上的总结合强度，反映与抗原的整体结合能：

> The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites

> Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)

亲合力受三方面因素影响：1) binding affinity；2) valency；3) 抗体与抗原之间的结构排布（structural arrangement）。换言之，亲合力是一个取决于抗体群异质性、价数与空间构型的综合量，不能由单个亲和力数值直接外推。

## 抗体应答的多样性及其对检测形式的要求

抗原刺激机体产生的通常是多克隆抗体，且抗体类型并不限于 IgG。各类抗体出现的时间顺序如下图所示：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

免疫方式可分为两类：**passive immunization**（被动免疫）是直接给予中和抗体；**active immunization**（主动免疫）是给予抗原、由机体产生保护性抗体。就给药途径而言，sc（皮下注射）或 im（肌内注射）可诱导产生多种抗体类型（isotype），因此必须预先考虑：是采用总抗体检测、isotype-specific assay，还是通过检测抗原清除来评估疫苗接种效果。口服或吸入免疫则引出另一层问题：

> The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody

## 稀释效应：血清亲合力并非恒定

血清的亲合力本身并非固定值，因为稀释会改变其中抗体群体的相对组成：

> It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies

> As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).

也就是说，在稀释程度较低的条件下，高亲和力抗体优先结合抗原位点；持续稀释后，高亲和力抗体的浓度先降至不足，体系中只剩下低亲和力抗体，血清对相近抗原的区分能力也随之改变。

## 小结与适用边界

上述几条理论前提划出了 ELISA 设计中的几处边界：由分子球形表面积推算出的 Fab 结合位点数只是理论上限，其成立依赖「整个表面均具抗原性」与「分子达到最大结合」两个很少同时满足的假设；亲合力是血清中异质抗体群体各亲和力的总和，会随稀释而改变，因此在用不同抗血清比较抗原时，稀释方案本身就是变量；面对注射免疫诱导出的多种 isotype，检测形式（总抗体、isotype-specific 或抗原清除）需要在方案设计阶段而非数据分析阶段确定。这些点共同解释了：为什么即使在数据满足要求的情况下，仍需对免疫检测的理论假设与操作前提作明确交代。