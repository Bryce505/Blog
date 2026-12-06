---
draft: true
reviewNotes:
  - "出现源文没有的数据: ['135']"
  - "正文过短: 3210/13045=25% < 40%"
  - "空壳章节（正文不足 120 字）: ['免疫应答产生的是异质性多克隆抗体']"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,980 字符（原文 16,405，比例 18%）超出 9,023～15,585 字符的区间"
title: "ELISA 的理论基础：抗原表位、抗体亲和力与免疫应答的异质性"
date: 2026-12-06
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "ELISA 的可靠性建立在几条并不直观的理论前提上：抗原分子的大小如何决定可结合位点数的上限，epitope、epitype、paratope 这几个概念之间的边界在哪里，亲和力（affinity）与亲合力（avidity）分别在描述什么，以及免疫应答本身产生的异质性抗体群会怎样"
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/ELISA Guidebook-John R. Crowther/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

ELISA 的可靠性建立在几条并不直观的理论前提上：抗原分子的大小如何决定可结合位点数的上限，epitope、epitype、paratope 这几个概念之间的边界在哪里，亲和力（affinity）与亲合力（avidity）分别在描述什么，以及免疫应答本身产生的异质性抗体群会怎样影响检测结果。这篇笔记按照「抗原—抗体—免疫应答」的顺序把这些前提整理成一条线索，最后归纳它们对免疫分析设计的实际含义。文中引述均出自 Crowther（2009）。

## 抗原分子大小如何决定可结合位点数的上限

分子越大，其复杂性也就越高。

Fab 结合的面积大概是20nm^2，也就是 epitope 的表面积；通过计算分子的球形表面积，再把表面积除以20，即可以获得 Fab 结合位点的最大数量（Crowther, 2009, p. 127）。

这个数值只能当作上限来用，因为它依赖两个很强的前提：「这样的计算是基于整个表面具有抗原性(很少是真实的)和分子最大结合的事实」（Crowther, 2009, p. 127）。

它的实际用途有两个方向：估算饱和某种试剂所需的抗体量，或测定抗体结合水平作为可用表面积的函数（“calculate how much antibody is needed to saturate any agent, or measure the level of antibody attachment as a function of available surface”，Crowther, 2009, p. 127）。

## epitope、epitype 与 paratope：三个容易混淆的概念

三个术语指向不同层次的结合单元，混用会直接影响对交叉反应和特异性的判断：

- **epitope**：antigenic site，即抗原表位，是被抗体识别的抗原上的位点。
- **paratope**：抗体上结合抗原表位的部分。
- **Epitype**：抗原上的一个区域，由一组化学结构非常相似的抗体（例如 mAbs，它们定义重叠或相互关联的表位）所识别；可以把它视为识别与同一抗原位点反应、但特异性略有不同的抗体所对应的区域（Crowther, 2009, p. 128）。

## 亲和力与亲合力：单一位点与整体结合能

### affinity 描述的是单一位点

亲和力指单个 epitope 与 paratope 之间的能量，是抗原表位与抗体 paratope 在**单个结合位点**上的相互作用强度（Crowther, 2009, p. 136）。

这种结合由**非共价相互作用**介导，包括氢键、静电键、范德华力和疏水相互作用，并由**平衡解离常数（K<sub>D</sub>）**来定义。

### avidity 是功能性亲和力

亲合力即 functional affinity，指的是与抗原的整体结合能。它表示一群结合到不同抗原位点的抗体各自亲和力的总和所对应的平均结合能（Crowther, 2009, p. 130）；也可以看作血清中所含异质性抗体与各种抗原位点（epitopes）之间所有不同亲和力的总和（Crowther, 2009, p. 137）。

抗体在每个结合位点上总结合强度的量度即为 avidity，亦称 functional affinity。它受三个因素影响：1) the binding affinity，2) valency，3) the structural arrangement of the antibody and antigen in question。

### 血清水平的亲合力会随稀释而改变

一个容易被忽略的推论是：血清的亲合力在稀释时可能发生变化，因为操作者可能把某些抗体群体稀释掉（Crowther, 2009, p. 137）。

具体情形是：血清中可能含有**少量对某一复杂抗原高亲和力**的抗体，以及**大量低亲和力**抗体。在血清**没有被大幅稀释**的免疫分析条件下，高亲和力与低亲和力抗体竞争抗原位点，**高亲和力抗体会优先反应**；一旦稀释，高亲和力抗体的浓度被降到只留下低亲和力抗体为止。

这类问题在用免疫分析**比较不同抗血清与抗原的差异反应性**时尤其重要：由于异质性抗体群体的动力学（各抗体分子的相对浓度与亲和力），任何血清的稀释都可能影响其区分抗原的能力。

## 免疫应答产生的是异质性多克隆抗体

应对抗原刺激产生的抗体是多克隆抗体，且抗体类型并不仅限于 IgG；抗体类型产生的时间顺序见下图（Crowther, 2009, p. 135）。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

## 免疫方式如何决定检测对象

免疫途径决定抗体的组成，也决定后续应当选择什么样的检测读数。

被动免疫（passive immunization）是直接注射中和抗体；主动免疫（active immunization）则是接种抗原、由机体产生保护性抗体。

疫苗的注射方式为 sc-皮下注射或 im-肌内注射；这种方式可以诱导产生多种抗体类型-isotype。因此必须考虑：是用总抗体检测、isotype-specific assay，还是检测抗原清除，来评估疫苗接种效果。

口服或吸入免疫的情形下，问题更具体：免疫分析工作者必须判断，针对同型抗体（尤其是 IgA）的检测，是否比总抗体检测更能揭示疫苗接种带来的获益（“whether an assay for isotype-specific antibodies, notably IgA, may provide deeper insight into the benefits of vaccination than an assay for total antibody”，Crowther, 2009, p. 140）。

## 这些前提对免疫分析设计意味着什么

把上面几条并起来看，可以得到几个直接约束实验设计的结论：

- 用球形表面积除以 20nm^2 得到的表位数只是理论上限，其前提（整个表面均具抗原性、分子最大结合）在真实体系中很少成立，不能当作实测值使用。
- affinity 与 avidity 不可互换：前者是单个 epitope–paratope 位点的强度、由 K<sub>D</sub> 定义；后者是整体结合能，还受 valency 与抗体—抗原结构排布影响。
- 血清或抗体的亲合力会随稀释而变，因此涉及不同抗血清比较、或需要区分抗原差异的实验，必须把稀释方案本身当作变量来控制。
- 免疫途径（sc/im 与口服/吸入）与由此产生的 isotype 组成，决定了总抗体检测、isotype-specific assay 与抗原清除检测之间如何取舍。

这些结论的适用边界也很清楚：它们描述的是多克隆、异质性抗体体系的行为，对单克隆抗体的单一位点结合只能取其中 affinity 那一部分；至于在具体体系里表位实际有多少、稀释在什么区间开始改变亲合力，仍需要各自用滴定数据来确认。