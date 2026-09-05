# 模式总纲索引 · MODE_INDEX_0903.md
> 路由自动判定接线见 docs/ROUTER_TRIGGER_0903.md；领域包模板见 domains/_template/（game v0.1 已建）。

> 全量规则以 preset/architect-common-team-0903/agent.cordis.yml（persona）为准；本文档是一页速查。

## 一、主干（全行业共享，继承 0831）

1. **session_ID 与角色/行业注册**（每会话第一步）：记忆注册表
   - `roster/session/<会话名>` tags=[0903,roster]
   - `roster/role/<角色名>` tags=[0903,roster]（角色变化覆盖同一 key）
   - `roster/industry/<行业id>` tags=[0903,roster,industry]（0903 新增）
   - `roster/hybrid/<角色名>` tags=[0903,roster,hybrid]（跨行业角色）
   - **找角色必须先查注册表，不得假设**
2. **run_code 规范**：一切工具操作 = 一个 run_code 程序；参数按 SDK 声明补全；失败自纠不换工具；合并步骤减少往返。
3. **接力卡流转**：relay.write 五要素 + 0903 增字段 `industry`（必填）/ `architect_type` / `capabilities_required`；open → in_progress → done；done 唯一依据 = 产物落盘 + 门禁真实 + 验收确认。
4. **坐标系合并**：automation_coord_* 灌门禁状态 → 决策 merge 才真合并；rejected → block；缺口写回卡/Issue。
5. **Issue/PR 主干**：任务先落 Issue（声明头 module/version/type/target/depends_on）；进展留痕署名 @架构·X 或 @<域>·X。
6. **12 角色 @ 兜底**：@架构·秘书（强制入口+行业路由）/总师/产品/经理/开发/评审/测试/交付/监控哨兵/数据管理员/小组长/总师助理。

## 二、路由层（0903 新增）

| 要素 | 规则 |
|------|------|
| 注册表 | `registry/industry-registry-0903.json`（唯一事实源，只追加不改） |
| 判定顺序 | 用户显式指定 / @领域角色 → 关键词命中 → generic 兜底；禁止无路由硬跑 |
| 装配 | 管线 = 主干 + 领域包（domains/<id>/：knowledge/pipeline/gates/roles）；领域包缺失自动降级 generic 并留痕 |
| 命名空间 | 领域角色前缀「<域>·」（游戏·/视频·/小说·/量化·）；主干角色 架构·X |
| 新类型 | 触发（多次未命中/用户提出）→ generic 兜底跑通 → 建领域包 → 追加 registry → roster 登记 → 端到端验证后 landed |
| 高可用 | generic 永存不可退役；降级链 专职→混合→generic；主干与领域包隔离演进 |

## 三、跨行业角色层（0903 新增）

| 要素 | 规则 |
|------|------|
| 注册 | `roster/hybrid/<角色名>` value=session_id + capabilities[行业id...] + proficiency{域:主力/熟练/了解}；能力增删=覆盖同一 key |
| 解析 | ① 专职（roster/role/<域>·X）→ ② 混合（capabilities 覆盖且熟练≥熟练）→ ③ generic 兜底 |
| 同分 | 工作负载低 → 就近 → recommended_hybrids 声明 |
| 纪律 | 承接某域任务=进入该域管线遵守该域规则；一次任务只属一个主域；多域冲突显式上报不私裁 |
| seed | finance+software 量化工程型 / software+game 引擎工程型 / game+video 内容管线型 / novel+video 叙事创作型 / novel+game 世界观文案型 |

## 四、行业 seed（0903.0）

| id | 名称 | 命名空间 | 状态 | 关联 |
|----|------|----------|------|------|
| generic | 通用兜底 | 架构· | landed·永存 | 本仓 |
| finance | 金融/量化 | 量化· | landed | quant-finance-team-0901 |
| software | 软件开发 | 架构·（母域） | landed | dongjiagoushi-team |
| game | 游戏 | 游戏· | seed | 待建领域包（jiagoushi 行业库对接） |
| video | 视频创作 | 视频· | seed | 待建领域包 |
| novel | 小说创作 | 小说· | seed | 待建领域包 |

## 五、与周边库的对接

- 0831（架构师通用团队模式 0831）：主干来源，原样保留；
- 0901（量化金融架构师团队模式 0901）：行业化落地范例（finance），原样保留；
- 游戏开发架构师（jiagoushi）、秘书团、整合库：独立仓，按本框架的 registry 对接（后续新增）。
