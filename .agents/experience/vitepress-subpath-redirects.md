---
name: VitePress 子路径部署的旧地址跳转
description: DOCS_BASE 生效但旧网址仍跳到域名根目录时，区分页面链接与静态重定向规则。
---

## Symptom

子路径构建的页面和图片已带前缀，但发布目录里的旧地址和跳转目标仍指向根路径。

## Cause

VitePress 按 `base` 生成页面链接，而 `assets/_redirects` 作为 publicDir 静态文件原样复制，不参与链接转换。

## Fix

根站保留原规则。子路径部署时，按托管平台要求同时调整发布副本里旧地址和目标地址的前缀；本地预览不等于平台执行了重定向。

## Verification

以 `DOCS_BASE=/deepseek-code/ npm run build` 构建，检查 `.vitepress/dist/desktop/usage/chat.html` 的站内链接和图片都有该前缀。`cmp assets/_redirects .vitepress/dist/_redirects` 确认两份规则相同，没有自动加前缀。
