# 静态直链匿名访问验证

- 测试时间：2026-12-08（UTC+8）
- 测试方式：`curl -sL`，不带 Cookie、不带 Authorization、不登录 GitHub
- 判定标准：HTTP 200、无需登录、无 JavaScript 动态加载、返回文件正文而非 GitHub 页面或 404 页

## 一、GitHub Pages（github.io）

站点**尚未创建**，因此 `https://14471080.github.io/math2-question-bank/...` 目前一律返回 404。

原因（按实际尝试记录）：

1. 创建 Pages 站点要求调用 `POST /repos/{owner}/{repo}/pages`，该接口需要仓库**管理员（admin）**权限；
2. 当前 GitHub 连接器没有暴露 Pages 相关工具，只能读写文件；
3. 用仓库工作流的 `GITHUB_TOKEN`（已声明 `pages: write`）调用该接口，返回 `403 Resource not accessible by integration`（日志：reports/pages_setup_log.txt）；
4. `actions/configure-pages@v5`（`enablement: true`）同样失败（日志：reports/pages_configure_log.txt）。

仓库侧已按“main 分支根目录”发布要求准备好：全部文件位于根目录、根目录有 `.nojekyll`（关闭 Jekyll 转换，文件按原样静态返回）。管理员在 Settings → Pages 选择 *Deploy from a branch / main / (root)* 保存后，下列地址即生效：

| 目标 | URL |
| --- | --- |
| 首页 | https://14471080.github.io/math2-question-bank/ |
| manifest.json | https://14471080.github.io/math2-question-bank/manifest.json |
| 高数目录 | https://14471080.github.io/math2-question-bank/calculus/index.md |
| 线代目录 | https://14471080.github.io/math2-question-bank/linear_algebra/index.md |
| 章节示例 | …/calculus/06-multivariable-calculus.md 、 …/linear_algebra/03-vector-and-linear-equations.md |

## 二、jsDelivr 镜像（当前即可用）

同一份仓库文件的 HTTPS 直链，匿名可读、无 JS、无跳转门槛。实测：

| 目标 | HTTP | Content-Type | 字节 |
| --- | --- | --- | --- |
| manifest.json | 200 | application/json; charset=utf-8 | 13360 |
| calculus/index.md | 200 | text/plain; charset=utf-8 | 2363 |
| linear_algebra/index.md | 200 | text/plain; charset=utf-8 | 1461 |
| calculus/01-function-limit-continuity.md | 200 | text/plain; charset=utf-8 | 308862 |
| linear_algebra/02-matrix.md | 200 | text/plain; charset=utf-8 | 206304 |

`manifest.json` 经 `json.loads()` 解析通过，`total_questions=4393`、`excluded_from_practice` 37 项。

## 三、结论

- 内容与结构层：已完全具备静态托管条件（根目录、`.nojekyll`、无 JS、纯文本）。
- github.io 域名：仅差管理员在仓库设置里点一次开关，属于权限边界问题，不是文件或配置问题。
- 开关打开后的验证方法：对第一节表格中的地址重复 `curl -sI`，期望 `200` 且 `content-type` 为 `application/json` / `text/plain`。

