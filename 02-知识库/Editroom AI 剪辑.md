---
tags: [视频剪辑, MCP, 学习中]
---

# Editroom AI 剪辑

通过本地 MCP 服务器（`editroom`）让 AI 直接操作视频时间线。

## 核心工作流
1. `import_media` 导入素材并测量真实时长与帧率
2. 主轨（V1/A1）精剪口播，切除停顿与重复
3. 副轨（V2）叠加空镜 B-Roll，顶轨（V3）加关键词大字标题
4. 音乐轨（A2）放 BGM 并将人声段压低至 `-18dB`
5. 进阶功能：自动字幕（`set_captions`）、电影感调色（`list_looks` / `set_grade`）、变速（`set_speed`）

## 相关笔记
- [[2026-12-03]]
- [[Obsidian 极简工作流]]
