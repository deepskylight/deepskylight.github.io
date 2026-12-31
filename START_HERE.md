# 新手指南 · 3 分钟逛完「求解造物社」

> **第一次来？从这里开始。** 不用安装任何东西，打开浏览器就能玩、能看。

## 这是什么仓库

这里是 **求解造物社**的公开橱窗，只做两件事：

1. **放作品**：原创卡牌桌游《万象天工》——免费在线试玩，实体版慢慢来。
2. **讲故事**：共享引擎库的开发故事——它从哪儿来、为什么把详细图纸收起来。

公开联系：[GitHub Issues](https://github.com/deepskylight/deepskylight.github.io/issues) · QQ **2701927330**。

## 最快上手（3 分钟）

| 步骤 | 去哪里 | 看什么 |
|---|---|---|
| 1 · 先玩一局 | [万象天工在线试玩](https://deepskylight.github.io/projects/wanxiang-tiangong/) | 64 张唯一牌 · 四色三时代 · v1.6 正式外测版 · 免费试玩 · 实体版慢慢来 |
| 2 · 听个故事 | [共享引擎库 · 开发故事](https://deepskylight.github.io/engine-library/) | 十多年前的一张牌，怎样长成一座工坊的引擎零件柜；为什么只讲来历、不公开图纸 |
| 3 · 看全貌 | [项目总览](projects/README.md) · [仓库首页](README.md) · [2027 路线图](ROADMAP.md) | 公开了什么、下一步做什么、怎么联系 |

## 三条路线，按你的身份选

### 我是玩家，想找游戏玩

1. 打开 [万象天工](https://deepskylight.github.io/projects/wanxiang-tiangong/) 玩一局；玩完想聊实体版，加 QQ **2701927330** 备注「实体版」，或去 Issues 留一句「想要实体版」；人多了再说印牌的事。
2. 想看看做游戏的人怎么想，读 [开发故事](https://deepskylight.github.io/engine-library/)。
3. 想看规则、版本状态和更新记录，读 [项目说明](projects/wanxiang-tiangong/README.md)。

### 我是开发者 / 设计师，想看做法

1. 先读 [开发故事（文字版）](docs/development-story.md)，了解共享引擎库的来历与公开边界。
2. 看 [项目说明](projects/wanxiang-tiangong/README.md)，了解《万象天工》的玩法与 v1.6 版本要点。
3. 想谈商业授权、定制实现或合作，看 [版权与授权声明](LICENSE.md)、[付费授权协议模板](docs/paid-license-agreement-template.md) 与 [客户交付清单模板](docs/delivery-checklist.md)。
4. 维护者再看 [文档协作规范](docs/collaboration.md)、[发布说明](docs/publishing.md) 与 [交接单](HANDOFF.md)。

### 我只是路过，想快速看明白

按这个顺序看三页就够：

1. 本页；
2. [README.md](README.md)（总导航 + 最新动态）；
3. [项目说明](projects/wanxiang-tiangong/README.md)（《万象天工》是什么）。

## 仓库地图

```text
README.md           总导航、公开项目、最新动态
LICENSE.md          版权与授权声明（免费范围 / 禁止行为 / 未公开实现的授权边界）
START_HERE.md       你正在看的这份新手指南
ROADMAP.md          2027 路线图与验收标准
HANDOFF.md          公开仓库维护交接单
projects/           公开作品目录：当前仅 O04《万象天工》
engine-library/     共享引擎库 · 开发故事页
docs/               跨项目文档：开发故事、引擎说明、仓库规范、文档协作、发布说明与授权模板
```

## 常见问题

**需要安装什么吗？**
不用。在线试玩页和开发故事页都是单文件 HTML，手机或电脑浏览器直接打开。

**《万象天工》在线试玩收费吗？**
不收，免费玩。线上试玩是远期实体版的广告牌——实体版慢慢来，先玩得开心；喜欢就多玩几局，想玩实体版就告诉我们，人多了再说印牌的事。

**为什么共享引擎库只讲一个故事，没有清单和教程？**
因为完整主档、引擎编号清单、卡效拆解、源码、沙盘与实现脚本是工坊的核心资产，已经全部收回私有。公开页面只讲来历与品牌故事，告诉同好这套技术从哪儿来。

**仓库里还有别的作品吗？**
没有。公开橱窗当前只展示原创卡牌桌游《万象天工》。早期非原创同人练习项目与未完成作品均已下线、不再公开，也不在仓库历史中提供。

**我可以把仓库里的试玩页或开发故事搬去商用吗？**
不可以。个人学习、非营利课堂和注明来源的少量引用在 [版权与授权声明](LICENSE.md) 免费范围内；商用、批量搬运、去署名、售卖资料包、去壳转发试玩页或转授权需要另行书面许可。

**发现链接坏了或想提建议？**
欢迎在 [GitHub Issues](https://github.com/deepskylight/deepskylight.github.io/issues) 留言反馈，或加 QQ **2701927330** 直接联系。

## 本指南借鉴了什么

这份入门页参考了常见开源项目的新手文档做法，再按工坊实际情况裁剪：先回答「这是什么、怎么开始、去哪儿求助」，Quick Start 放最前，README 要短、细节放 `docs/`（参考 [Open Source Guides](https://opensource.guide/zh-hans/starting-a-project/) 与 [READMINE 模板](https://github.com/mhucka/readmine) 的常见做法）。
