---
draft: true
reviewNotes:
  - "正文过短: 3512/13096=27% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,417 字符（原文 16,470，比例 21%）超出 9,058～15,646 字符的区间"
title: "ELISA 检测的理论基础：抗原性、抗体亲和力与亲合力"
date: 2026-12-08
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的最终表现，取决于抗原本身的性质、抗体与抗原之间的结合强度，以及抗体群体的组成。下面按抗原一侧（大小与表位）、抗体一侧（亲和力与亲合力）、免疫应答产生的抗体类型三条线索整理，并单独说明血清稀释为什么会改变实测的亲合力。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的最终表现，取决于抗原本身的性质、抗体与抗原之间的结合强度，以及抗体群体的组成。下面按抗原一侧（大小与表位）、抗体一侧（亲和力与亲合力）、免疫应答产生的抗体类型三条线索整理，并单独说明血清稀释为什么会改变实测的亲合力。

## 抗原性：分子大小与可结合位点的上限

分子越大，其复杂性也就越高。

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量。

这个算法给出的只是理论上限，其前提必须说明：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”（Crowther, 2009, p.127）——即假定整个表面都具有抗原性（现实中很少成立），且分子处于最大结合状态。

在应用上，该计算可用于估算饱和任一试剂所需的抗体量，或测定抗体结合水平随可用表面的变化（“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface”，Crowther, 2009, p.127）。

## 表位、表位型与互补位

- **epitope**：antigenic site，即抗原上被抗体识别的位点。
- **epitype**（表位型）：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”（Crowther, 2009, p.128）。也就是说，表位型指抗原上由一组识别非常相似化学结构的抗体（例如定义重叠或相互关联表位的 mAb）所识别的区域，可视为与同一抗原位点反应的抗体在特异性上略有差异的那片区域。
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力与亲合力：单点强度与总体结合能

### affinity（结合亲和力）

三个层次的定义：

1. 单个 epitope 与 paratope 之间的能量；
2. 抗原 epitope 与抗体 paratope 在**单一结合位点**上相互作用的强度；
3. 由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水作用，并以**平衡解离常数（K_D）**定义。

概言之：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.”（Crowther, 2009, p.136）

### avidity（亲合力 / functional affinity）

1. 与抗原的总结合能；
2. 抗体在各结合位点上总结合强度的度量，也称 functional affinity；
3. 三个影响因素：the binding affinity、valency，以及抗体与抗原的结构排布。

两种常见的表述方式：

- “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”（Crowther, 2009, p.130）
- “Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)”（Crowther, 2009, p.137）

## 免疫应答产生的抗体不是单一类型

抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；各抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）指直接给予中和抗体；主动免疫（active immunization）指接种抗原、由机体产生保护性抗体。

疫苗多经 sc（皮下注射）或 im（肌内注射）途径接种，这类途径可诱导产生多种抗体类型（isotype）。因此在评估疫苗接种效果之前，必须先决定检测策略：用总抗体检测、isotype-specific assay，还是检测抗原清除。口服或吸入免疫更要注意这一点——“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”（Crowther, 2009, p.140）。

## 稀释为什么会改变血清的表观亲合力

“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies”（Crowther, 2009, p.137）。

例如，某份血清中可能同时含有**少量高亲和力抗体**和**大量低亲和力抗体**。在稀释程度不高的免疫测定条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体优先反应**；一旦稀释，高亲和力抗体的浓度会下降到只剩低亲和力抗体参与反应。

当用免疫测定比较不同抗原与不同抗血清的差异活性时，这类问题尤其重要。“The dilution of any serum can affect its ability to discriminate between antigens”，其根源在于异质性抗体群的动力学，即各抗体分子的相对浓度与亲和力。

## 这些前提在方法设计中的落点

- 由分子表面积除以 20 得到的 Fab 结合位点数只是理论上限，依赖“全表面均具抗原性”与“最大结合”两个很少成立的假定，因此不宜作为实际结合容量的预期。
- affinity 描述单一结合位点上的强度，avidity 描述抗体群与多抗原位点之间的总体结合能，两者不可互相替代；avidity 由结合亲和力、价数和抗体-抗原结构排布共同决定。
- 血清是异质性抗体群，稀释会改变其表观亲合力，进而改变其区分不同抗原的能力；解释稀释线性与比较不同抗血清时，这是必须纳入考虑的因素。
- 抗原刺激产生的是多克隆、多 isotype 的应答，检测前须明确用总抗体、isotype-specific 检测还是抗原清除作为读出。