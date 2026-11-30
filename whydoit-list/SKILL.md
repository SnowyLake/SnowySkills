---
name: whydoit-list
description: Quickly collect and summarize inline WHY comments across a specified file, directory, module, or repository without modifying files or running a full staleness audit.
---

# whydoit-list

快速收集指定范围内的 `WHY:` 决策注释并按结构化清单呈现, 便于接手模块, 回顾既有边界或整理上下文. 本 skill 严格只读, 不修改任何文件, 也不自动扩展为深度腐败审计 (核验过期与冲突使用 `whydoit-audit`).

## 契约依赖

执行前获取 `whydoit` 核心契约 (若本会话已加载且未变化则直接沿用): 优先读取相邻路径 [SKILL.md](../whydoit/SKILL.md), 若不存在则按当前环境登记的 `whydoit` 技能路径加载. 两处均不可用时, 停止并提示先安装 `whydoit`, 不凭记忆重建规则.

## 范围与检索

1. 优先使用用户指定的文件, 目录, 模块或整个仓库; 未指定且范围不明确时先向用户澄清, 不默认缩窄为当前工作区未提交改动.
2. 在目标范围内精确检索注释中的全大写 `WHY:` 标记, 排除构建产物, 依赖目录与非注释字符串字面量.
3. 仅读取命中位置及识别锚点所需的最小上下文, 不为单纯收集而通读整个模块或追踪调用链.
4. 默认只收集带 `WHY:` 标记的注释; 若用户明确要求一并排查未标记的历史决策注释, 再补充列出疑似条目.

## 交付

说明检索范围与命中的 `WHY:` 总数, 按文件或模块分组呈现每条记录的精确位置 (文件路径与行号), 绑定的代码实体及核心决策要点. 未命中任何 `WHY:` 注释时如实说明.
