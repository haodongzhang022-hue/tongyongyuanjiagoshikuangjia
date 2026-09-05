# AGENTS.md — 通用架构师框架仓协作规则

## 定位
本仓是架构师体系的【统一框架单独库】（0903）。只存放框架部分，不存放任何行业私有内容。

## 硬规则（解耦）
1. **框架与行业分离**：本仓只演进框架机制（preset/registry/docs）；行业差异进各行业库的领域包，永不混入本仓。
2. **新增代替修改**：任何升级 = 追加新版本条目/新目录，禁止改写既有条目（registry 只追加不改 id）。
3. **注册表是唯一事实源**：industry-registry-0903.json / hybrid-registry-0903.json 与 docs/*.md 必须保持一致；改 JSON 同步改文档。
4. **主干上提**：领域包内发现「几乎所有领域都需要」的机制 → 上提本仓主干评审。
5. **模式随模式走**：preset persona 内的规则不复制进各项目 AGENTS.md。
6. **版本节奏**：注册表版本随模式版本走（0903.x）；领域包各自独立版本。

## 提交规范
- 语义化提交：feat/fix/docs/registry/refactor + 简述（如 `registry: 追加 industry id=xxx`）；
- 改动必须同步预设中的对应文件（本仓与 <dshHome>/.agent-presets/architect-common-team-0903/ 双写一致）。
