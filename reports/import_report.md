# 导入报告

- 执行时间：2026-12-08
- 数据来源：用户提供的压缩包 `高数线代刷题.rar`（RAR5，2.7 MB）
- 目标仓库：`14471080/math2-question-bank`（public，分支 `main`）

## 一、压缩包与读取情况

| 项目 | 数量 |
| --- | --- |
| 压缩包内文件总数 | 33 |
| 其中 HTML 题库页面 | 12 |
| 其中答案数据 JS | 12 |
| 其中索引页 / 样式 / 脚本 / 字体 | 5 |
| 其中 CSV 核对表 | 1 |
| 其中 PNG 截图 | 3 |
| 成功读取的题库页面 | 12 |
| 无法读取的题库页面 | 0 |

读取方式：每个 `pages/*.html` 内嵌 `<script id="gtiku-data" type="application/json">` 结构，含书 → 章 → 考点 → 题目的完整层级；题目正文以 KaTeX 渲染，原始 LaTeX 保存在每个公式节点的 `data-tex` 属性中，本次直接取 `data-tex` 还原公式（不采用渲染后的 HTML 文本，避免符号丢失）。答案取自 `assets/answers-*.js`（4393 条，覆盖全部题目）。

## 二、题目数量

| 科目 | 题目数 |
| --- | --- |
| 高等数学 | 2858 |
| 线性代数 | 1535 |
| **合计** | **4393** |

| 章节 | 章节代码 | 题目数 | 题号范围 |
| --- | --- | --- | --- |
| 函数、极限与连续 | `GS-JX` | 431 | `GS-JX-0001` – `GS-JX-0431` |
| 一元函数微分学 | `GS-WF` | 549 | `GS-WF-0001` – `GS-WF-0549` |
| 一元函数积分学 | `GS-JF` | 762 | `GS-JF-0001` – `GS-JF-0762` |
| 微分方程 | `GS-FC` | 294 | `GS-FC-0001` – `GS-FC-0294` |
| 中值定理 | `GS-ZZ` | 184 | `GS-ZZ-0001` – `GS-ZZ-0184` |
| 多元函数微分学 | `GS-DY` | 331 | `GS-DY-0001` – `GS-DY-0331` |
| 二重积分 | `GS-EJ` | 307 | `GS-EJ-0001` – `GS-EJ-0307` |
| 行列式 | `XD-HLS` | 192 | `XD-HLS-0001` – `XD-HLS-0192` |
| 矩阵 | `XD-JZ` | 277 | `XD-JZ-0001` – `XD-JZ-0277` |
| 向量与方程组 | `XD-XL` | 451 | `XD-XL-0001` – `XD-XL-0451` |
| 特征值与相似 | `XD-TZZ` | 357 | `XD-TZZ-0001` – `XD-TZZ-0357` |
| 二次型 | `XD-ECX` | 258 | `XD-ECX-0001` – `XD-ECX-0258` |

## 三、字段完整度

| 项目 | 数量 | 说明 |
| --- | --- | --- |
| 有答案 | 4393 | 全部题目均有答案（含“题干有误”等原资料结论） |
| 有解析 | 0 | 压缩包内只有答案数据，未收录解析文本，统一写“原资料未提供” |
| 有选项 | 1601 | 选择题保留 A/B/C/D 选项，无选项题目不生成“选项”小节 |
| 缺题干 | 0 | — |
| 缺选项（应为选择题但无选项） | 0 | 选择题全部含选项 |
| 缺答案 | 0 | — |
| 缺解析 | 4393 | 全部 |
| 待核验 | 132 | 含内嵌图片 37、原资料标注有误 8、备注 17、选项未结构化 79，见 reports/suspicious_items.md |
| 疑似重复（超额条目） | 12 | 共 12 组，保留全部并在报告中登记 |

题型分布（按结构推断，非原资料标注）：选择题 1601、填空题 1120、证明题 338、其余解答题 1334。

## 四、关于压缩包内的 `题目核对表.csv`

该文件共 972 行（数二真题 2000 年起的核对清单），字段为 `id,year,source,no,type,line,chapter,point,topic,answer,has_solution,has_figure,answer_check,stem_check,solution_choice,flags,stem`。
它只有题干与答案、没有选项文本与解析文本，且其题干 LaTeX 与讲义页面为两套渲染管线（按首 25 个汉字比对，仅约 208 条能与讲义题目对应）。
本次**不把它作为独立题库导入**，以免与讲义题库产生 972 条同题不同源的重复记录；它已用于交叉核对章节归属与答案，核对结论记录在本报告中。若需要，可在下一轮把它作为"真题年份索引"单独成节导入。

## 五、本次创建/修改的 GitHub 文件

| 文件 | 大小 |
| --- | --- |
| `all_questions_part_01.md` | 388.9 KB |
| `all_questions_part_02.md` | 388.6 KB |
| `all_questions_part_03.md` | 388.6 KB |
| `all_questions_part_04.md` | 388.7 KB |
| `all_questions_part_05.md` | 388.2 KB |
| `all_questions_part_06.md` | 388.6 KB |
| `all_questions_part_07.md` | 388.4 KB |
| `all_questions_part_08.md` | 385.7 KB |
| `calculus/01-function-limit-continuity.md` | 289.4 KB |
| `calculus/02-differential-calculus.md` | 367.0 KB |
| `calculus/03-integral-calculus-part-01.md` | 259.7 KB |
| `calculus/03-integral-calculus-part-02.md` | 259.6 KB |
| `calculus/04-differential-equations.md` | 197.1 KB |
| `calculus/05-mean-value-theorems.md` | 120.4 KB |
| `calculus/06-multivariable-calculus.md` | 233.5 KB |
| `calculus/07-double-integrals.md` | 203.9 KB |
| `calculus/index.md` | 2.3 KB |
| `linear_algebra/01-determinant.md` | 128.6 KB |
| `linear_algebra/02-matrix.md` | 193.6 KB |
| `linear_algebra/03-vector-and-linear-equations.md` | 382.3 KB |
| `linear_algebra/04-eigenvalues.md` | 275.8 KB |
| `linear_algebra/05-quadratic-form.md` | 197.1 KB |
| `linear_algebra/index.md` | 1.4 KB |
| `reports/suspicious_items.md` | 14.8 KB |

## 六、无法处理的文件及原因

- `assets/katex.min.js`、`assets/katex.css`、`assets/app.js`、`assets/app.css`：页面渲染资源，与题库内容无关，未上传。
- `index.html`：目录页，其书目清单已转录进 README 与 manifest，未上传。
- `Snipaste_2026-12-07_23-40-58.png` 等 3 张截图：纸质书目录页截图，仅用于确认章节结构，未上传。
- 题目内 44 处 base64 内嵌图片（37 道题）：GitHub MCP 的写入接口只接受文本内容，二进制无法安全写入；已在题目原位置标注【待核验】并登记在 suspicious_items.md，可对照原页面 `pages/<书名>.html` 核对。

## 七、校验结果

- 固定 ID 唯一性：4393 个 ID，无重复。
- 各文件题数与 manifest/README 一致性：一致（逐章核对）。
- manifest.json：JSON 语法校验通过。
- 文件体积：单文件最大 389 KB，均小于 500 KB（超出者已按顺序分卷）。
- 公式：全部由 `data-tex` 原始 LaTeX 还原，未使用图片替代可转换公式；`$` 配对已逐题检查。

## 八、增量更新约定

1. 再次导入前先读 `manifest.json` 与各章节文件，收集已有固定 ID。
2. 以「章节 + 原始题号 + 题干特征」三元组判定是否为已有题目；命中则原地更新内容，ID 不变。
3. 新题追加到对应章节文件末尾，ID 顺延，不重排、不回收旧号。
4. 每次更新后重算 manifest.json、README.md、all_questions_part_*.md 与本报告。

