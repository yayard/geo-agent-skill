# GEO Agent Skill

一个面向 Agent 平台复用的 GEO（生成式引擎优化）服务技能包。

它把一次品牌 GEO 项目的完整工作过程抽象为可执行流程：从品牌建档、AI 监测、品牌诊断、引用信源分析，到内容策略、发布任务生成和效果迭代。

## 适用场景

当 Agent 需要帮助团队完成以下任务时，可以使用本技能：

1. 为品牌搭建 GEO 闭环流程
2. 根据关键词、官网、AI 推荐和流量数据生成 AI 监测问题
3. 分析 AI 平台回答中的提及、排名、情绪和引用来源
4. 基于监测指标做品牌现状诊断
5. 分析高引用信源，沉淀高引用文章结构和内容素材
6. 生成品牌稿、排名稿、对比稿、FAQ 稿等内容任务
7. 根据 AI 监测问题和指标数据生成发布任务表
8. 将项目沉淀为 SOP、模板和自动化流程

## 目录结构

```text
geo-agent-skill/
  SKILL.md
  README.md
  agents/
    openai.yaml
  references/
    workflow.md
    monitoring-diagnosis.md
    source-analysis.md
    content-generation.md
    release-task-generation.md
    quality-checklist.md
  templates/
    ai_monitoring_questions.csv
    ai_answer_collection.csv
    brand_diagnosis_metrics.csv
    source_analysis.csv
    release_tasks.csv
  examples/
    prompt-examples.md
```

## 最小输入

推荐至少提供以下信息：

1. 品牌名
2. 行业或品类
3. 核心产品或服务
4. 竞品列表
5. 重点 AI 平台
6. 品牌资料、监测数据或信源明细

如果资料不完整，Agent 可以先基于现有数据完成对应阶段，并明确哪些结论属于推断。

## 核心输出

1. AI 监测问题库
2. AI 回答采集表
3. 品牌现状诊断报告
4. 引用信源分析报告
5. 高引用内容特征素材库
6. 内容策略与首批选题
7. 发布任务表
8. 迭代复盘建议

## 使用方式

把本目录作为 Agent 平台的 skill、tool instruction、system prompt reference 或知识库导入即可。

推荐 Agent 先读取 `SKILL.md`，再按任务需要读取 `references/` 下的专项文档。

