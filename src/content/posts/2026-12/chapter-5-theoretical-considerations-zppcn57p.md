---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 4373/13045=34% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,350 字符（原文 16,405，比例 27%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与免疫应答"
date: 2026-12-01
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记梳理 ELISA 背后的几个基础概念：抗原大小与可结合表位数量的关系、epitope/epitype/paratope 的定义边界、affinity 与 avidity 的区别，以及抗血清在稀释过程中亲合力发生变化的原因。最后落到抗体应答本身：免疫途径会决定产生哪些 is"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记梳理 ELISA 背后的几个基础概念：抗原大小与可结合表位数量的关系、epitope/epitype/paratope 的定义边界、affinity 与 avidity 的区别，以及抗血清在稀释过程中亲合力发生变化的原因。最后落到抗体应答本身：免疫途径会决定产生哪些 isotype，而这直接影响检测该测总抗体还是测 isotype-specific 抗体。

## 抗原大小如何限制可结合的 Fab 位点数量

分子越大，其复杂性也就越高。

Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

这个估算有明确的前提限制。Crowther 的原始表述是：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”（Crowther, 2009, p. 127）。也就是说，它假设整个表面都具有抗原性（很少真实），以及分子处于最大结合状态。

**应用**：这类计算在实践中用于“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface”（Crowther, 2009, p. 127）。前者是用它估算饱和任意试剂所需的抗体量，后者是用它测定抗体结合水平随可用表面积变化的情况。

## 表位、表位型与互补位：三个不能混用的定义

**epitope**：即 antigenic site，抗原表位。

**Epitype（表位型）**：原文定义为“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”（Crowther, 2009, p. 128）。即：表位型是抗原上的一个区域，由一组识别非常相似化学结构的密切相关抗体（例如定义重叠或相互关联表位的 mAb）所界定；可视为识别与同一抗原位点反应、但特异性略有差异的抗体所覆盖的区域。

**paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单价结合能与总结合强度

**affinity（binding affinity）** 有三层表述，合起来才是完整定义：

1. 单个 epitope 与 paratope 之间的能量；
2. 抗原表位与抗体互补位之间在**单一结合位点上**的相互作用强度；
3. 亲和力由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水相互作用，并由**平衡解离常数（K<sub>D</sub>）**定义。

**avidity（functional affinity，功能亲和力）** 则是整体层面的量：

- 与抗原的总结合能。原文：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”（Crowther, 2009, p. 130）；
- 抗体在每个结合位点上总结合强度的量度，也称 functional affinity；
- **三个影响因素**：1）binding affinity，2）valency（价数），3）抗体与抗原的结构排布。

在第 2 节中还有两处更凝练的表述：一是“The binding energy between an antibody molecule and an antigen determinant is termed affinity”（Crowther, 2009, p. 136），即抗体分子与抗原决定簇之间的结合能称为亲和力；二是“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)”（Crowther, 2009, p. 137），即亲合力可看作血清中异质性抗体与各种抗原位点之间所有不同亲和力的总和。

两者的层次差别是：affinity 描述单个位点，avidity 描述一个抗体分子（或多克隆血清群体）与整个抗原之间的总体结合。

## 稀释为什么会改变血清的表观亲合力

这是一个容易被忽略、但在方法学上很关键的推论：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies”（Crowther, 2009, p. 137）。

Crowther 给了一个具体例子：血清中可能含有**少量高亲和力抗体**与**大量低亲和力抗体**，两者针对同一复杂抗原。在血清**未大幅稀释**的免疫分析条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体会优先反应**；一旦稀释，高亲和力抗体的浓度被降低，直到体系中只剩下低亲和力抗体。

这一现象在“用不同抗血清的差异活性来比较抗原”时尤其重要：“The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules)”（Crowther, 2009, p. 137）。换言之，任何血清的稀释都可能影响其区分不同抗原的能力，根源在于异质性抗体群体的动力学——各抗体分子的相对浓度与亲和力。

这也解释了为什么滴定（titration）不是可省略的前置步骤：工作稀释度本身就是影响 avidity 表现的一个变量。

## 抗体应答与免疫途径如何反过来约束检测设计

应对抗原刺激产生的是**多克隆抗体**，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图（Crowther, 2009, p. 135）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

### 被动免疫与主动免疫

- **passive immunization**：直接注射中和抗体；
- **active immunization**：接种抗原，使机体产生保护性抗体。

### 注射途径决定 isotype 谱，进而决定该测什么

疫苗注射方式为 sc（皮下注射）或 im（肌内注射）。这种方式可以诱导产生多种抗体类型（isotype）。因此必须考虑：是用**总抗体检测**、**isotype-specific assay**，还是检测**抗原清除**来评估疫苗接种效果。

口服/吸入免疫则把这个问题推向更具体的选择：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”（Crowther, 2009, p. 140）。即，检测 isotype-specific 抗体（尤其是 IgA）是否比检测总抗体更能反映疫苗接种带来的保护效果。

## 这些理论前提对应到 ELISA 设计上的几个判断

把上面的内容归拢，实际落到方法设计上的推论有这么几条：

- 用表面积除以 20nm^2 估算 Fab 最大结合位点数时，要记住它假设“整个表面都具有抗原性”且“分子达到最大结合”，这两个前提在真实抗原上很少完全成立，因此该数值是上限而非预期值；
- affinity 是单位点、非共价、由 K<sub>D</sub> 描述的量；avidity 是包含亲和力、价数与结构排布三个因素的总和量，二者不能互换使用；
- 多克隆血清的 avidity 会随稀释改变，因为稀释改变了高、低亲和力抗体亚群的相对比例。因此用不同抗血清比较抗原时，稀释度本身就是混杂因素；
- 免疫途径（sc/im 与口服/吸入）决定 isotype 谱，检测端必须在总抗体、isotype-specific 抗体与抗原清除之间做出选择，而不能默认总抗体检测即可代表疫苗效果。

尚未在笔记中展开、但由这些前提引出的问题是：在具体体系中如何确定“未大幅稀释”与“过度稀释”的分界，以及 isotype-specific 检测的校准品如何与总抗体检测的结果对齐——这两点决定了上述理论考量能否转化为可执行的检测方案。