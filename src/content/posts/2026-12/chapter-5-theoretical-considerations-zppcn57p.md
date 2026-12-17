---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 4022/13096=31% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 3,966 字符（原文 16,470，比例 24%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原可结合位点、亲和力/亲合力与抗体同型"
date: 2026-12-17
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理的是 ELISA 反应成立所依赖的两类理论前提：抗原侧包括分子大小、表位与表位型；抗体侧包括亲和力与亲合力的区分、抗血清异质性对稀释行为的依赖，以及免疫途径决定的抗体同型谱。下文按「抗原尺寸 → 可结合位点估算 → 亲和力与亲合力界定 → 稀释对亲合力测量的影响 → "
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理的是 ELISA 反应成立所依赖的两类理论前提：抗原侧包括分子大小、表位与表位型；抗体侧包括亲和力与亲合力的区分、抗血清异质性对稀释行为的依赖，以及免疫途径决定的抗体同型谱。下文按「抗原尺寸 → 可结合位点估算 → 亲和力与亲合力界定 → 稀释对亲合力测量的影响 → 免疫方式与检测设计」的脉络展开。

## 分子尺寸如何决定可结合的 Fab 位点数

分子越大，其表面复杂性也越高。一个 Fab 的结合面积大约是 20 nm²，这个面积也就是一个 epitope 的表面积；因此，通过计算分子的球形表面积，再用表面积除以 20，就可以得到 Fab 结合位点数的上限。

这一估算只在两个前提都成立时才有效：

> "Such a calculation is based on the facts that the whole surface is antigenic (rarely true) and that the molecules bind maximally"（Crowther, 2009, p. 127）

也就是说，它假定整个分子表面都具有抗原性（现实中很少成立），并且分子处于最大结合状态。

上述估算可以用于计算饱和某一抗原所需的抗体量，或用于测定抗体结合量随可用表面积的变化（Crowther, 2009, p. 127）。

## 表位、表位型与互补位：几个容易混淆的术语

- **epitope**：即 antigenic site，也就是抗原决定簇。
- **epitype**：指抗原上的一个区域，由一组化学结构非常相近的抗体识别，例如定义出重叠或相互关联表位的 mAb；它也可以看作同一抗原位点上抗体特异性略有差异的区域：
  > "An epitype is an area on an antigen that is identified by a closely related set of antibodies identifying very similar chemical structures (e.g., mAbs, which define overlapping or interrelated epitopes). An epitype can be regarded as an area identifying slightly different specificities of antibodies reacting with the same antigenic site"（Crowther, 2009, p. 128）
- **paratope**：抗体上结合抗原表位的部分。

## 亲和力（affinity）与亲合力（avidity）

**affinity** 指单个 epitope 与 paratope 之间的结合能，即单个结合位点（singular binding site）上的相互作用强度：

> "The binding energy between an antibody molecule and an antigen determinant is termed affinity."（Crowther, 2009, p. 136）

亲和力由非共价相互作用介导，包括氢键、静电作用、Van der Waals 力和疏水作用，并以平衡解离常数（K_D）定义。

**avidity**（functional affinity）指与抗原的总体结合能，是抗体在每个结合位点上总结合强度的量度。其影响因素有三项：一是结合亲和力；二是价数（valency）；三是抗体与抗原的结构排布。

在异质性抗体群体这一层面上，avidity 可以理解为各抗体亲和力的加和：

> "The avidity represents an average binding energy from the sum of all the individual affinities of a population of antibodies binding to different antigenic sites."（Crowther, 2009, p. 130）
>
> "Avidity can be regarded as the sum of all the different affinities between the heterogeneous antibodies contained in a serum and the various antigenic sites (epitopes)."（Crowther, 2009, p. 137）

## 稀释为什么改变血清亲合力与抗原区分能力

血清的亲合力会随稀释而变化，因为稀释过程可能把某些抗体群体稀释掉：

> "It is important to realize that the avidity of a serum may change on dilution because an operator may be diluting out certain populations of antibodies."（Crowther, 2009, p. 137）

典型的例子是：血清中可能含有**少量高亲和力抗体**与**大量低亲和力抗体**。如果**不作大幅稀释**，这两类抗体就会竞争有限的抗原位点，**高亲和力抗体优先反应**；而一旦稀释，高亲和力抗体的浓度就会持续下降，直至体系中只剩下低亲和力抗体。当操作者用免疫分析比较不同抗血清对抗原的差异活性时，这类问题尤为重要：由于异质性抗体群体的动力学，也就是各抗体分子的相对浓度与亲和力，**任何血清的稀释都可能影响其区分不同抗原的能力**（Crowther, 2009, p. 137）。

## 免疫途径、抗体同型与检测形式的选择

抗原刺激产生的是多克隆抗体，其类型并不限于 IgG，各种抗体类型的产生时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

不同免疫方式的差别直接决定检测该怎么设计：

- **passive immunization**：直接注射中和抗体；**active immunization**：给予抗原，由机体产生保护性抗体。
- **sc 皮下注射或 im 肌内注射**可诱导产生多种抗体同型（isotype）；因此必须考虑：是采用总抗体检测、isotype-specific assay，还是检测抗原清除，来评估疫苗接种效果。
- **口服或吸入免疫**时，免疫分析人员需要判断，同型特异性抗体（尤其是 IgA）的检测是否比总抗体检测更能反映疫苗接种带来的实际收益：
  > "The immunoassayist must decide whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody."（Crowther, 2009, p. 140）

## 小结与适用边界

这几点理论前提各自对应一个方法学后果：按球形表面积除以 20 nm² 得到的位点数只是上限，而非实测值，因为它建立在「整个表面具有抗原性」与「最大结合」这两个很少同时成立的假设之上；单点结合能以 K_D 描述，而血清层面的结合强度是异质性抗体各自亲和力的加总，并随稀释而改变，因此稀释倍数本身会影响不同抗血清之间的比较结论；免疫途径决定出现的抗体同型谱，也就决定了评估免疫效果时应在总抗体、同型特异性抗体与抗原清除之间做何种选择。笔记未展开的部分包括：抗原性在分子表面上的实际分布如何测定，以及多价结合中价数与结构排布对亲合力的定量贡献。

## 依据与出处

1. 文献：Crowther, 2009 —— 引用要点：抗原性表面积估算基于「整个表面具有抗原性」（rarely true）与「分子最大结合」两个假设（p. 127）；可用该计算估算饱和抗原所需抗体量或抗体附着量随可用表面积的变化（p. 127）
2. 文献：Crowther, 2009 —— 引用要点：epitype 是由一组识别非常相似化学结构的抗体（如定义重叠或相互关联表位的 mAb）所识别的抗原区域，可视为同一抗原位点上抗体特异性略有差异的区域（p. 128）
3. 文献：Crowther, 2009 —— 引用要点：avidity 是结合于不同抗原位点的抗体群体全部单个亲和力之和所代表的平均结合能（p. 130）
4. 文献：Crowther, 2009 —— 引用要点：抗体分子与抗原决定簇之间的结合能称为 affinity（p. 136）
5. 文献：Crowther, 2009 —— 引用要点：avidity 是血清中异质性抗体与各抗原表位之间所有不同亲和力的总和；血清 avidity 会因稀释而改变；高亲和力/低亲和力抗体混合群体的稀释行为会影响血清区分抗原的能力（p. 137）
6. 文献：Crowther, 2009 —— 引用要点：抗体同型产生时间顺序图（p. 135）；免疫分析人员需判断同型特异性抗体（尤其是 IgA）检测是否比总抗体检测更能反映疫苗接种收益（p. 140）