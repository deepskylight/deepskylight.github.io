# 仓库结构与维护指南

> 更新：2026-12-31 · 维护：求解造物社  
> 开工前先读 [文档协作规范](collaboration.md)：哪里是事实源、改完同步哪里、公开红线在哪。  
> 新建项目按 [项目 README 模板](project-readme-template.md) 写说明页。

## 仓库使命

公开仓库是求解造物社的**展示橱窗**：只放原创卡牌桌游《万象天工》的在线试玩与说明，以及共享引擎库的开发故事；不承担开发仓库、备份盘或完整作品集归档的职责。

## 目录约定

| 路径 | 用途 | 规则 |
|---|---|---|
| `README.md` | 仓库首页 | 总导航、公开项目表、最新动态、公开边界；新增公开入口必须在这里登记 |
| `LICENSE.md` | 版权与授权声明 | 免费范围、禁止行为、未公开实现的授权边界；修订时同步故事页与说明文档 |
| `START_HERE.md` | 新手指南 | 给第一次来访的人：3 分钟路线、仓库地图、常见问题 |
| `ROADMAP.md` | 2027 路线图 | 阶段任务与验收标准；每月检查一次 |
| `HANDOFF.md` | 公开仓库维护交接单 | 当前公开面、线上入口、关键文件、发布流程与下一步 |
| `index.html` | 根路径兼容入口 | 只做跳转到 `projects/wanxiang-tiangong/`，不直接放游戏逻辑 |
| `projects/README.md` | 项目总览 | 只列公开项目；当前只有 O04《万象天工》 |
| `projects/wanxiang-tiangong/README.md` | O04 项目说明 | 定位、状态、玩法、在线入口、实体版意愿入口、目录说明、更新记录 |
| `projects/wanxiang-tiangong/index.html` | 万象天工在线试玩页 | 由 GitHub Actions 自动生成，**不要手工编辑** |
| `engine-library/index.html` | 共享引擎库 · 开发故事页 | 单文件静态故事页：只讲来历与公开边界，不列编号清单、不公开教程 / 源码 / 沙盘、不做搜索筛选或管理台 |
| `engine-library/README.md` | 故事页说明 | 说明页面定位与公开边界 |
| `docs/development-story.md` | 开发故事文字版 | 作者：答答；共享引擎库对外故事的事实源，更新时同步故事页与 `docs/engine-library.md` |
| `docs/engine-library.md` | 共享引擎库对外说明 | 定位、公开边界、授权合作与联系 |
| `docs/collaboration.md` | 维护与文档协作规范 | 文档地图、开工前四查、同步清单、多线纪律、五行交接与公开红线 |
| `docs/project-readme-template.md` | 项目 README 模板 | 新项目按骨架写；已有项目按字段自检 |
| `docs/publishing.md` | 发布说明 | 当前仅 O04 由 `publish.yml` 自动发布；记录发布源与更新流程 |
| `docs/paid-license-agreement-template.md` | 付费授权协议模板 | 与 `LICENSE.md` 配套的签约参考；空白项按实际交易填写 |
| `docs/delivery-checklist.md` | 客户交付清单模板 | 记录交付物、版本 / SHA-256、授权对应、自检与验收签收 |
| `.github/workflows/publish.yml` | 自动发布流程 | 只发布 O04 在线试玩页；`workflow_dispatch` 或修改本文件时触发 |

## 分类与标签约定

### 仓库内分类

- **原创桌游**：本社原创桌游，按 O 编号管理（当前公开：O04《万象天工》）。
- **开发故事**：共享引擎库的对外故事页与说明（只讲故事，不公开图纸）。
- **文档与授权**：仓库规范、协作规范、发布说明、路线图与授权模板。

> 公开仓库不再收录非原创同人项目、未完成作品或已下线作品；这些内容留在私有环境，不建公开入口、不写进公开导航。

### GitHub Topics 建议

`board-game`、`card-game`、`tabletop-games`、`game-design`、`html5-game`、`original-game`、`game-development`、`portfolio`

### 仓库 About 建议

- **Description**：`求解造物社：原创卡牌桌游《万象天工》在线试玩，以及共享引擎库的开发故事。公开联系 QQ 2701927330。`
- **Website**：`https://deepskylight.github.io/`

## 新增公开项目检查清单

1. 先过公开红线：不是未公开实现、内部经验、第三方内容或隐私凭证。
2. 在 `projects/` 新建小写英文短名文件夹。
3. 按 [项目 README 模板](project-readme-template.md) 写 `README.md`。
4. 在 `projects/README.md` 和根 `README.md` 增加入口，并同步 `ROADMAP.md`、`HANDOFF.md` 等镜像。
5. 若在线可玩：添加 `index.html` 或接入发布流程，并确保不破坏旧入口。
6. 若接入独立 workflow：避免与现有发布目标冲突，先看 [发布说明](publishing.md)。

## 修改原则

- 开工先读 [文档协作规范](collaboration.md)：先确认事实源，再按「改完同步清单」更新镜像；能改旧文档就不新建平级文档。
- 普通改版优先用新增内容或新章节；下线内容必须同时清理公开入口、工作流、导航引用与 Git 历史残留。
- 文档只记日期、版本与稳定链接，不维护易失效的 commit SHA 清单。
- 多线并行：每次先同步最新 `main`；不擅自 force push 或重写历史；公共文档统一维护，不覆盖别线刚推的提交。
- 文档链接使用相对路径；站外链接写完整 `https://` 地址。
- 不把本地绝对路径、内部窗口记录、个人隐私写进公开仓库。
- 自动生成文件不得手工编辑；`projects/wanxiang-tiangong/index.html` 只能由 `publish.yml` 更新。
