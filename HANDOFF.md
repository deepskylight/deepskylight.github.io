# 公开仓库维护交接单

> 更新：2026-12-31 · 维护：求解造物社  
> 用途：接手公开仓库维护前先读这一页；先读顺序：[文档协作规范](docs/collaboration.md) → [ROADMAP.md](ROADMAP.md) → 本文件。  
> 公开联系：[GitHub Issues](https://github.com/deepskylight/deepskylight.github.io/issues) · QQ **2701927330**（实体版意愿 / 商务 / 授权合作请注明来意）。

## 一、当前公开面（2026-12-31 收口后）

公开仓库只保留三类内容：

1. **原创作品《万象天工》**：v1.6 正式外测版在线试玩页、项目说明。在线试玩免费，是远期实体版的广告牌；首页与说明页均为「线上试玩中，实体版慢慢来」意愿入口（不排期、不定价、不预售）。
2. **共享引擎库开发故事**：`engine-library/index.html` 与 `docs/development-story.md`（作者：答答）。**只讲故事，不公开图纸**。
3. **公开文档与授权模板**：仓库规范、协作规范、发布说明、项目 README 模板、付费授权协议模板、客户交付清单模板、版权声明。

**不公开 / 已清理**：早期非原创同人练习项目、未完成作品、共享引擎库完整主档、编号清单、卡效拆解、教程、源码、沙盘、断言、自动跑局 / 调参脚本与可执行卡表。公开历史已重写为干净基线，旧文件不再从仓库历史提供。

## 二、线上入口

| 入口 | 地址 |
|---|---|
| 仓库 | https://github.com/deepskylight/deepskylight.github.io |
| 站点根（兼容跳转，指向万象天工） | https://deepskylight.github.io/ |
| O04《万象天工》在线试玩 | https://deepskylight.github.io/projects/wanxiang-tiangong/ |
| 共享引擎库 · 开发故事 | https://deepskylight.github.io/engine-library/ |
| GitHub Actions 运行记录 | https://github.com/deepskylight/deepskylight.github.io/actions |

## 三、关键文件

| 文件 / 目录 | 作用 |
|---|---|
| `README.md` | 仓库首页、公开项目、最新动态、公开边界 |
| `LICENSE.md` | 版权与授权声明：免费范围、禁止行为、未公开实现授权边界 |
| `START_HERE.md` | 新手指南：3 分钟路线、仓库地图、常见问题 |
| `ROADMAP.md` | 2027 路线图与验收标准 |
| `HANDOFF.md` | 本交接单 |
| `projects/wanxiang-tiangong/README.md` | O04 项目说明：玩法、版本、实体版意愿入口、更新记录 |
| `projects/wanxiang-tiangong/index.html` | O04 在线试玩页（由 `publish.yml` 自动覆盖，**不要手工改**） |
| `engine-library/index.html` | 共享引擎库 · 开发故事页（静态单文件） |
| `engine-library/README.md` | 故事页说明 |
| `docs/development-story.md` | 开发故事文字版（作者：答答） |
| `docs/engine-library.md` | 共享引擎库对外说明（定位、公开边界、联系） |
| `docs/collaboration.md` | 文档协作规范、唯一事实源、公开红线 |
| `docs/publishing.md` | GitHub Pages 发布说明（当前仅 O04 自动发布） |
| `docs/repository-guide.md` | 仓库结构、分类、维护指南 |
| `docs/project-readme-template.md` | 项目 README 模板 |
| `docs/paid-license-agreement-template.md` | 付费授权协议模板（空白参考） |
| `docs/delivery-checklist.md` | 客户交付清单模板（空白参考） |
| `.github/workflows/publish.yml` | 自动发布 O04 在线试玩页 |

## 四、发布流程（当前仅 O04）

- 发布源与当前地址见 [docs/publishing.md](docs/publishing.md)；`publish.yml` 由 `workflow_dispatch` 或修改该工作流文件触发。
- 公开页是由工作流从 CDN 下载的**去注释压缩发布版**，不可在 GitHub 网页直接手改；改版流程：改本地源 → 生成公开发布版并自测 → 上传换取新地址 → 更新 `publish.yml` 中的下载地址 → 等 Actions 部署 → 核对线上内容。
- 根 `index.html` 只做跳转，不承载游戏逻辑。
- 公开仓库不登记本机绝对路径与内部工作记录；本地源文件与私有主档保留在私有环境。

## 五、下一步

1. **《万象天工》好玩优先**：按玩家反馈修阻断与明显体验问题；维护首页「线上试玩中，实体版慢慢来」入口文案与联系路径（QQ 备注「实体版」 / GitHub Issues 留言）。
2. **实体版观察（慢慢来）**：不设 KPI、不排期；随手记录实体版意愿反馈，等人多了再评估打样、出版 / 发行合作与众筹；只记汇总，不公开个人信息。
3. **对外只讲故事**：共享引擎库不再加回清单、教程、源码或交互索引；新增对外内容先过 [docs/collaboration.md](docs/collaboration.md) 第九节公开红线。
4. **版本记录**：视需要为可试玩版本建立 GitHub Releases 或版本记录。
5. **仓库 About**：GitHub 连接器暂无修改仓库 About 的接口，需手动更新 Description / Website / Topics；建议文案见 [docs/repository-guide.md](docs/repository-guide.md)。

## 六、注意事项

- **公开红线**：未公开实现、内部经验、第三方内容、隐私凭证一律不进公开仓库；拿不准的默认不公开，并先检查 Git 历史会不会残留。
- **对外品牌**：统一署「**求解造物社**」；公开联系为 GitHub Issues 与 QQ **2701927330**；不要提任何旧称。
- **授权口径**：以 [LICENSE.md](LICENSE.md) 为准；付费合作使用两份模板，实际主体、价格、收款账户、违约金等留空按交易填写；模板仅为一般参考，重大交易请律师审核。
- **不手改生成页**：`projects/wanxiang-tiangong/index.html` 由工作流生成。
- **多线协作**：先同步最新 `main`；不擅自 force push / 重写历史；公共文档由仓库 / 文档线统一维护，项目线只改自己项目的 README 并回报变化。
