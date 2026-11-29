---
draft: true
reviewNotes:
  - "正文过短: 3595/13096=27% < 40%"
  - "空壳章节（正文不足 120 字）: ['抗原刺激后的抗体产生与类型']"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,593 字符（原文 16,470，比例 22%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答"
date: 2026-11-29
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理 ELISA 理论中的几个前置概念：抗原尺寸与表位如何决定可结合位点，亲和力与亲合力（avidity）如何区分，以及抗原免疫后抗体类型与检测策略之间的关系。全文按“抗原—抗体结合—免疫应答”的顺序组织，为抗原选择、抗体配对和稀释方案提供理论背景。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理 ELISA 理论中的几个前置概念：抗原尺寸与表位如何决定可结合位点，亲和力与亲合力（avidity）如何区分，以及抗原免疫后抗体类型与检测策略之间的关系。全文按“抗原—抗体结合—免疫应答”的顺序组织，为抗原选择、抗体配对和稀释方案提供理论背景。

## 抗原尺寸如何影响可结合位点数量

分子越大，其复杂性也就越高；

Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

> “Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009).

其含义是：该计算假定整个表面都具有抗原性（实际很少成立），且分子达到最大结合。

### 估算的用途与前提

> “calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009).

因此，这一算式可用于估算饱和某种试剂所需的抗体量，或测定抗体结合量随可用表面积的变化；但它给出的是上限，不能直接当作实际表位数。

## 表位、表位型与 paratope 的界定

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。

Epitype（表位型）则是另一层概念：

> “An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009).

即同一抗原位点上，不同抗体特异性存在细微差异的区域。

## 亲和力与亲合力：单一位点与整体结合

### 亲和力（affinity）

> “The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

affinity 指单个 epitope 与 paratope 之间的结合能，也可表述为：

1. the energy between a single epitope and paratope;
2. the binding affinity is the strength of the interaction between the antigen’s epitope and the antibody’s paratope at a singular binding site;
3. Affinity is mediated by non-covalent interactions that include hydrogen bonds, electrostatic bonds, Van der Waals forces, and hydrophobic interactions and is defined by the equilibrium dissociation constant (K<sub>D</sub>);

### 亲合力（avidity）

> “The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009).

> “The measure of the total binding strength of an antibody at every binding site is termed avidity. Avidity is also known as the functional affinity;” (Crowther, 2009)

三个影响因素：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question.

> “Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009).

> “It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009).

例如，血清中少量高亲和力抗体与大量低亲和力抗体并存时，未充分稀释条件下高亲和力抗体优先结合；稀释后高亲和力抗体浓度下降，只剩低亲和力抗体，血清区分不同抗原的能力随之改变。

## 抗原刺激后的抗体产生与类型

多克隆抗体，且抗体类型并不仅限于IgG；抗体类型产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\

(Crowther, 2009)

## 免疫方式与疫苗效果评估中的检测选择

passive immunization 是直接给予中和抗体；active immunization 是给予抗原，诱导保护性抗体。

疫苗注射方式为 sc-皮下注射或 im-肌内注射；这种方式可以诱导产生多种抗体类型（isotype）。必须考虑是否使用总抗体检测、isotype-specific assay 或抗原清除检测来评估疫苗接种效果。

口服/吸入免疫时，检测策略需要判断：

> “The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140).

即 isotype-specific 抗体（尤其是 IgA）检测是否比总抗体检测更能反映疫苗收益。

## 小结：理论概念划出的适用边界

前述按表面积估算得到的只是 Fab 结合位点的最大数量，实际表位数受表面抗原性比例和是否达到最大结合的限制。亲和力描述单一位点，亲合力描述抗体群与多个抗原位点的整体结合，且血清亲合力会随稀释改变。免疫途径和抗体 isotype 的多样性则决定了疫苗效果评估应先明确检测目标，再在总抗体、isotype-specific 和抗原清除检测之间做选择。具体抗原的表面抗原性比例、抗体群组成及其稀释行为仍需实验测定；上述概念划出的是设计边界，而不是可直接套用的常数。