---
name: VitePress 中文锚点核对
description: 构建通过但文内链接跳不到中文、带标点或显式 ID 的标题时，如何核对实际锚点。
---

## Symptom

从 MCP 服务页点击内置 brush 的链接会打开设置页，但没有定位到该小节。仅构建站点没有发现错误。

## Cause

链接省略了全角括号和斜杠对应的分隔符。VitePress 先做 NFKD 规范化，再用连字符替换成组的特殊字符；数字开头加下划线，重名标题追加数字，显式 ID 取代自动生成的 ID。

## Fix

使用渲染后的标题 ID `内置-brush-rust-posix-bash-shell`，并用 `npm run check` 在构建前核对站内锚点。

## Verification

用构建产物中所有标题的 ID 生成临时链接，确认检查器接受；故意使用错误的中文和显式 ID 时检查器返回非零。生产预览中从 MCP 页点击链接，核对地址片段与目标标题 ID 一致。
