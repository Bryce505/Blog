---
draft: true
reviewNotes:
  - "正文过短: 4312/13096=33% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 4,283 字符（原文 16,470，比例 26%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原性、抗体亲和力与免疫应答"
date: 2026-12-14
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的方法设计最终都要落到几个基础问题上：抗原自身能提供多少个可被识别的位点，抗体与抗原之间的结合强度该怎么描述，以及用来做检测的抗体本身是怎么产生的。这篇笔记按“抗原—抗体—免疫应答”的顺序梳理这几层理论前提，并指出每一层在具体实验条件（如抗血清稀释、疫苗接种途径）下会"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的方法设计最终都要落到几个基础问题上：抗原自身能提供多少个可被识别的位点，抗体与抗原之间的结合强度该怎么描述，以及用来做检测的抗体本身是怎么产生的。这篇笔记按“抗原—抗体—免疫应答”的顺序梳理这几层理论前提，并指出每一层在具体实验条件（如抗血清稀释、疫苗接种途径）下会如何改变检测结果的含义。

## 抗原分子的大小决定了可结合位点数量的上限

分子越大，其复杂性也就越高。Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

但必须明确这个算法成立的前提：“Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally”(Crowther, 2009)。也就是说，它假设整个表面都具有抗原性，而这很少是真实的，并且假设分子达到最大结合；因此算出来的是上限，而非实测值。

这类估算的正当用途主要有两个方向：“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface”(Crowther, 2009)。

## 表位、表位型与互补位：几个术语的边界

三个术语分别指向抗原侧、抗体侧，以及两者之间的过度地带：

- **epitope**：antigenic site，即抗原上被抗体识别的位点。
- **paratope**：抗体上结合抗原表位的部分。
- **epitype**（表位型）：“An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site”(Crowther, 2009)。表位型是抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAbs，它们定义重叠或相互关联的表位）识别；表位型可视为识别与同一抗原位点反应的抗体特异性略有不同的区域。

换句话说，epitype 描述的是同一抗原位点附近一组重叠特异性的集合，而不是一个离散的位点。

## 亲和力与亲合力：从单一结合位点到总体结合强度

### affinity 描述的是单一结合位点

affinity（结合亲和力）有三层等价的表述：它是单个 epitope 与 paratope 之间的能量；是抗原 epitope 与抗体 paratope 在**单一结合位点**上相互作用的强度；由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水相互作用，并由平衡**解离常数（K<sub>D</sub>）**定义。

原文的表述是：“The binding energy between an antibody molecule and an antigen determinant is termed affinity.”(Crowther, 2009)

### avidity 描述的是总体结合强度

avidity 又称 functional affinity（功能亲和力），指向的是与抗原的总体结合能：“The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites”(Crowther, 2009)。它也常被定义为“The measure of the total binding strength of an antibody at every binding site is termed avidity. Avidity is also known as the functional affinity.”

avidity 受三个因素影响：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

在多克隆血清的层面上，“Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)”(Crowther, 2009)。

### 稀释会改变血清的表观 avidity

这一点在方法学上尤其需要注意：“It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies”(Crowther, 2009)。

原文给出的例子是：一份血清中可能同时含有**少量高亲和力抗体**和**大量低亲和力抗体**。在血清**未大幅稀释**的免疫学条件下，高、低亲和力抗体竞争抗原位点，**高亲和力抗体优先反应**；而随着稀释，高亲和力抗体的浓度不断下降，直至体系中只剩低亲和力抗体。原文对这类问题的定位是：“Such problems are important when an operator is using immunoassays to compare antigens by their differential activity with different antisera. The dilution of any serum can affect its ability to discriminate between antigens”，原因在于异质性抗体群体的动态——各个抗体分子的相对浓度与亲和力。

## 抗血清本质上是多克隆混合物

机体应对抗原刺激产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图：

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->(Crowther, 2009)

这也解释了上面稀释效应的来源：血清中不同亲和力、不同浓度的抗体分子共存，检测信号是这一群体的加权结果，而不是单一抗体的性质。

## 免疫途径决定了该检测什么

被动免疫与主动免疫是两条不同的路径：passive immunization 是直接注射中和抗体；active immunization 是接种抗原、由机体产生保护性抗体。

在主动免疫一侧，给药方式会影响抗体的类型构成。疫苗注射方式为 sc（皮下注射）或 im（肌内注射），这种方式可以诱导产生多种抗体类型（isotype）；因此，必须考虑是否使用总抗体检测、isotype-specific assay，或检测抗原清除的检测来评估疫苗接种效果。

口服或吸入免疫则把问题进一步聚焦到黏膜免疫球蛋白上：“The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”(Crowther, 2009, p. 140)。

## 把这几层前提归拢到方法设计上

这套理论框架实际给出的约束可以归为几条：

- **结合位点数是上限而非实测值。** 用球形表面积除以 20nm^2 得到的是理想条件下的最大 Fab 结合位点数，其成立前提（全表面具抗原性、饱和结合）在真实抗原上很少满足，因此只能用于估算饱和所需抗体量一类的目的。
- **affinity 与 avidity 不可互换。** 前者是单一 epitope–paratope 的结合能，以 K<sub>D</sub> 描述；后者是总体结合强度，由 binding affinity、valency 和分子排布共同决定，在多克隆血清中还叠加了异质性抗体群体的贡献。
- **稀释是变量，不是中性操作。** 血清稀释会改变群体的组成，进而改变表观 avidity 与对不同抗原的辨别能力；用不同抗血清比较抗原差异时，必须意识到稀释本身就在改变结论。
- **检测对象取决于免疫方式与抗体类型。** 鉴于抗体类型并不限于 IgG，评估疫苗接种效果时需要在总抗体检测、isotype-specific assay 与抗原清除检测之间做选择；口服/吸入免疫尤其需要考虑 IgA 这类同型特异性检测是否比总抗体提供更多信息。

尚未解决的部分也留在这里：如何在具体体系中判断“全表面抗原性”这一假设偏离多远、如何界定稀释不改变抗体群体代表性的区间，笔记本身没有给出判据，需要结合具体抗原与抗血清实测。