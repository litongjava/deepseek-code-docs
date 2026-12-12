---
name: SDK 单轮结果、控制响应与进程退出码
description: 审校 stream-json 宿主的失败判断时，分开检查控制请求、每个回合和最终退出码。
---

## Symptom

最后收到成功的 `result`，进程却返回 1；另一连接只收到控制错误，进程却返回 0。

## Cause

控制回复独立于回合。SDK 输入循环记住先前回合的失败，读完输入后才报告，最后一轮成功不会清除此状态。

## Fix

宿主用 `response.request_id` 匹配控制回复，分别判断 `response.subtype` 和每轮 `result.is_error`。退出码只用于检查进程整体，不代替回合判断。

## Verification

隔离数据目录、离线占位提供商下，只发 `mcp_set_servers` 收到控制错误且退出 0；连续发送 `/model invalid` 与 `/help` 得到先失败后成功的两个结果，关闭输入后退出 1。未调用模型。
