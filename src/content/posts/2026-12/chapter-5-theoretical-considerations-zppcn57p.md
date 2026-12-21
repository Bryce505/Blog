---
draft: true
reviewNotes:
  - "正文过短: 2973/13096=23% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,816 字符（原文 16,470，比例 17%）超出 9,058～15,646 字符的区间"
title: "ELISA 理论基础：抗原表位、抗体亲和力与免疫应答的检测含义"
date: 2026-12-21
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文围绕 ELISA 检测的理论基础，从抗原大小与表位定义出发，梳理 affinity 与 avidity 的区别，再回到抗体应答和免疫方式对检测设计的影响。内容按“抗原—抗体—免疫应答”的脉络组织。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文围绕 ELISA 检测的理论基础，从抗原大小与表位定义出发，梳理 affinity 与 avidity 的区别，再回到抗体应答和免疫方式对检测设计的影响。内容按“抗原—抗体—免疫应答”的脉络组织。

## 抗原大小与 Fab 结合位点的估算前提

分子越大，其复杂性也就越高。Fab 结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点的最大数量。

“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。也就是说，这样的计算基于整个表面具有抗原性（很少是真实的）和分子最大结合这两个前提。

这一估算的用途在于：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)。因此，它更适合用来估算饱和所需抗体量，或考察抗体附着随可用表面的变化，而不宜直接当作真实表位数。

## 表位、表位型与抗体结合部位

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。

epitype 则是抗原上的一个区域，由一组化学结构非常相似的抗体识别，例如定义重叠或相互关联表位的 mAb。原文将其表述为：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。换言之，epitype 描述的是同一抗原位点附近、抗体特异性略有差异的区域。

## 亲和力与亲合力：单一位点结合能 vs 整体结合强度

affinity 指单一表位与 paratope 之间的结合能，是 singular binding site 上的相互作用强度。它由氢键、静电键、范德华力和疏水相互作用等非共价相互作用介导，并以平衡解离常数（K_D）定义。原文的表述是：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)

avidity 又称 functional affinity，是抗体与抗原的整体结合能，也是抗体在所有结合位点上的总结合强度。原文将其描述为：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)。影响 avidity 的三个因素为：the binding affinity、valency，以及抗体与抗原的结构排布。

血清的 avidity 会随稀释而改变：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。例如，血清中可能同时存在少量高亲和力抗体和大量低亲和力抗体；未大幅稀释时，高亲和力抗体优先与抗原位点反应，稀释后高亲和力抗体浓度下降，最终只剩低亲和力抗体。因此，稀释可影响血清区分不同抗原的能力。

## 抗体应答、免疫方式与检测选择

抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|--> (Crowther, 2009)

被动免疫是直接给予中和抗体；主动免疫则是给予抗原，使机体产生保护性抗体。

疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）。因此必须考虑：评估疫苗接种效果时，是使用总抗体检测、isotype-specific assay，还是检测抗原清除。口服或吸入免疫时，检测选择同样需要权衡：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。

## 适用边界与检测设计中的取舍

表位数量的几何估算建立在两个通常不成立的前提上：整个表面都具有抗原性，以及分子达到最大结合；因此该估算只能作为上限或饱和用量的参考。亲和力描述单一位点结合能，avidity 描述整体结合强度，后者受亲和力、valency 和结构排布影响；血清稀释会改变异质性抗体群体的相对组成，从而改变 avidity 及抗原区分能力。免疫途径决定抗体 isotype 的组成，检测设计需在总抗体、isotype-specific assay 与抗原清除检测之间作出选择。上述边界是理解 ELISA 定量与免疫评价结果的前提。