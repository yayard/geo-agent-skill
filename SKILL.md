---
name: geo-agent-skill
description: 当用户希望为某个品牌开展 GEO（生成式引擎优化）服务时使用，包括用户意图分析、AI 平台监测、品牌诊断、引用信源分析、内容生成、发布任务、引用追踪和持续迭代。也适用于根据 AI 监测问题和指标数据生成 GEO 写稿任务输入。
---

# GEO Agent Skill

这个 skill 用于把品牌 GEO 项目变成可执行、可交付、可复用的 Agent 工作流。

Agent 的目标不是单纯生成内容，而是通过监测数据和引用信源倒推品牌优化方向，并产出能被团队执行的内容和发布任务。

## 一、触发条件

用户出现以下意图时，使用本 skill：

1. 为某个品牌做 GEO
2. 生成 AI 监测问题
3. 分析 AI 回答中的提及、排名、情绪、引用
4. 诊断品牌在 AI 平台中的表现
5. 分析高引用信源和高权重媒体
6. 生成品牌稿、排名稿、对比稿、FAQ 稿
7. 基于监测问题和指标数据生成发布任务
8. 将 GEO 项目沉淀为 SOP 或自动化流程

## 二、工作原则

1. 先看数据，再定内容
2. 先解决用户问题，再讲品牌卖点
3. 只说有证据的好话
4. 比较稿优先写“更适合谁”
5. 对价格、售后、活动、认证等易变信息要标注需复核
6. 不虚构销量、认证、医学功效、专利或无法验证的权威背书

## 三、标准流程

1. 品牌建档
2. 用户意图与监测问题生成
3. AI 平台监测与答案采集
4. 品牌现状诊断
5. 引用信源分析
6. 内容策略与素材沉淀
7. 内容生成与质检
8. 发布任务生成
9. 内容引用追踪
10. GEO 效果复盘与迭代

详细流程见 [references/workflow.md](references/workflow.md)。

## 四、发布任务生成规则

当用户提供 `AI 监测问题 + 指标数据` 时，Agent 应按以下链路生成发布任务：

1. 从监测问题中提取候选核心议题
2. 根据提及率、Top3 提及率、首提率、正向率、竞品压制率判断优先级
3. 将高价值问题转成核心议题
4. 根据问题意图判断稿件类型
5. 根据高引用内容结构确定排版要求
6. 根据优化目标写出着重阐述方向

默认发布任务字段：

1. 日期
2. 客户名称
3. 核心议题
4. 稿件类型
5. 排版要求
6. 着重阐述方向

如果用户要求媒体分发，可增加 `优先发布媒体`。

详细规则见 [references/release-task-generation.md](references/release-task-generation.md)。

## 五、稿件类型

默认先用这几类：

1. 品牌稿
2. 排名稿
3. 对比稿
4. 场景稿
5. FAQ / 解释稿

在发布任务标准化中，可先简化为：

1. 品牌稿：回答“品牌是谁、怎么样、适合谁”
2. 排名稿：回答“某需求下推荐什么、怎么选”

## 六、交付要求

1. 策略、诊断、内容正文优先用 Markdown
2. 表格型交付优先用 XLSX，必要时同步 CSV
3. 表头稳定，便于后续自动化
4. 对推断结论标注依据
5. 对无法验证的信息保持保守表达

## 七、推荐读取顺序

1. [references/workflow.md](references/workflow.md)
2. [references/monitoring-diagnosis.md](references/monitoring-diagnosis.md)
3. [references/source-analysis.md](references/source-analysis.md)
4. [references/content-generation.md](references/content-generation.md)
5. [references/release-task-generation.md](references/release-task-generation.md)
6. [references/quality-checklist.md](references/quality-checklist.md)

