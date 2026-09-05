# 路由自动判定 trigger 接线规范 · ROUTER_TRIGGER_0903.md

> 模式：架构师通用团队模式 0903
> 待办落地：【行业路由自动判定 trigger】（0903 Issue 验收待接线项）
> 目标：路由判定从「会话内人工/半自动」升级为 **事件驱动全自动**（对齐自动化理想态 L7），
>      任何人不需要在聊天里手动指定行业，也不需要人工看关键词。

## 1. 现状与断点

- 路由判定规则已定义（registry 关键词表 + 优先级），但执行靠「首个接收会话」手动判；
- 断点：接力卡若缺 industry / architect_type 字段，自动派发器无法按行业找专职角色，
  只能全部落到 generic —— 行业化名存实亡。

## 2. 目标链路（全自动）

```
事件源（新接力卡 open / 新 Issue / 入口诉求）
   │
   ▼
① router-dispatch trigger 扫描：relay open 卡缺 industry 字段 或 architect_type=generic
   │
   ▼
② 自动判定（机器可执行，不依赖 LLM 飘移）：
     user_explicit（卡 input_context/note 含显式行业声明） → 直接取
     at_domain_role（assignee_role 命中 <域>· 前缀）→ 由前缀推导
     keywords_hit（registry.industries[].keywords 命中 input_context）→ 取第一命中
     未命中 → generic（兜底，永续可用）
   │
   ▼
③ relay_update 回填：industry / architect_type 字段
   │
   ▼
④ 既有 team-relay-dispatch trigger 按 assignee_role 查 roster（专职 → hybrid → generic）投递
   │
   ▼
⑤ 坐标系：该行业门禁组（domains/<id>/gates.md）随任务灌状态
```

## 3. 判定规则（机器可执行，与 registry 强一致）

| 优先级 | 信号 | 判定方式 | 产物 |
|--------|------|----------|------|
| 1 | 显式行业声明 | 卡 input_context/note 命中 `industry=<id>` 或「行业：<名>」 | 取该 id |
| 2 | 类型化角色前缀 | assignee_role 匹配 `^<域>·`（如 游戏·/量化·） | 前缀 → industry |
| 3 | 关键词命中 | input_context 分词命中 registry.industries[].keywords | 第一命中 + note 标注歧义 |
| 4 | 兜底 | 以上全未命中 | generic（永续） |

约束：
- **歧义**：多类型同时命中 → 取第一命中，note 追加「route:ambiguous=[id1,id2]」供确认，不 block；
- **禁止改写**：已带 industry 字段的卡不重复判定（幂等，gid 稳定）；
- **降级**：行业领域包缺失（domains/<id>/ 不存在）→ 判定结果仍写 industry，但 architect_type 回写 generic 并 note 追加「route:degraded=domain_missing」，保证任务不断链；
- **混合任务**：卡带 capabilities_required → 判定结果保持不变，投递走 hybrid 解析顺序。

## 4. 接线实现建议（DSH trigger 形态，与 0831/0903 派发器同构）

在 DSH automation 配置中注册一个定时 trigger（复用 0831 relay-dispatch 的骨架），
事件循环伪实现（实现语言随意，逻辑固定）：

```text
trigger: router-dispatch-0903
  schedule: 每 60s（或与 team-relay-dispatch 同频）
  scan: relay.list({ status: "open" }) + relay.list({ status: "in_progress" })
  filter: 卡缺 industry 字段 或 architect_type == "generic" 且 input_context 非空
  for each card:
    industry = classify(card, registry.industries)   // 规则见 §3，纯函数
    architect_type = resolve_type(industry)          // registry 校验
    degraded = (industry != "generic") && !exists(domains/industry)
    if degraded: architect_type = "generic"
    relay_update(gid, { industry, architect_type, note: append(route info) })
    memory.store("route/<gid>", { industry, architect_type, degraded }, tags=[0903,route])
  幂等：重复扫描幂等，不做重复回填
```

实现要点：
- classify 是**确定性纯函数**（读 registry JSON + 卡字段），不调 LLM，保证可测试可审计；
- registry JSON 是唯一事实源：关键词增删只改 JSON，trigger 逻辑不动；
- 每次判定留痕 memory key `route/<gid>`（tags=[0903,route]），供审计与坐标系旁证；
- 与既有的 team-relay-dispatch 之间是**前级接线**：router 先补字段，dispatch 后投递。

## 5. 验收标准（这条 trigger 的 done 判据）

1. 新建一张无 industry 字段的接力卡（input_context 含「游戏数值」等关键词）→ 60s 内自动回填 industry=game；
2. 显式 `industry=finance` 的卡不被重判（幂等）；
3. 关键词多命中 → 取第一命中且 note 有歧义标注；
4. game 领域包删除后新建 game 卡 → industry=game + architect_type=generic + note 降级标注，任务不阻塞；
5. memory 出现 route/<gid> 留痕记录；
6. 全链路：回填后 team-relay-dispatch 将卡投递给 roster 中游戏专职/混合角色（若有注册）。

## 6. 与人工兜底的关系

- trigger 未配置/故障时，路由判定仍由 @架构·秘书 入口强制执行（0903 persona 硬规则），行为不退化；
- 人工判定与自动判定冲突：以显式 `industry=` 声明为准（优先级 1 高于一切）；
- 断点事实（trigger 卡住/判定异常）写进接力卡/Issue，不停在聊天。
