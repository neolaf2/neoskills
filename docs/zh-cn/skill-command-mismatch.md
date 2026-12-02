# 内置技能与 v0.4 命令体系不一致：问题记录与建议

> 说明：本文档由社区贡献者 Raymond-Lao 在 C5A GitHub 入门挑战中阅读仓库后发现的问题。
> 目的是帮助维护者和用户避免按内置技能的说明执行时报错。文中所有结论均可通过仓库内文件复核。

## 一句话问题

仓库当前版本是 **v0.4.1**（`pyproject.toml`、`CLAUDE.md`），但 `skills/` 下两个内置技能仍然引用 **v0.2 时代的命令和配置路径**，用户照着技能说明操作会遇到"命令不存在 / 文件找不到"的报错。

## 证据对照

### 1. `skills/bank-status/SKILL.md`

技能要求 Agent 读取以下文件：

| 技能里写的路径 | v0.4 实际结构 | 结论 |
|---|---|---|
| `~/.neoskills/registry.yaml` | `~/.neoskills/config.yaml` | 文件不存在 |
| `~/.neoskills/state.yaml` | 无对应文件 | 文件不存在 |
| `~/.neoskills/LTM/mappings/targets/` | `~/.neoskills/config.yaml` 中的 `targets` 段 | 路径不存在 |

技能末尾建议的快捷命令：

| 技能里写的命令 | v0.4 README 的 CLI Reference | 结论 |
|---|---|---|
| `neoskills scan` | 不存在 | 命令已移除 |
| `neoskills import from-target --all` | 不存在 | 命令已移除 |
| `neoskills embed --target` | 不存在 | 命令已移除 |

v0.4 中对应的现行命令是：`neoskills tap <url>`、`neoskills list`、`neoskills install <id>`、`neoskills link <id>`、`neoskills doctor`。

### 2. `skills/skill-dedup/SKILL.md`

| 技能里写的内容 | v0.4 实际情况 | 结论 |
|---|---|---|
| 技能库路径 `~/.neoskills/LTM/bank/skills/` | tap 路径 `~/.neoskills/taps/<name>/skills/` | 路径已变更 |
| `neoskills embed --target claude-code-user` | 已改为 `neoskills install` / `neoskills link` | 命令已移除 |
| `neoskills import from-target claude-code-user --skill` | 已改为 `neoskills tap` | 命令已移除 |

## 影响

这是典型的"文档漂移"问题：代码本身没有 bug，但 Agent 按技能说明执行时会：

1. 读取不存在的配置文件，得到空结果；
2. 调用不存在的 CLI 命令，直接报错退出；
3. 向用户给出错误的操作建议。

由于 `SKILL.md` 是 Agent 决定是否以及如何使用技能的唯一入口，这类过期说明比代码 bug 更难排查——用户往往以为是自己的安装出了问题。

## 建议修复（供维护者参考）

1. **更新两个技能的 `SKILL.md`**：把旧路径换成 v0.4 的 `config.yaml` / `taps/`，把旧命令换成 `tap / install / link / list`。
2. **加入 CI 校验**：扫描所有 `SKILL.md` 中出现的 `neoskills <subcommand>`，检查该子命令是否在 `src/neoskills/cli/main.py` 中注册。命令被删除或改名时让检查失败，避免再次漂移。
3. **给内置技能补 `ontology.yaml`**：目前两个技能都是 L0（只有 `SKILL.md`），与项目倡导的渐进式丰富不一致；补上 L1 元数据可作为 dogfooding 示范。
4. **版本号同步检查**：`pyproject.toml` 与 `src/neoskills/__init__.py` 已是 0.4.2（提交 `7c4dada`），但 `CLAUDE.md` 开头仍写 "Current version: 0.4.1"。建议在 CI 中校验文档里的版本号与代码一致。

## 复核方式

- `README.md` → Installation / Quick Start / CLI Reference 章节
- `CLAUDE.md` → Project Structure / Key Design Decisions / Version Management
- `skills/bank-status/SKILL.md` 与 `skills/skill-dedup/SKILL.md` 原文
- `src/neoskills/cli/main.py` → 实际注册的命令

---

贡献者：Raymond-Lao ｜ 日期：2026-12-02
