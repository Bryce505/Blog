---
draft: true
reviewNotes:
  - "正文过短: 4263/13045=33% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,330 字符（原文 16,405，比例 26%）超出 9,023～15,585 字符的区间"
title: "ELISA 理论基础：抗原表位、抗体亲和力与免疫应答的检测选择"
date: 2026-12-20
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理了 ELISA 检测所依赖的几组基础概念：抗原的尺寸与表位定义如何决定可能的结合位点数，affinity 与 avidity 两个层次上的亲和力概念，以及免疫应答方式与免疫接种途径对检测物选择的影响。全文按「抗原—抗体—免疫应答与检测设计」的顺序组织，引文保留 Cro"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理了 ELISA 检测所依赖的几组基础概念：抗原的尺寸与表位定义如何决定可能的结合位点数，affinity 与 avidity 两个层次上的亲和力概念，以及免疫应答方式与免疫接种途径对检测物选择的影响。全文按「抗原—抗体—免疫应答与检测设计」的顺序组织，引文保留 Crowther（2009）的原始表述。

## 抗原尺寸与表位：从表面积估算结合位点上限

### 尺寸与复杂性的关系

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

> [!warning] 该估算的前提
> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)
>
> 这样的计算基于两个事实：整个表面具有抗原性（很少是真实的），以及分子达到最大结合。

**应用**：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)。即用这一估算来判断饱和某一试剂所需的抗体量，或测定抗体结合水平随可用表面积的变化。

### epitope、epitype 与 paratope

- **epitope**：antigenic site。
- **Epitype**：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。也就是说，表位型是抗原上由一组化学结构非常相似的抗体所识别的区域，这些抗体（例如定义重叠或相互关联表位的 mAb）识别十分相似的化学结构；它可视为识别与同一抗原位点反应的、特异性略有不同的抗体所在的区域。
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力（affinity）与亲合力（avidity）是两个不同层次的量

### affinity：单一结合位点上的相互作用强度

affinity 指单个 epitope 与 paratope 之间的能量，即在单一结合位点上抗原 epitope 与抗体 paratope 之间相互作用的强度。Affinity 由非共价相互作用介导，包括氢键、静电键、Van der Waals forces 和疏水作用，并由平衡解离常数（K<sub>D</sub>）定义。

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)
>
> 抗体分子与抗原决定簇之间的结合能称为亲和力。

### avidity：功能亲和力及其三项影响因素

avidity（functional affinity）指与抗原的总结合能，是抗体在每个结合位点上总结合强度的量度。

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)

在血清样品中：“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)；即亲和力可看作血清中异质性抗体与各种抗原位点（表位）之间所有不同亲和力的总和。

影响 avidity 的三个因素：1) the binding affinity；2) valency；3) the structural arrangement of the antibody and antigen in question。

### 稀释会改变血清的 avidity

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。也就是说，血清的亲和力在稀释时可能发生变化，因为操作可能把某些群体的抗体稀释掉。

> [!example] 高亲和力与低亲和力抗体群体共存的情形
> “As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

## 免疫应答与免疫途径决定检测物的选择

### 抗体应答的类型与时间顺序

应对抗原刺激时产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

### 被动免疫与主动免疫

- **passive immunization**：直接打中和抗体。
- **active immunization**：服用抗原，产生保护性抗体。

### 接种途径与检测形式的选择

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）；必须考虑是否使用总抗体检测、isotype-specific assay 或检测抗原清除的检测来评估疫苗接种效果。

对于口服或吸入免疫：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009)
>
> 免疫学家必须决定，同型抗体（特别是 IgA）的检测是否能比总抗体的检测更深入地反映疫苗接种的好处。

## 小结

上述概念构成 ELISA 设计的前提：由分子表面积估算出的结合位点数只是上限，须以「整个表面均有抗原性且达到最大结合」为前提；avidity 是异质抗体群体与多个表位亲和力的总和，会随稀释而改变，因此稀释条件本身就是一个可能影响抗原辨别力的变量；免疫途径（sc、im 与口服或吸入）决定了所产生的抗体类型，检测形式须在总抗体、isotype-specific 与抗原清除之间作出选择。