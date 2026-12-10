# 组织智能体｜资料库模块前后台交互原型与需求评审方案

本项目包含「组织智能体 · 资料库模块」的**用户前台交互原型**、**知识库管理后台原型**以及**含 9 条实录有声视频的 PRD v6.0 评审方案**，支持通过 GitHub Pages 直接在线展示与跨端联动演示。

## 在线展示入口

- **门户总览页（推荐入口）**：[`index.html`](./index.html)（开启 GitHub Pages 后访问 `https://zoezhang-ry.github.io/SuperA/`）
- **用户前台原型**：[`materials-prototype-lite.html`](./materials-prototype-lite.html)
- **治理后台原型**：[`materials-admin-prototype.html`](./materials-admin-prototype.html)
- **需求评审方案 v6.0（含 9 条有声交互视频）**：[`组织智能体_资料库模块产品需求评审方案_v6.0_含演示视频.html`](./组织智能体_资料库模块产品需求评审方案_v6.0_含演示视频.html)

## 核心特性

1. **前后台跨端同源实时联动**：基于统一 `localStorage` 状态键（`agy_kb_p0_v8`），前台贡献提交/解析报错、后台审批/标签改合删/同义词修改均可实时互通。
2. **完整 P0 功能闭环**：
   - 前台：首页全局搜索工作台（范围选择 + `个人资料 关键词` 前缀识别 + 片段高亮 + 右侧预览抽屉）、个人类目与定期 AI 分页治理、单文件 A4 仿真阅读与唯一 AI 助手、组织资料可搜索多选标签筛选与实时指向收藏。
   - 后台：三级角色权限联动菜单、组织架构自动建库与物理分片扩容、左原件右敏感词扫描单级审批、本库标签多选与「本库维护（AI巡检）」弹窗（影响面强预警 + 3 条分页后台 AI 治理）、三步重切分纠错与同义词词典。
3. **内置 9 条实录有声演示视频**：评审方案内嵌 `H.264 + AAC` MP4 视频与页内/弹窗自由缩放（40%~200%）及全屏播放器。

## 启用 GitHub Pages 在线展示

若仓库尚未开启 Pages，请在 GitHub 仓库页面执行一次设置：
`Settings` -> `Pages` -> `Build and deployment` 选择 `Deploy from a branch` -> 分支选 `main` / 目录选 `/ (root)` -> `Save`，等待约 1 分钟即可通过 `https://zoezhang-ry.github.io/SuperA/` 访问。
