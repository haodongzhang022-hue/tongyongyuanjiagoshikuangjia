# gates.md · 行业门禁（模板）

> 定位：本行业特有的门禁组。通用门禁（评审 disposition/测试信号灯/交付确认）在主干，不重复写。

## 门禁组总览

| 门禁 id | 名称 | 判定标准 | 负责角色 | 灌坐标系时机 |
|---------|------|----------|----------|--------------|
| G-1 | _门禁名_ | _标准_ | _<域>·角色_ | _passed/rejected 时机_ |

## 门禁与主干坐标系的接法
- 每个门禁用 automation_coord_update 灌状态（queued/testing/passed/approved/rejected/unmapped）；
- 任一 rejected → block 禁止合并；缺口写回接力卡/Issue，不硬合；
- 门禁结果由完成方灌，保证坐标系反映真实状态。
