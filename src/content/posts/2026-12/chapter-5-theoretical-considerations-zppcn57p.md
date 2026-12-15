---
draft: true
reviewNotes:
  - "正文过短: 3891/13096=30% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,881 字符（原文 16,470，比例 24%）超出 9,058～15,646 字符的区间"
title: "ELISA 检测的理论基础：抗原性、表位、抗体亲和力与免疫应答"
date: 2026-12-15
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记围绕 ELISA 的理论基础，整理了抗原大小与 Fab 结合位点数量估算、epitope/epitype/paratope 等表位相关定义，以及 affinity 与 avidity 的区别和血清稀释对亲合力的影响；最后归纳了免疫接种方式与检测类型选择之间的关系。"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记围绕 ELISA 的理论基础，整理了抗原大小与 Fab 结合位点数量估算、epitope/epitype/paratope 等表位相关定义，以及 affinity 与 avidity 的区别和血清稀释对亲合力的影响；最后归纳了免疫接种方式与检测类型选择之间的关系。

## 抗原大小与表位数量估算

分子越大，其复杂性也就越高；Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量。

Crowther 同时指出该估算的成立前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally” (Crowther, 2009)。这样的计算是基于整个表面具有抗原性（很少是真实的）和分子最大结合的事实。该估算的应用包括：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface” (Crowther, 2009)。

## 表位相关定义：epitope、epitype 与 paratope

epitope：antigenic site；paratope：抗体上结合抗原表位的部分。

Epitype 的定义为：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site” (Crowther, 2009)。表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAbs，它们定义重叠或相互关联的表位）识别；表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

## 亲和力与亲合力：定义、影响因素及稀释效应

Affinity 是单个 epitope 与 paratope 之间的结合能，即抗原表位与抗体互补位在单一结合位点上的相互作用强度；由非共价相互作用（包括氢键、静电键、范德华力、疏水相互作用）介导，并以平衡解离常数（K_D）定义。Crowther 对亲和力的表述是：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.” (Crowther, 2009)。

Avidity 是 functional affinity，即抗体在所有结合位点上的总结合强度；它代表一个抗体群体与不同抗原位点结合时所有单独亲和力之和的平均结合能：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites” (Crowther, 2009)。亲合力也可以看作血清中异质性抗体与各种抗原表位之间所有不同亲和力的总和：“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)” (Crowther, 2009)。其三个影响因素为：1) the binding affinity, 2) valency, and 3) the structural arrangement of the antibody and antigen in question。

## 抗体应答与血清亲合力的稀释效应

应对抗原刺激产生多克隆抗体，且抗体类型并不仅限于IgG；抗体类型产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->\

血清亲合力可因稀释而改变：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies” (Crowther, 2009)。例如：“As an example, we could have a serum containing a low quantity of antibodies showing high affinity for a particular complex antigen and a high quantity of low-affinity antibody. Under immunoassay conditions in which that serum is not diluted greatly, we would have competition for antigenic sites between the high- and low-affinity antibodies, and the high-affinity antibodies would react preferentially. On dilution, however, the concentration of the high-affinity antibodies would be reduced until we would be left only with low-affinity antibodies. Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens owing to the dynamics of the heterogeneous antibody population (relative concentrations and affinities of individual antibody molecules).” (Crowther, 2009)

## 免疫接种方式与检测类型选择

被动免疫：直接打中和抗体；主动免疫：服用抗原，产生保护性抗体。疫苗注射方式：sc-皮下注射或im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype；必须考虑是否使用总抗体检测、isotype-specific assay或检测抗原清除的检测来评估疫苗接种效果。口服/吸入免疫：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody” (Crowther, 2009, p. 140)。免疫学家必须决定同型抗体（特别是IgA）的检测是否能比总抗体的检测更深入地了解疫苗接种的好处。

## 小结：理论参数对检测设计的意义

上述内容显示，ELISA 的理论考虑集中在抗原表面积与表位数量估算、表位相关定义、亲和力与亲合力的区分，以及血清稀释对亲合力的影响；免疫接种场景下，还需在总抗体检测、isotype-specific assay 与抗原清除检测之间作出选择。抗原表面积估算本身有明确前提：整个表面具有抗原性（很少真实）且分子达到最大结合。