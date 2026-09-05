# 通用架构师框架（统一框架部分 · 0903）

> 本仓 = 架构师体系的**统一框架单独库**（解耦体系中的「框架库」），内容为「架构师通用团队模式 0903」的框架部分：主干机制 + 行业路由层 + 跨行业角色层。
> 云端仓库：https://cnb.cool/dongdongxiaozu/tongyongyuanjiagoshikuangjia

## 多库解耦布局（各部分独立，单一库）

```
通用架构师框架库（本仓）       ← 统一框架部分：主干机制 + 路由 + 跨行业角色
├── preset/                   模式本体（DSH agent preset：persona 全规则）
├── registry/                 机器可读注册表（行业索引 / 混合角色索引）
├── docs/                     人类可读设计文档
├── domains/                   领域包（_template 模板 + game v0.1 + 待建 industry）
game 行业库（jiagoushi 等，独立仓） ← 游戏开发架构师细分项目，依赖本框架
秘书团项目库（独立仓，待建）       ← 秘书团队项目
整合库（独立仓，待对接）           ← 各部分整合后形成完整体系
```

各部分以**解除耦合**形式出现：框架部分单独一个库，各行业项目各自单独库，整合部分一个库。行业库引用框架库的 registry/docs，不重复实现框架机制；框架库不包含任何行业私有内容（行业差异一律进各自领域包）。

## 本仓内容

| 路径 | 内容 | 说明 |
|------|------|------|
| `preset/architect-common-team-0903/preset.yml` | 模式元数据 | DSH preset 入口（order 6） |
| `preset/architect-common-team-0903/agent.cordis.yml` | 模式本体 | persona 全规则：主干 + 路由层 + 跨行业角色层 |
| `registry/industry-registry-0903.json` | 行业类型注册表 | 机器可读唯一事实源（seed：generic/finance/game/video/novel/software） |
| `registry/hybrid-registry-0903.json` | 跨行业角色注册表 | 混合型人才 schema + 解析顺序 + seed 组合 |
| `docs/ROUTING_LAYER_0903.md` | 路由层设计 | 路由判定 / 管线装配 / 扩展协议 / 高可用 |
| `docs/HYBRID_ROLES_0903.md` | 跨行业角色层设计 | 混合人才注册 / 专职→混合→兜底 / 跨域纪律 |
| `docs/MODE_INDEX_0903.md` | 模式总纲索引 | 一页看懂 0903 全部硬规则 |
| `domains/_template/` | 领域包模板 | 四件套（knowledge/pipeline/gates/roles），新行业拷贝即用 |
| `domains/game/` | 游戏领域包 v0.1 | seed-skeleton，待 jiagoushi 行业库对接迁移 |
| `docs/ROUTER_TRIGGER_0903.md` | 路由自动判定接线 | 事件驱动全自动路由（trigger 规范） |

## 核心信念

1. **不存在「一个通用架构师解决所有行业」**：不同行业（游戏/金融/视频创作/小说创作/软件开发）架构差异大于通用部分；
2. 通用架构师价值 = **维护通用主干 + 持续扩展行业架构师类型 + 路由到匹配管线**；
3. **主干 vs 领域差异**：各行业都要的机制进主干（本仓）；行业特有知识/门禁/管线/角色进该行业领域包（行业库）；
4. **跨行业角色**：一个角色可同时掌握多个行业领域知识（混合型人才），专职 → 混合 → 通用兜底；
5. **新增代替修改**：升级 = 新版本新库，旧版本（0831/0901）原样保留、独立演进。
6. **当前进度**：领域包模板与 game 领域包 v0.1 已入仓；路由自动判定 trigger 规范已定义（ROUTER_TRIGGER_0903.md），待 DSH 侧接线；jiagoushi/秘书团/整合库为后续独立仓对接。

## 协作方式

- 本仓在 CNB 云端协作；本地推送保持同步（本地进度领先云端时按前向推进）；
- 规则随模式走，不写进各项目 AGENTS.md 或聊天；
- 行业库与整合库由本仓 README 与 registry 声明对接关系，各自独立演进。
