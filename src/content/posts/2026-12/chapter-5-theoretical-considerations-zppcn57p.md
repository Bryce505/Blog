---
draft: true
reviewNotes:
  - "正文过短: 2604/13096=20% < 40%"
  - "1 张图没取到，正文里留着「图片暂缺」占位"
  - "减法模式下篇幅 2,662 字符（原文 16,470，比例 16%）超出 9,058～15,646 字符的区间"
title: "ELISA 的理论基础：抗原特性、亲和力与亲合力、免疫应答测定"
date: 2026-12-22
category: "02分子表征"
primaryTag: "02分子表征/相互作用/亲和力Affinity"
description: "本文整理 ELISA 检测赖以成立的理论前提：抗原自身的理化特性如何决定可结合位点数，一对抗原—抗体界面所涉及的基本术语，抗体亲和力与亲合力的区别，以及抗血清稀释对免疫功能的影响。最后归到免疫与疫苗接种后抗体应答的检测设计，说明抗体类型的多样性为什么会直接影响选用总抗体检测还是 "
tags:
  - "02分子表征/相互作用/亲和力Affinity"
sourceNotes:
  - "Analytical technology/ELISA Assay/Chapter-5-Theoretical-Considerations-ZPPCN57P.md"
---

本文整理 ELISA 检测赖以成立的理论前提：抗原自身的理化特性如何决定可结合位点数，一对抗原—抗体界面所涉及的基本术语，抗体亲和力与亲合力的区别，以及抗血清稀释对免疫功能的影响。最后归到免疫与疫苗接种后抗体应答的检测设计，说明抗体类型的多样性为什么会直接影响选用总抗体检测还是 isotype-specific 检测。

## 抗原大小决定可结合位点数，但表面积估算有前提

分子越大，其复杂性也就越高。Fab结合的面积大概是20nm^2，也就是epitope的表面积；通过计算分子的球形表面积，再把表面积除以20，可以获得Fab结合位点的最大数量；

以完整球形表面积做除法得到的上限，前提是整个表面都具有抗原性、且分子以最大数量结合，而前者很少成立[依据 1]。

这一估算的用处是把“表面”变成一个可计算的量：据此可以计算饱和任意抗原分子所需的抗体量，或测定抗体附着量随可用表面变化的函数关系[依据 2]。

## 抗原—抗体界面的几个基本术语

- **epitope**：antigenic site，即抗原表位，抗体实际识别的那部分结构。
- **epitype**：抗原上由一组化学结构高度相关的抗体所界定的区域；这类抗体（例如 overlapping 或 interrelated epitopes 的 mAb）识别的是同一抗原位点附近略有差异的特异性[依据 3]。
- **paratope**：抗体上结合抗原表位的部分。
- **affinity**：抗原 epitope 与抗体 paratope 在**单个**结合位点上的相互作用强度，由氢键、静电作用、范德华力与疏水相互作用等非共价相互作用介导，用平衡解离常数 K_D 定义[依据 1]。

## affinity 与 avidity：单点结合能 vs. 整体功能亲和力

两者的区别在于计量单位是「一个位点」还是「整个分子」。affinity 指的是抗体分子与单个抗原决定簇之间的结合能[依据 4]；avidity（又称 functional affinity）则是抗体在所有结合位点上总结合强度的度量，反映的是它与整个抗原之间的总体结合能。avidity 由三个因素决定：1) the binding affinity, 2) valency, 3) the structural arrangement of the antibody and antigen in question.

对多克隆血清而言，avidity 还可以理解为血清中异质抗体与各种抗原表位之间所有不同亲和力的总和[依据 5]。

## 稀释会改变血清的 avidity，也会改变其抗原鉴别能力

需要认识到，血清的 avidity 在稀释时可能发生变化，因为操作者可能在稀释过程中除掉了某些抗体群[依据 6]。

典型情形是：血清中既有少量针对某一复杂抗原的高亲和力抗体，又有大量低亲和力抗体。在免疫测定条件下，若该血清**未经大幅稀释**，两类抗体竞争抗原位点，高亲和力抗体优先反应；一旦稀释，高亲和力抗体的浓度被稀释，最终剩下的只是低亲和力抗体。当用免疫测定比较不同抗血清与抗原的差异活性时，这类问题尤为关键——任何血清的稀释都可能影响其鉴别抗原的能力，原因正是异质性抗体群中相对浓度与各自亲和力的动态关系[依据 7]。

## 免疫与疫苗接种后的抗体应答：检测对象的选择

抗原刺激机体产生的抗体是多克隆的，并且抗体类型并不仅限于 IgG；各类抗体产生的时间顺序见下图。

*[图片暂缺]*<!--missing-image: TMX6RAKJ.png|-->

被动免疫（passive immunization）是直接给予中和抗体；主动免疫（active immunization）则是接种抗原，使机体自行产生保护性抗体。

就接种途径而言，sc（皮下注射）或 im（肌内注射）可诱导产生多种抗体类型（isotype），因此必须判断究竟用总抗体检测、isotype-specific assay，还是检测抗原清除来评估疫苗接种效果。对于口服或吸入免疫，免疫分析人员还必须决定：同型特异性抗体（尤其是 IgA）的检测，是否比总抗体检测更能反映疫苗接种带来的获益[依据 8]。

## 依据与出处

1. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：以整个球形表面积除以 Fab 结合面积来计算位点数，其前提是整个表面均具抗原性且分子最大结合，而前者很少成立。
2. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：此类计算可用于估算饱和某抗原所需的抗体量，或测定抗体附着量随可用表面的变化。
3. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：epitype 是由一组识别高度相似化学结构的抗体所界定的抗原区域，可视为同一抗原位点上特异性略有差异的抗体所识别的区域。
4. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：抗体分子与一个抗原决定簇之间的结合能称为 affinity。
5. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：血清的 avidity 可视为血清中异质抗体与各抗原表位之间所有不同亲和力的总和。
6. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：血清的 avidity 会随稀释而改变，因为稀释可能去除某些抗体群。
7. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：少量高亲和力抗体与大量低亲和力抗体共存时，稀释程度不同会改变两者对抗原位点的竞争结果，进而影响血清鉴别抗原的能力。
8. 笔记：`Chapter-5-Theoretical-Considerations-ZPPCN57P` —— 引用要点：免疫分析人员须判断 isotype-specific（尤其 IgA）抗体检测能否比总抗体检测提供更深入的疫苗接种获益信息。