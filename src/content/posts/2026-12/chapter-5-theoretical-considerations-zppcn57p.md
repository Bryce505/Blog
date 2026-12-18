---
draft: true
reviewNotes:
  - "正文过短: 4243/13045=33% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,325 字符（原文 16,405，比例 26%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力/亲合力与免疫应答"
date: 2026-12-18
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的理论基础不只是抗原与抗体的结合，还包括抗原大小对可及表位数的影响、亲和力与亲合力的区分，以及抗血清稀释和免疫途径带来的方法学变化。下文按抗原、抗体相互作用、抗血清行为、免疫应答与检测形式等层面归纳。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的理论基础不只是抗原与抗体的结合，还包括抗原大小对可及表位数的影响、亲和力与亲合力的区分，以及抗血清稀释和免疫途径带来的方法学变化。下文按抗原、抗体相互作用、抗血清行为、免疫应答与检测形式等层面归纳。

## 抗原大小与表位数量估算的适用边界

分子越大，其复杂性也就越高；Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

但这一估算有明确前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。也就是说，它假设整个表面都具有抗原性且分子达到最大结合，而这两点很少同时成立，因此所得数字只能视为上限。

该估算的用途是：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)。

## 表位、表位型与亲和力/亲合力的定义区分

### epitope、epitype 与 paratope

epitope：antigenic site；paratope：抗体上结合抗原表位的部分。

Epitype 指抗原上由一组化学结构非常相似的抗体所识别的区域。原文的定义是：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。

### affinity 与 avidity

affinity（binding affinity）指单一结合位点上抗原 epitope 与抗体 paratope 之间的结合能。原文列出三条界定：

1. the energy between a single epitope and paratope;
2. the binding affinity is the strength of the interaction between the antigen’s epitope and the antibody’s paratope at a singular binding site;
3. Affinity is mediated by non-covalent interactions that include hydrogen bonds, electrostatic bonds, Van der Waals forces, and hydrophobic interactions and is defined by the equilibrium dissociation constant (K_D);

另有一句概括：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

avidity（functional affinity）则是抗体在所有结合位点上的总结合强度：“The measure of the total binding strength of an antibody at every binding site is termed avidity. Avidity is also known as the functional affinity.” 其三个影响因素为：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question。对血清而言，“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)。

## 抗血清稀释如何改变 avidity 与抗原区分能力

抗血清的 avidity 并非固定值。原文指出：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。

原文以高亲和力抗体与低亲和力抗体的混合为例说明这一效应：

> “As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

因此，稀释不仅改变总抗体浓度，也可能改变异质性抗体群的相对组成，进而影响 avidity 以及用不同抗血清比较抗原差异活性时的判别能力。

## 免疫途径、抗体类型与检测形式的选择

应对抗原刺激产生抗体：多克隆抗体，且抗体类型并不仅限于IgG；抗体类型产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\
(Crowther, 2009)

passive immunization:直接打中和抗体；active immunization：服用抗原，产生保护性抗体；

疫苗注射方式：sc-皮下注射或im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype；必须考虑是否使用总抗体检测，isotype-specific assay或检测抗原清除的检测来评估疫苗接种效果；

口服/吸入免疫时，原文强调：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。

## 这些理论概念对 ELISA 设计的约束

表位数量估算只给出理论上限，而非真实表位数；affinity 描述单一结合位点的结合能，avidity 描述整体或功能亲和力，并受 binding affinity、valency 与 antibody/antigen 结构排列影响；抗血清稀释会改变异质性抗体群的相对组成，从而影响 avidity 与抗原区分能力；免疫途径和疫苗类型决定 isotype 分布，检测形式需在总抗体、isotype-specific assay 与抗原清除检测之间作出选择。上述前提共同界定了 ELISA 结果解释的边界。