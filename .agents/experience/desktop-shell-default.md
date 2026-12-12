---
name: 核对 Desktop 模型命令 Shell 的默认值
description: 设置截图中下拉框显示 bash、已保存状态却显示 brush 时，区分界面选项、执行端默认值和文档示例。
---

## Symptom

同一张通用设置截图的模型命令 Shell 显示 `bash`，下方保存状态却是 `brush (Built-in)`。若按下拉框写安装说明，会把 Git Bash 当成必装依赖。

## Cause

设置页的下拉列表只含外部 Shell，默认配置返回的 `brush` 没有对应选项。已保存状态独立显示后端解析出的程序和来源。手动终端还有自己的自动选择规则。

## Fix

通用设置文档分别写明模型命令、手动终端、可选项和已保存状态。安装页引用同一说明，不从截图首项推断运行时默认值。

## Verification

比对 `ShellSettings.tsx` 的选项和状态行、`shell_settings.rs` 的默认值和解析分支，以及现有英文截图。在独立临时数据目录执行 `dcl config set shell.toolDefault brush`，核对生成的 `config/settings.json` 中 `shell.toolDefault` 为 `brush`。没有修改产品。
