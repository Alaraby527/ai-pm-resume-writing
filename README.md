# ai-pm-resume-writing

ZCode 技能（Skill）：**AI 产品经理简历写作 SOP**。让 AI Agent 读完即可独立为候选人完成 AI 产品经理（AI 应用/Agent、AI 增长、AI 策略/商业化三个方向）简历的撰写、诊断与多版本定制。

## 能做什么

- **JD 解析**：三步挖词法（硬技能/软技能/业务场景）+ 词频统计 + JD-证据映射表
- **简历诊断**：五级匹配 + HR 10-15 秒扫读逻辑，输出匹配度评分、核心缺口、改写优先级
- **经历挖掘**：先判 C/B/G 端 → 搜该端常用指标 → 对照资料 → 与候选人确认；结果倒推法（痛点 → 业务指标 → 过程指标 → 三条动作）
- **逐模块撰写**：校招六模块范式；每段经历固定为「标签行 + 工作概述 + 1 个小标题 + 3 条带标签的动作 + 结果产出（默认 3 个业务指标）」，不拆多项目
- **多版本定制**：按三大投递方向调整叙事主线与内容取舍
- **质量把关**：五条红线 + 常见误区 + 29 项成稿自检清单

## 内置铁律（安全底线）

- 不虚构、不篡改、不"合理推测"任何数据；原数据零改动
- 基于已有简历/模板改写时，**只改文字不动版式**
- 关键词必须埋进经历证据，禁止在自我评价里空喊能力

## 示例数据说明

仓库内所有案例的公司名、项目名、指标数字均为**虚构或已脱敏**，`A`~`F` / `M` / `N` / `P` / `Q` / `X` 为占位符。示例数值只示意写法，不代表任何真实项目数据，也不作为行业基准引用。

## 目录结构

```
ai-pm-resume-writing/
├── SKILL.md                              # 工作流程 + 七条铁律 + 结果倒推法 + 采集清单
└── references/
    ├── capability-and-jd.md              # 能力模型、关键词库、JD 解析
    ├── metrics-by-segment.md             # C/B/G 端指标库与数据确认流程
    ├── mining-and-writing.md             # 结果倒推法、STAR/XYZ、逐模块规范与正反例
    ├── versions-and-diagnosis.md         # 匹配诊断、多版本策略
    └── redlines-and-checklist.md         # 红线、避坑、29 项自检清单
```

## 安装

将本仓库克隆为 ZCode 技能目录下的同名文件夹：

```bash
# 用户级（所有项目可用）
git clone https://github.com/Alaraby527/ai-pm-resume-writing.git ~/.zcode/skills/ai-pm-resume-writing

# 或项目级（仅当前项目可用）
git clone https://github.com/Alaraby527/ai-pm-resume-writing.git <project>/.zcode/skills/ai-pm-resume-writing
```

## 使用

在 ZCode 中直接用自然语言发起即可自动触发，例如：

- "帮我按这个 JD 改一下简历，岗位是 AI 产品实习生"
- "这是我现在的简历，帮我看看投 AI 增长方向缺什么"
- "严格按这份模板帮我填内容，版式别动"

也可以显式调用：`/ai-pm-resume-writing <需求>`。

## 来源

整理自《AI 产品经理简历写作 SOP 指南》v1.0（2026-08）。案例均已脱敏泛化，不含任何候选人个人真实信息。
