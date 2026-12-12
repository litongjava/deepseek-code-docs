---
name: CLI 设置面板筛选键与命令参数
description: 核对 /config 时，区分面板里的名称和筛选键、直接输入的子命令，以及 dcl config set 接受的键。
---

## Symptom

根据面板写出的 `/config memory.team on` 和 `/config knowledge on` 看起来合理，却不在直接命令接受的列表中。

## Cause

CLI 的 `settings_dialog.rs` 定义展示行和按键行为，`interactive_config.rs` 中的 `settings_menu` 另行解析直接输入。终端命令 `dcl config set` 还会由 `config.rs` 单独校验。

## Fix

把面板里的键写成“筛选键”，不要把它一律拼到 `/config` 后。记忆的直接命令以空格分隔，如 `/config memory team on`。项目知识可在面板切换，或在终端用 `dcl config set knowledge.enabled true`。

## Verification

逐行比对面板的 35 个名称和键，再检查直接命令的允许列表和记忆参数分支。在隔离数据目录用 `dcl config memory team on` 和 `dcl config set knowledge.enabled true` 设置后，`dcl config show` 返回的 `memory.team_enabled` 和 `knowledge.enabled` 均为 `true`。
