# 发布说明（GitHub Pages）

> 更新：2026-12-31 · 维护：求解造物社  
> 开工前先读 [文档协作规范](collaboration.md)：发布源、生成物、多线并发各有边界。

## 发布协作纪律

- **只改源，不手改生成物**：`projects/wanxiang-tiangong/index.html` 由 `publish.yml` 生成；不要通过网页或提交直接改这个文件。
- **先同步，再改源**：改 workflow 或发布源前先同步最新 `main`，避免覆盖别的工作线刚推的提交。
- **提交后看运行结果**：推送后在 GitHub Actions 看 workflow 是否成功、Pages 是否部署完成；确认线上页面 200、版本号与内容正确后再写「已发布」。
- **保留旧入口**：根 `index.html` 只负责兼容跳转，不放游戏代码；替换发布源时不删除旧入口。
- **历史重写需明确决定**：不擅自 force push 或重写历史；确需重写时先备份、重写后重新克隆验证，并同步清理文档中的旧 commit 引用。

## 站点入口

- 仓库：`deepskylight/deepskylight.github.io`（公开）
- 站点：`https://deepskylight.github.io/`
- 根 `index.html` 是兼容跳转页，会把旧链接带到：`https://deepskylight.github.io/projects/wanxiang-tiangong/`
- 共享引擎库 · 开发故事页（纯静态，不走自动发布）：`https://deepskylight.github.io/engine-library/`

公开在线入口只有以上页面；早期非原创同人练习项目与未完成作品已下线，不在公开仓库与 Pages 中提供。

## 自动发布流程

### O04 万象天工

文件：`.github/workflows/publish.yml`

触发条件：

- 推送修改 `.github/workflows/publish.yml`（避免普通文档提交反复触发）
- 手动 `workflow_dispatch`

发布对象：

| 项目 | 生成路径 | 当前发布源 |
|---|---|---|
| 万象天工（O04） | `projects/wanxiang-tiangong/index.html` | `https://aka.doubaocdn.com/s/ITDP3KU2wi` |

当前发布源为 **v1.6 正式外测版 · 去注释压缩发布版**（2026-12-31）：
- 首页署名「求解造物社」，公开联系含 GitHub Issues 与 QQ 2701927330；
- 首页为「线上试玩中，实体版慢慢来」意愿入口：线上试玩免费，喜欢可加 QQ 备注「实体版」或到 Issues 留言；只收集意愿，不排期、不定价、不预售；
- 在线试玩内容以可玩、好玩为先：规则书精简、8 套主题＋自定义配色、抽牌跨时代续抽与时代不换先手沿用、牌堆规则 QA、效果文案去歧义、检索后洗牌与「牌堆一览」均已上线；
- 牌堆查看入口收拢到牌桌三个时代格，手牌栏瘦身；开局可设种子（同种子同序）；
- 公开发布版已去除代码注释并压缩格式、清除本机路径痕迹；本地完整可读源文件与构建过程保留在私有环境。

步骤：

1. checkout 仓库。
2. 从发布源下载单文件 HTML 到 `projects/wanxiang-tiangong/index.html`。
3. 若有变化，以 `github-actions[bot]` 提交并推送。

### 更新 O04 的流程

1. 在本地源文件修改并自测（开始新局、牌表、规则、牌堆查看器等）。
2. 生成**公开发布版**（去注释、压缩、清除本机路径，保留玩法与文案），再用无头浏览器复测开局与关键弹窗。
3. 上传公开发布版，获得新地址。
4. 替换 `.github/workflows/publish.yml` 中的下载地址并提交；该变更会触发 Actions 自动更新生成页。
5. 等 Actions 与 Pages 完成，核对线上页面大小、内容与无路径泄漏；同步 `docs/publishing.md`、`HANDOFF.md` 与 `projects/wanxiang-tiangong/README.md`。

## 注意事项

- `projects/wanxiang-tiangong/index.html` 是自动生成物，不要手工编辑。
- 根 `index.html` 只做跳转，不放游戏代码，因此发布工作流不会覆盖根首页。
- 公开仓库不发布非原创同人项目、共享引擎库详细主档、源码、沙盘或实现脚本。
- 新增在线展示页前先过 [docs/collaboration.md](collaboration.md) 第九节公开红线；新工作流确保不会互相覆盖或并发冲突。

## 新增在线项目

1. 在 `projects/<slug>/` 放入 `index.html` 或接入自己的发布流程。
2. 在项目 README 写清在线地址、定位与公开边界。
3. 在根 README 与 `projects/README.md` 更新入口。
4. 若接入独立 workflow，注意多个发布目标不要互相覆盖、避免两个工作流同时推送产生冲突；并同步 `docs/publishing.md`、`HANDOFF.md` 与项目 README。
