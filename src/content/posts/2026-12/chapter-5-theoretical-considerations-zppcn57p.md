---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 3873/13096=30% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,431 字符（原文 16,470，比例 27%）超出 9,058～15,646 字符的区间"
title: "ELISA 检测的理论基础：抗原表位、抗体亲和力与抗体应答"
date: 2026-12-20
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文梳理 ELISA 检测背后的几条基础概念：抗原的大小如何决定可结合位点的上限，epitope 与 epitype、affinity 与 avidity 各自的界定与差异，以及免疫应答方式对检测类型选择的影响。这几条概念分别对应实践中三个判断：抗体用量估算、血清稀释的影响，以及"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文梳理 ELISA 检测背后的几条基础概念：抗原的大小如何决定可结合位点的上限，epitope 与 epitype、affinity 与 avidity 各自的界定与差异，以及免疫应答方式对检测类型选择的影响。这几条概念分别对应实践中三个判断：抗体用量估算、血清稀释的影响，以及总抗体检测与 isotype-specific 检测之间的取舍。

## 抗原性：分子大小与表位的概念

### 分子大小与 Fab 结合位点数量的上限估算

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

但这一估算得出的只是上限，其成立依赖两个前提：

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009, p. 127)

也就是说，它假设整个表面都具有抗原性、且分子达到最大结合，而这两个假设在真实抗原上都很少成立。尽管如此，这一思路在实践中有直接用途：

> “calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009, p. 127)

### epitope、epitype 与 paratope

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。epitype 描述的则是比单个表位更宽的一层关系：

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009, p. 128)

## 亲和力与亲合力：两个常被混用的概念

### affinity：单个结合位点上的结合能

affinity 指能量层面上的单个 epitope 与 paratope 之间的作用力，也就是抗原表位与抗体互补位在**单个结合位点**上的相互作用强度。该作用由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并以平衡解离常数（K_D）定义。

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009, p. 136)

### avidity：功能亲和力及其三个决定因素

avidity 又称 functional affinity，指抗体在每个结合位点上的总结合强度，也就是与抗原的整体结合能。

> “The measure of the total binding strength of an antibody at every binding site is termed avidity.”

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009, p. 130)

它有三个方面的影响因素：1) the binding affinity；2) valency；3) the structural arrangement of the antibody and antigen in question。

### 血清亲合力随稀释而改变

在血清这样的异质性体系中，avidity 是各抗体与不同表位之间所有不同亲和力的总和：

> “Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009, p. 137)

这一点带来一个容易被忽略的后果：

> “It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009, p. 137)

> “As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009, p. 137)

## 抗体应答与免疫途径对检测设计的影响

### 抗原刺激产生的是多克隆抗体

应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

（Crowther, 2009, p. 135）

### 被动免疫、主动免疫与给药途径

passive immunization：直接打中和抗体；active immunization：服用抗原，产生保护性抗体。

疫苗注射方式：sc-皮下注射或 im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype；必须考虑是否使用总抗体检测、isotype-specific assay 或检测抗原清除的检测来评估疫苗接种效果。

口服/吸入免疫路径下：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)

也就是说，检测类型的选择本身就是一项需要预先决定的方法学判断，而不是在拿到数据之后再补的选项。

## 结论与适用边界

几点结论可以归拢如下。第一，按表面积极估算 Fab 结合位点数只有在“整个表面具有抗原性”且“分子最大结合”两个假设同时成立时才给出真实值，因此它给出的只是上限，其适用价值在于估算饱和所需抗体量或表征抗体附着水平。第二，affinity 描述单个结合位点上的结合能，avidity 描述多价、多表位情形下的总体结合强度，后者由亲和力、价数与抗体—抗原的结构排布三者共同决定。第三，血清的 avidity 不是固定属性：稀释会改变异质抗体群体的相对构成，从而改变其识别偏好；当用免疫检测比较不同抗血清对不同抗原的差异化活性时，稀释度本身就是影响结论的变量。第四，免疫途径决定抗体 isotype 的构成，因此总抗体检测与 isotype-specific 检测回答的是不同问题，需在实验设计阶段确定。