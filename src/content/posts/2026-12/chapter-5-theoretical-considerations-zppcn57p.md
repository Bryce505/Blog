---
draft: true
reviewNotes:
  - "正文过短: 2408/13045=18% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,104 字符（原文 16,405，比例 13%）超出 9,023～15,585 字符的区间"
title: "ELISA 理论要点：抗原与表位的尺寸关系、亲和力与 avidity、免疫应答与血清稀释"
date: 2026-12-16
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "这篇笔记整理 ELISA 方法学背后的几条基础概念：抗原尺寸如何决定 Fab 结合位点的数量上限、epitope/epitype/paratope 与 affinity/avidity 的界定、抗原刺激或疫苗接种后的抗体应答特征，以及血清稀释对 avidity 的影响。全篇按「抗"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

这篇笔记整理 ELISA 方法学背后的几条基础概念：抗原尺寸如何决定 Fab 结合位点的数量上限、epitope/epitype/paratope 与 affinity/avidity 的界定、抗原刺激或疫苗接种后的抗体应答特征，以及血清稀释对 avidity 的影响。全篇按「抗原—抗体—免疫应答—检测条件」的顺序组织，不涉及具体操作流程。

## 抗原尺寸与 Fab 结合位点数量的估算

分子越大，其复杂性也就越高。Fab 与抗原结合的面积大概是 20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以 20，可以获得 Fab 结合位点数量的最大估计值。

Crowther 明确指出，这种计算建立在两个假设之上：整个表面均具抗原性（很少成立），以及分子达到最大结合。（Crowther, 2009）因此该数值只能作为上限使用，其实际用途是估算饱和某一抗原所需的抗体量，或测定抗体结合水平随可用表面积变化的关系。（Crowther, 2009）

## 术语界定：epitope、epitype 与 paratope

epitope 即 antigenic site；paratope 是抗体上结合抗原表位的部分。

epitype 是抗原上的一个区域，由一组识别非常相似化学结构的抗体（例如定义重叠或相互关联表位的 mAb）所界定；也可以把它看作在同一抗原位点上、抗体特异性略有差异的区域。（Crowther, 2009）

## affinity 与 avidity：单点结合能与总体结合强度

### affinity

affinity 指单一结合位点上 epitope 与 paratope 之间的结合能，即二者相互作用的强度。（Crowther, 2009）亲和力由非共价相互作用介导，包括氢键、静电作用、范德华力和疏水相互作用，并以平衡解离常数（K_D）定义。

### avidity

avidity 又称 functional affinity，指与抗原的总体结合能：它是抗体群体结合到不同抗原位点时各个 affinity 之和所对应的平均结合能。（Crowther, 2009）它衡量抗体在全部结合位点上的总结合强度。

影响 avidity 的因素有三：1) the binding affinity；2) valency；3) 抗体与抗原的结构排列。

## 抗原刺激后的抗体应答：多克隆、isotype 与免疫途径

抗原刺激机体产生的是多克隆抗体，并且抗体类型并不限于 IgG，各类免疫球蛋白出现的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫是直接给予中和抗体；主动免疫则是给予抗原，由机体产生保护性抗体。

疫苗接种采用 sc 皮下注射或 im 肌内注射时，可诱导产生多种抗体类型（isotype）。因此必须考虑用总抗体检测、isotype-specific assay，还是检测抗原清除的 assay 来评估疫苗接种效果。

口服或吸入免疫的情况下，免疫分析人员需要判断：isotype-specific 抗体（尤其是 IgA）的检测是否能比总抗体检测更深入反映疫苗接种的收益。（Crowther, 2009, p. 140）

## 血清 avidity 与稀释：异质性抗体群体的动力学

血清的 avidity 可以看作其中各种异质性抗体与各抗原位点（epitope）之间不同 affinity 的总和。（Crowther, 2009）关键在于，血清的 avidity 在稀释时可能发生变化，因为操作者可能把某些抗体群体稀释掉。（Crowther, 2009）

典型情形是：血清中同时存在少量对某复杂抗原高亲和力的抗体和大量低亲和力抗体。在稀释倍数不大的免疫测定条件下，二者竞争抗原位点，高亲和力抗体优先反应；随着稀释推进，高亲和力抗体浓度下降，最终只剩低亲和力抗体。当用免疫测定、以不同抗血清的差异反应来比较抗原时，这一问题尤为重要——由于异质性抗体群体（各抗体分子的相对浓度与亲和力）的动力学，任何血清的稀释都可能影响其区分抗原的能力。（Crowther, 2009）

## 这些概念在方法设计上的约束

归纳起来，三条边界值得记住。其一，由表面积推算的 Fab 结合位点数只是上限，前提（整个表面均具抗原性、结合达到最大）通常不成立，因此它只适合用于抗体饱和量的粗略估算。其二，affinity 是单个结合位点上的量，avidity 是抗体群体与多个抗原位点之间亲和力的总和，二者在稀释条件下并不等价，稀释本身就可能改变血清对 antigen 的区分能力。其三，抗体应答的 isotype 构成取决于免疫途径，检测形式（总抗体、isotype-specific 或抗原清除）的选择应与所要评估的免疫环节相匹配。

## 依据与出处

（本文为减法模式，未新增实质内容，故不另列来源条目；文中引用均沿用原笔记所引 Crowther, 2009。）