# 求解造物社

> 做原创卡牌桌游，也把做游戏的方法沉淀成可复用的开发者工具。

这里是 **求解造物社**的公开橱窗：只放两样东西——原创卡牌桌游《万象天工》的在线试玩页，以及「共享引擎库」的开发故事页。

> **公开联系**：[GitHub Issues](https://github.com/deepskylight/deepskylight.github.io/issues) · QQ **2701927330**（实体版意愿 / 商务 / 授权合作请注明来意；正式授权以书面协议与 GitHub 留痕为准）

> **公开边界先说清楚**：仓库是展示橱窗，不是开发仓库。共享引擎库完整主档、编号清单、卡效拆解、源码、沙盘与实现脚本，以及尚未发布的版本，全部留在私有环境，不随公开仓库发布。在线试玩免费，是远期实体版的广告牌；实体版慢慢来，先积累玩家，不排期、不定价、不预售。

> **第一次来？** 先看 [START_HERE.md](START_HERE.md)——3 分钟逛完工坊、路线和常见问题。

## 快速入口

| 入口 | 说明 |
|---|---|
| [**新手指南**](START_HERE.md) | 第一次来先看这里：3 分钟路线、仓库地图、常见问题 |
| [在线试玩《万象天工》](https://deepskylight.github.io/projects/wanxiang-tiangong/) | 原创卡牌桌游 O04 · v1.6 正式外测版 · 免费在线试玩 · 实体版慢慢来 |
| [共享引擎库 · 开发故事](https://deepskylight.github.io/engine-library/) | 一套桌游引擎的来历，和我们为什么把图纸收起来（[文字版](docs/development-story.md)） |
| [项目说明](projects/wanxiang-tiangong/README.md) | 《万象天工》玩法、版本状态与更新记录 |
| [项目总览](projects/README.md) | 当前公开项目与定位 |
| [版权与授权声明](LICENSE.md) | 免费范围、禁止行为、未公开实现的收费 / 书面授权边界；含协议模板与交付清单 |
| [2027 路线图](ROADMAP.md) | 公开橱窗、试玩体验与玩家积累计划（实体版慢慢来） |
| [文档协作规范](docs/collaboration.md) | 唯一事实源、开工四查、同步清单与公开红线 |
| [发布说明](docs/publishing.md) | GitHub Pages 自动发布机制与纪律 |
| [新线程交接单](HANDOFF.md) | 公开仓库的当前状态、关键文件与维护下一步 |

## 公开项目

| 编号 | 项目 | 定位 | 当前状态 | 入口 |
|---|---|---|---|---|
| O04 | **万象天工** | 求解造物社原创双人卡牌桌游 · 64 张 · 四色三时代 | v1.6 正式外测版 · 在线免费试玩 · 实体版慢慢来 | [在线试玩](https://deepskylight.github.io/projects/wanxiang-tiangong/) · [项目说明](projects/wanxiang-tiangong/README.md) |

## 共享引擎库 · 只讲来历

共享引擎库诞生于《万象天工》的迭代，是工坊做新游戏时共用的规则引擎零件柜。我们只公开它的**开发故事**，不公开引擎编号清单、写卡教程、源码、沙盘与实现脚本。

- 读故事：[开发故事（网页版）](https://deepskylight.github.io/engine-library/) · [开发故事（文字版）](docs/development-story.md)
- 对外说明：[docs/engine-library.md](docs/engine-library.md)
- 作者：**答答** · 出品：**求解造物社**

## 最新动态（2026-12-31）

| 日期 | 进展 |
|---|---|
| 2026-12-31 | **公开面收口**：早期非原创同人练习项目与未完成作品全部下线，公开仓库只保留原创《万象天工》与共享引擎库故事页；公开历史重写为干净基线，旧文件不再从仓库历史提供。 |
| 2026-12-31 | **共享引擎库收束**：对外页面从技术介绍 / 教程改为《给每张牌，造一副能反复用的齿轮》开发故事；详细主档、编号清单、源码、沙盘与实现脚本全部转为私有。 |
| 2026-12-31 | **《万象天工》v1.6**：在线试玩页升级为去注释压缩发布版，首页改「线上试玩中，实体版慢慢来」意愿入口（QQ 备注「实体版」或 GitHub Issues 留言，不排期、不定价、不预售）；牌堆规则 QA、效果文案去歧义、检索后洗牌与「牌堆一览」均已上线；牌堆查看入口收拢到牌桌三个时代格、手牌栏瘦身。 |
| 2026-12-31 | **文档与品牌**：对外统一署「求解造物社」，公开联系为 GitHub Issues 与 QQ 2701927330；补齐文档协作规范、项目模板、发布说明与授权模板。 |

## 仓库结构

```text
.
├── README.md                  # 仓库首页与总导航
├── LICENSE.md                 # 版权与授权声明
├── START_HERE.md              # 新手指南（第一次来先看这里）
├── ROADMAP.md                 # 2027 路线图
├── HANDOFF.md                 # 公开仓库维护交接单
├── index.html                 # 根路径兼容跳转（指向万象天工试玩页）
├── projects/
│   ├── README.md              # 项目总览（当前公开 O04）
│   └── wanxiang-tiangong/     # O04 万象天工（说明 + 在线试玩页）
├── engine-library/            # 共享引擎库 · 开发故事页（静态）
│   ├── index.html
│   └── README.md
├── docs/                      # 跨项目文档
│   ├── development-story.md   # 开发故事文字版（作者：答答）
│   ├── engine-library.md      # 共享引擎库对外说明（只讲故事与边界）
│   ├── repository-guide.md    # 仓库结构与维护指南
│   ├── collaboration.md       # 文档协作规范与公开红线
│   ├── publishing.md          # 发布说明
│   ├── project-readme-template.md
│   ├── paid-license-agreement-template.md
│   └── delivery-checklist.md
└── .github/workflows/
    └── publish.yml            # 自动发布 O04 在线试玩页
```

## 项目标签

`board-game` · `card-game` · `tabletop-games` · `game-design` · `html5-game` · `original-game` · `game-development` · `portfolio`

## 2027 目标

到 2027 年底，把公开仓库整理成**可浏览、可试玩、可授权**的原创桌游橱窗：把《万象天工》打磨得更好玩，积累真实玩家，实体版慢慢来；共享引擎库对外只保留品牌故事，所有硬功夫留在私有主库。详细计划见 [ROADMAP.md](ROADMAP.md)。

---

## 联系与授权

- **QQ**：**2701927330**（实体版意愿 / 商务 / 授权合作请注明来意）
- **GitHub Issues**：https://github.com/deepskylight/deepskylight.github.io/issues （适合公开反馈、授权留痕）
- **授权文件**：[版权与授权声明](LICENSE.md) · [付费授权协议模板](docs/paid-license-agreement-template.md) · [客户交付清单模板](docs/delivery-checklist.md)

---

原创作品与文档版权归「求解造物社」所有；公开边界与授权范围见 [版权与授权声明](LICENSE.md)。共享引擎库完整主档、源码、沙盘与实现脚本保留在私有环境，不随本仓库公开；本仓库不包含任何非原创同人项目的在线成品或源码。
