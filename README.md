# 考研数学二 题库（高等数学 + 线性代数）

面向机器读取的纯文本题库：**无 JavaScript、无动态渲染、无第三方接口**，全部内容为 UTF-8 Markdown 与 JSON。既可经 `raw.githubusercontent.com` 直接读取，也可经 GitHub Pages 静态直链在浏览器中直接查看正文。

- 仓库：`14471080/math2-question-bank`　分支：`main`　公开仓库：是
- 最近更新：2026-12-08
- 题目总数：**4393**（高等数学 2858 / 线性代数 1535）
- 章节数：12 个（高等数学 7 / 线性代数 5）
- 待核验题目：132 条（明细见 [reports/suspicious_items.md](reports/suspicious_items.md)）

> 说明：压缩包内只有答案、没有解析文本，因此每题的“解析”小节统一为“原资料未提供”，未做任何补写。

## 零、静态直链（浏览器直接看正文）

**当前状态：GitHub Pages 站点需要仓库管理员开启一次**（Settings → Pages → Build and deployment → Source 选 “Deploy from a branch”，Branch 选 `main`、目录选 `/ (root)`，保存）。仓库内容、`.nojekyll` 已按根目录发布的要求准备好，开启后下面的 github.io 直链立即生效。
开启前可用的等效 HTTPS 直链（jsDelivr 直接取仓库原文，无需登录、无 JavaScript、`.md` 返回 text/plain、`.json` 返回 application/json）：
- 前缀：`https://cdn.jsdelivr.net/gh/14471080/math2-question-bank@main/`
- 例：`https://cdn.jsdelivr.net/gh/14471080/math2-question-bank@main/manifest.json`、`…@main/calculus/index.md`

开启 Pages 后的直链（域名 `https://14471080.github.io/math2-question-bank/`）：
- 首页：https://14471080.github.io/math2-question-bank/
- manifest：https://14471080.github.io/math2-question-bank/manifest.json
- 高等数学目录：https://14471080.github.io/math2-question-bank/calculus/index.md
- 线性代数目录：https://14471080.github.io/math2-question-bank/linear_algebra/index.md
- 报告：…/reports/import_report.md 、 …/reports/suspicious_items.md 、 …/reports/verification_csv_assessment.md
- 合并版：…/all_questions_part_01.md … `all_questions_part_08.md`

`raw.githubusercontent.com` 链接始终有效；三种入口内容一致。匿名访问测试明细见 [reports/pages_verification.md](reports/pages_verification.md)。

## 零之一、默认刷题排除范围

`manifest.json` 的 `excluded_from_practice` 列出 37 个题号：这些题原题含内嵌图片，纯文本无法还原，标注 `状态：待核验`、`可用于刷题：否`。
默认抽题必须跳过；仅当用户明确要求查看待核验题时才返回。逐题原因与来源位置见 [reports/suspicious_items.md](reports/suspicious_items.md)。

## 一、高等数学（2858 题）

| 章节 | 章节代码 | 题目数 | 待核验 | Markdown | Raw |
| --- | --- | --- | --- | --- | --- |
| 函数、极限与连续 | `GS-JX` | 431 | 0 | [calculus/01-function-limit-continuity.md](calculus/01-function-limit-continuity.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/01-function-limit-continuity.md) |
| 一元函数微分学 | `GS-WF` | 549 | 12 | [calculus/02-differential-calculus.md](calculus/02-differential-calculus.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/02-differential-calculus.md) |
| 一元函数积分学（分卷 1/2） | `GS-JF` | 388 | 24 | [calculus/03-integral-calculus-part-01.md](calculus/03-integral-calculus-part-01.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/03-integral-calculus-part-01.md) |
| 一元函数积分学（分卷 2/2） | `GS-JF` | 374 | 24 | [calculus/03-integral-calculus-part-02.md](calculus/03-integral-calculus-part-02.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/03-integral-calculus-part-02.md) |
| 微分方程 | `GS-FC` | 294 | 2 | [calculus/04-differential-equations.md](calculus/04-differential-equations.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/04-differential-equations.md) |
| 中值定理 | `GS-ZZ` | 184 | 6 | [calculus/05-mean-value-theorems.md](calculus/05-mean-value-theorems.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/05-mean-value-theorems.md) |
| 多元函数微分学 | `GS-DY` | 331 | 0 | [calculus/06-multivariable-calculus.md](calculus/06-multivariable-calculus.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/06-multivariable-calculus.md) |
| 二重积分 | `GS-EJ` | 307 | 8 | [calculus/07-double-integrals.md](calculus/07-double-integrals.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/07-double-integrals.md) |

科目目录：[calculus/index.md](calculus/index.md)　Raw：https://raw.githubusercontent.com/14471080/math2-question-bank/main/calculus/index.md

## 二、线性代数（1535 题）

| 章节 | 章节代码 | 题目数 | 待核验 | Markdown | Raw |
| --- | --- | --- | --- | --- | --- |
| 行列式 | `XD-HLS` | 192 | 6 | [linear_algebra/01-determinant.md](linear_algebra/01-determinant.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/01-determinant.md) |
| 矩阵 | `XD-JZ` | 277 | 24 | [linear_algebra/02-matrix.md](linear_algebra/02-matrix.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/02-matrix.md) |
| 向量与方程组 | `XD-XL` | 451 | 24 | [linear_algebra/03-vector-and-linear-equations.md](linear_algebra/03-vector-and-linear-equations.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/03-vector-and-linear-equations.md) |
| 特征值与相似 | `XD-TZZ` | 357 | 17 | [linear_algebra/04-eigenvalues.md](linear_algebra/04-eigenvalues.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/04-eigenvalues.md) |
| 二次型 | `XD-ECX` | 258 | 9 | [linear_algebra/05-quadratic-form.md](linear_algebra/05-quadratic-form.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/05-quadratic-form.md) |

科目目录：[linear_algebra/index.md](linear_algebra/index.md)　Raw：https://raw.githubusercontent.com/14471080/math2-question-bank/main/linear_algebra/index.md

## 三、全库合并版

按“先高等数学、后线性代数”的固定顺序合并，共 8 卷，每卷 < 400 KB：

| 卷 | 题号范围 | 题数 | 文件 | Raw |
| --- | --- | --- | --- | --- |
| 1/8 | `GS-JX-0001` – `GS-WF-0141` | 572 | [all_questions_part_01.md](all_questions_part_01.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_01.md) |
| 2/8 | `GS-WF-0142` – `GS-JF-0170` | 578 | [all_questions_part_02.md](all_questions_part_02.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_02.md) |
| 3/8 | `GS-JF-0171` – `GS-JF-0745` | 575 | [all_questions_part_03.md](all_questions_part_03.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_03.md) |
| 4/8 | `GS-JF-0746` – `GS-DY-0077` | 572 | [all_questions_part_04.md](all_questions_part_04.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_04.md) |
| 5/8 | `GS-DY-0078` – `XD-HLS-0015` | 576 | [all_questions_part_05.md](all_questions_part_05.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_05.md) |
| 6/8 | `XD-HLS-0016` – `XD-XL-0087` | 541 | [all_questions_part_06.md](all_questions_part_06.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_06.md) |
| 7/8 | `XD-XL-0088` – `XD-TZZ-0118` | 482 | [all_questions_part_07.md](all_questions_part_07.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_07.md) |
| 8/8 | `XD-TZZ-0119` – `XD-ECX-0258` | 497 | [all_questions_part_08.md](all_questions_part_08.md) | [raw](https://raw.githubusercontent.com/14471080/math2-question-bank/main/all_questions_part_08.md) |

## 四、固定题号规则

格式：`<科目代码>-<章节代码>-<四位流水号>`，例如 `GS-DY-0001`、`XD-HLS-0001`。

- 科目代码：`GS` = 高等数学，`XD` = 线性代数。
- 流水号在章节内从 0001 连续递增，按原书“章 → 考点 → 题号”的固有顺序编号。
- 一道题只对应一个固定 ID；后续更新内容不改 ID，新题只在章节末尾追加。
- 原书的原始题号（如 `01.01.03`）保留在每题“原始题号”字段，可与固定 ID 互查。

完整章节代码映射表：

| 科目 | 章节 | 章节代码 | 对应原书 | 题目数 |
| --- | --- | --- | --- | --- |
| 高等数学 | 函数、极限与连续 | `GS-JX` | 压缩包 `pages/1函数极限与连续.html`（14 章 / 84 考点） | 431 |
| 高等数学 | 一元函数微分学 | `GS-WF` | 压缩包 `pages/2一元函数微分学.html`（21 章 / 98 考点） | 549 |
| 高等数学 | 一元函数积分学 | `GS-JF` | 压缩包 `pages/3一元函数积分学.html`（22 章 / 110 考点） | 762 |
| 高等数学 | 微分方程 | `GS-FC` | 压缩包 `pages/4微分方程.html`（16 章 / 91 考点） | 294 |
| 高等数学 | 中值定理 | `GS-ZZ` | 压缩包 `pages/5中值定理.html`（14 章 / 67 考点） | 184 |
| 高等数学 | 多元函数微分学 | `GS-DY` | 压缩包 `pages/6多元函数微分学.html`（15 章 / 77 考点） | 331 |
| 高等数学 | 二重积分 | `GS-EJ` | 压缩包 `pages/7二重积分.html`（13 章 / 63 考点） | 307 |
| 线性代数 | 行列式 | `XD-HLS` | 压缩包 `pages/线代第一章_行列式.html`（11 章 / 46 考点） | 192 |
| 线性代数 | 矩阵 | `XD-JZ` | 压缩包 `pages/线代第二章_矩阵.html`（15 章 / 62 考点） | 277 |
| 线性代数 | 向量与方程组 | `XD-XL` | 压缩包 `pages/线代第三章_向量与方程组.html`（18 章 / 75 考点） | 451 |
| 线性代数 | 特征值与相似 | `XD-TZZ` | 压缩包 `pages/线代第四章_特征值与相似.html`（18 章 / 63 考点） | 357 |
| 线性代数 | 二次型 | `XD-ECX` | 压缩包 `pages/线代第五章_二次型.html`（19 章 / 58 考点） | 258 |

注：原书线性代数第三章把“向量”与“线性方程组”合为一章，故此处章节代码为 `XD-XL`（未拆成两个章节代码）；原书另有“微分方程”“中值定理”两个独立分册，已按实际内容单列章节，未强行并入其他章。

## 五、单题格式

````markdown
## GS-DY-0001

**科目：** 高等数学  
**章节：** 多元函数微分学  
**考点：** 01 函数关系… · 01.01 反解复合关系…  
**原始题号：** 01.01.01  
**题型：** 选择题  
**来源文件：** pages/6多元函数微分学.html（第 1 题，原页面题目 ID q-01-01-01）  
**状态：** 完整

### 题目

…

### 选项

A. …
B. …

### 答案

AC

### 解析

原资料未提供（压缩包内未收录解析文本）

---
````

字段说明：无选项的题目不出现“选项”小节；“考点”为在原格式上新增的检索辅助字段，不影响原有字段；`状态` 取值为 `完整` 或 `待核验`（待核验项附原因，且必定同时登记在 suspicious_items.md）。

## 六、待核验与可信度

- 待核验 132 条：含内嵌图片 37 条（图形无法文本化）、原资料标注题干有误 8 条、原资料备注 17 条。
- 疑似重复 12 组（12 条超额），全部保留并登记，未删除任何题目。
- 公式转换只使用原数据里的 `data-tex`，未凭渲染结果反推，也未用图片替代公式。

## 七、给 Microsoft Copilot 的推荐读取顺序

1. 先读 `manifest.json`（https://raw.githubusercontent.com/14471080/math2-question-bank/main/manifest.json）拿到全部章节、题数与 Raw 链接；
2. 再按科目/章节读对应 Markdown（`calculus/*.md` 或 `linear_algebra/*.md`，或先读 `calculus/index.md`、`linear_algebra/index.md`）；
3. 需要全库检索时读 `all_questions_part_01.md` … `all_questions_part_08.md`（共 8 卷）；
4. 遇到 `**状态：** 待核验` 的题目，**不得自行补全**，必须提示用户核对原资料（`reports/suspicious_items.md` 给出了原因与来源位置）。

## 八、增量更新规则

1. 先读现有 `manifest.json` 与全部固定 ID；
2. 用「章节 + 原始题号 + 题干特征」判断是否已有题目；
3. 已有题目只更新内容，不换 ID；新题在章节末尾追加新 ID；
4. 不因排序变化重编全部题目，保留 Git 历史；
5. 同步更新 `manifest.json`、`README.md`、`all_questions_part_*.md` 与 `reports/import_report.md`。

## 九、报告

- [reports/import_report.md](reports/import_report.md)　Raw：https://raw.githubusercontent.com/14471080/math2-question-bank/main/reports/import_report.md
- [reports/suspicious_items.md](reports/suspicious_items.md)　Raw：https://raw.githubusercontent.com/14471080/math2-question-bank/main/reports/suspicious_items.md
- [reports/verification_csv_assessment.md](reports/verification_csv_assessment.md)　Raw：https://raw.githubusercontent.com/14471080/math2-question-bank/main/reports/verification_csv_assessment.md

