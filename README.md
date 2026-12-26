# Minecraft Bug Clear Project (MBCP)

收集 Minecraft 的 bug，不依赖 Mojira 先行扫描；远古版本仅归档，现存版本比对后缺失才提。

## 目录
- `Bugs/`        现存可复现、待提/已提 Mojira（已提打 `标签: commit` + `Mojira-ID`）
- `LegacyBugs/`  远古版本，仅归档，永不提 Mojira
- `.github/workflows/committomojira.yaml`  提单工作流（人工 gate + 捐赠号 gate）

## md 格式
```
# 标题

内容

- 触发版本:
- 影响版本:
- 修复版本:
- 平台:
- 复现:
- Mojira: 无（待提）
- 标签:
```
已提交额外加：
```
- 标签: commit
- Mojira-ID: MC-xxxxxx
```

## 提单规则
- LegacyBugs/：仅归档，永不提 Mojira
- Bugs/：扫描后比对 Mojira（按 触发版本+现象+复现 内容近似匹配），无则提，有则补 Mojira-ID
- 捐赠号（MOJIRA_TOKEN）未配置前，Actions 仅扫描不提交
