---
draft: true
reviewNotes:
  - "正文过短: 2443/13096=19% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,559 字符（原文 16,470，比例 16%）超出 9,058～15,646 字符的区间"
title: "抗原表位、抗体亲和力与 avidity：ELISA 反应的理论基础"
date: 2026-12-16
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的信号最终取决于抗原与抗体之间的相互作用，因此检测设计必须从抗原分子自身的性质开始考虑。本文整理了抗原大小对可结合位点数的约束、epitope、epitype 与 paratope 三个术语的界定、affinity 与 avidity 的区别，以及免疫途径如何影响抗体"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的信号最终取决于抗原与抗体之间的相互作用，因此检测设计必须从抗原分子自身的性质开始考虑。本文整理了抗原大小对可结合位点数的约束、epitope、epitype 与 paratope 三个术语的界定、affinity 与 avidity 的区别，以及免疫途径如何影响抗体同种型的构成，并交代这些参数对检测设计与结果解读的边界。

## 抗原分子大小决定可结合位点数的上限

分子越大，其复杂性也就越高。

Fab 的结合面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以估算 Fab 结合位点数的最大值。但这个估算有明确前提：

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"
>
> （Crowther, 2009）这样的计算基于整个表面具有抗原性（很少是真实的）和分子最大结合的事实。

也就是说，该值只是理论上限，不能当作实测位点数使用。它的用途在于：calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface，即用于估算饱和某抗原所需的抗体量，或测定抗体结合量随可及表面的变化。

## epitope、epitype 与 paratope 的界定

- **epitope**：antigenic site，即抗原上的抗原位点。
- **epitype**：抗原上的一个区域，由一组化学结构非常相似的抗体识别，例如定义重叠或相互关联表位的 mAbs；可将其视为识别与同一抗原位点反应的、特异性略有不同的抗体所对应的区域。
- **paratope**：抗体上结合抗原表位的部分。

## affinity 与 avidity：单点结合能与多点总结合能

**affinity（结合亲和力）**指单个 epitope 与 paratope 之间的能量，是抗原表位与抗体 paratope 在**单个结合位点**上相互作用的强度。该作用由非共价相互作用介导，包括氢键、静电键、Van der Waals 力和疏水相互作用，并以平衡解离常数（K_D）表征。

**avidity（功能性亲和力）**则是与抗原的总结合能，指抗体在每一个结合位点上的总结合强度：

> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)"
>
> （Crowther, 2009）亲和力总和可以看作是血清中异质性抗体与各种抗原位点（抗原表位）之间所有不同亲和力的总和。

avidity 受三个因素影响：1）结合亲和力，2）效价（valency），3）抗体与抗原在待测体系中的结构排布。

## 血清稀释会改变 avidity，从而影响抗原区分能力

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies"
>
> （Crowther, 2009）

原因在于血清中的抗体是异质的。典型的例子是：血清中可能同时存在**少量高亲和力抗体**和**大量低亲和力抗体**。在血清**未大幅稀释**的条件下，两类抗体竞争抗原位点，高亲和力抗体优先反应；稀释后高亲和力抗体的浓度下降，最终只剩低亲和力抗体。当用免疫分析比较不同抗血清对不同抗原的差异活性时，这一问题尤为关键：**任何血清的稀释都可能影响其区分不同抗原的能力**，这取决于异质性抗体群体的动力学特征（各抗体分子的相对浓度与亲和力）。

## 免疫途径与抗体同种型对检测方案的影响

应对抗原刺激时，机体产生的是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

免疫方式分为两类：被动免疫（passive immunization）直接注射中和抗体，主动免疫（active immunization）给予抗原以产生保护性抗体。

疫苗注射方式为 sc-皮下注射或 im-肌内注射。这种方式可以诱导产生多种抗体类型（isotype），因此必须考虑采用总抗体检测、isotype-specific assay，还是检测抗原清除的检测来评估疫苗接种效果。对于口服或吸入免疫：免疫分析方法的开发者必须判断，针对**同种型特异性抗体（尤其是 IgA）**的检测，是否比**总抗体**检测更能反映疫苗接种的获益。

## 小结：理论参数对 ELISA 设计与判读的约束

从上述内容可以归纳出三个需要留意的边界。第一，由表面积推算的可结合位点数只是上限，实际表位数受“整个表面是否具抗原性”和“是否达到最大结合”两个假设限制，不能直接用于定量预期。第二，affinity 描述单个位点的结合强度，avidity 描述多位点、异质群体的总体结合强度，二者在稀释条件下不一定同步变化；血清稀释本身就可能改变抗体的组成，进而改变检测对相近抗原的分辨能力。第三，免疫途径决定了诱导产生的 isotype 谱，检测方案（总抗体、同种型特异或抗原清除）应与免疫途径所预期的抗体类型相匹配。这三点共同构成对 ELISA 反应解读的前提条件。