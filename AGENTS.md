# AGENTS.md —— AI 编码助手项目指南

> 本文件面向 AI 编码助手（Agent）。阅读本文件前，默认你对本项目一无所知。
> 项目语言：中文（简体）。所有文档、注释、元数据均以中文为主。

---

## 项目概览

本项目是一部**技术图书的源码仓库**，书名为：

> **《从零到独立开发者：HarmonyOS NEXT 应用开发实战》**

- **体裁**：面向零基础读者的手把手实战教程
- **总章数**：38 章，分 10 个部分（Part 1 ~ Part 10）
- **目标字数**：约 62 万字
- **已完成**：37/38 章（截至 2026-05-08），仅剩 ch38 待启动
- **核心技术栈**：HarmonyOS NEXT、ArkTS、ArkUI、AI 大模型接入
- **核心价值主张**：读者学完不仅能独立开发鸿蒙应用，还能将其变现——从零开始，赚到第一块钱。

### 10 大部分结构

| 部分 | 主题 | 章数 | 章节范围 |
|------|------|------|---------|
| Part 1 | 从零开始的编程世界 | 5 章 | ch01 ~ ch05 |
| Part 2 | 走进鸿蒙世界 | 3 章 | ch06 ~ ch08 |
| Part 3 | ArkTS 语言入门 | 3 章 | ch09 ~ ch11 |
| Part 4 | ArkUI 实战入门 | 5 章 | ch12 ~ ch16 |
| Part 5 | 鸿蒙核心能力 | 4 章 | ch17 ~ ch20 |
| Part 6 | 鸿蒙特色能力 | 3 章 | ch21 ~ ch23 |
| Part 7 | 完整项目实战 | 5 章 | ch24 ~ ch28 |
| Part 8 | 鸿蒙 + AI 大模型融合 | 5 章 | ch29 ~ ch33 |
| Part 9 | 应用发布与运营 | 3 章 | ch34 ~ ch36 |
| Part 10 | 独立开发者进阶 | 2 章 | ch37 ~ ch38 |

---

## 仓库结构

```
.
├── [S3-Ch01] 编程是什么——从想法到手机上的App.md
├── [S3-Ch02] JavaScript基础——你的第一门编程语言.md
├── ...（共 38 个章节文件）
├── [S3-Ch38] 打造个人开发者品牌.md
│
├── .fbs/                          # 书稿元数据与项目治理
│   ├── author-meta.md             # 作者画像、核心主张、目标读者
│   ├── chapter-status.md          # 章节台账：字数、状态、达标率
│   ├── outline-draft-v1.md        # 全书大纲 v1.0（756 行）
│   ├── outline-freeze.md          # 大纲冻结记录与变更流程
│   ├── commitments.md             # 对读者的承诺注册表
│   ├── character-registry.md      # 5 个预制案例人物（小王、张姐等）
│   ├── story-bank.md              # 全书穿插的真实案例/故事
│   ├── 术语锁定记录.md             # 14 个核心术语的标准写法
│   ├── material-library.md        # 参考素材清单
│   ├── esm-state.md               # 书稿阶段状态机（FBS ESM）
│   ├── host-capability.json       # WorkBuddy 宿主能力探测
│   ├── runtime-nudges.json        # 运行时提示
│   ├── file-growth-report.json    # 文件增长报告
│   ├── workbuddy-resume.json      # 会话恢复数据
│   ├── smart-memory/              # 会话记忆快照
│   ├── audit/                     # 审计日志
│   ├── governance/                # 治理数据
│   ├── index/                     # 索引数据
│   └── gates/                     # 门禁状态
│
├── .workbuddy/                    # WorkBuddy 会话记忆与 QC 报告
│   └── memory/                    # qc-lite 报告、会话摘要
│
├── archive-prev-version/          # 旧版章节归档
│   ├── README-归档说明.md
│   ├── [S3-Ch22] 分布式应用开发.md       # 约 63,609 字（已归档）
│   ├── [S3-Ch23] SDK与第三方服务集成.md   # 约 60,667 字（已归档）
│   └── [S3-Ch24] 性能优化与调试.md       # 约 32,208 字（已归档）
│
├── 全书质量巡检报告-20260508.md    # 全量质检报告
├── 参考资料.docx                   # 参考材料（Word 格式）
└── AGENTS.md                      # 本文件
```

---

## 文件命名约定

### 章节文件

- **格式**：`[S3-ChXX] 章节标题.md`
  - `S3` 表示当前处于 FBS 的 **S3 成文阶段**（Stage 3: 正文写作）
  - `ChXX` 为两位数字章节号，例如 `Ch01`、`Ch25`
  - 标题使用中文，与大纲保持一致
- **编码**：UTF-8
- **格式**：Markdown（GitHub Flavored Markdown 扩展）

### 元数据文件

- `.fbs/` 目录下的所有文件为 **FBS（Future Book System）框架** 使用的元数据
- 不要直接修改 `.fbs/` 中的 `.json` 文件，除非明确受用户指令
- `.fbs/*.md` 文件（如 `chapter-status.md`、`esm-state.md`）可在用户授权后手动更新

---

## 内容风格指南

### 语言与语气

- **主语言**：简体中文
- **语气**：亲切、鼓励型，像学长带学弟学妹
- **口吻**："我们来做"、"一步步跟着做"、"你一定能做到"
- **避免**：过于学术化、打击读者信心的表达

### 代码块规范

- ArkTS / TypeScript 代码块使用 ` ```typescript ` 标注
- 单行注释用 `//`，多行注释用 `/* */`
- 代码中保持英文标识符和 API 名称，**禁止**在代码中将变量名汉化
- 每个代码块后应有**代码解析**段落，解释关键行

### 术语规范（强制）

所有正文、代码注释、图表必须遵守 `.fbs/术语锁定记录.md` 中的标准。核心术语示例：

| 标准写法 | 禁用变体 |
|---------|---------|
| HarmonyOS NEXT | 鸿蒙NEXT、鸿蒙NEXT系统 |
| ArkTS | ArkTS语言、ArkTS框架 |
| ArkUI | ArkUI框架、ArkUI组件库 |
| UIAbility | UIAbility组件、Ability |
| DevEco Studio | DevEco、IDE |
| Stage模型 | Stage模式、FA模型 |
| 原子化服务 | 原子服务、Atomic Service |
| 应用卡片 | Service Widget |
| LazyForEach | forEach、普通循环 |

**首次出现规则**：每章首次提到术语时，必须用"术语（英文原文）"格式，如"声明式UI（ArkUI）"。

### 章节结构模板

每章建议包含以下结构：

1. **开篇引导**：用真实故事或问题引入（参考 `story-bank.md`）
2. **正文小节**：`## X.X 小节标题`
3. **代码示例**：带解析的 ArkTS 代码块
4. **本章成果**（强制）：每章结尾必须有，用一句话总结读者学到了什么
5. **常见问题 FAQ**（可选）：针对本章的答疑

---

## 质量巡检与门禁

### 质检脚本

项目使用 **FBS quality-auditor-lite** 进行自动化内容质检：

```bash
# 单章质检
NODE_OPTIONS="" node /Users/fanghua/.workbuddy/skills/fbs-bookwriter/scripts/quality-auditor-lite.mjs \
  --book-root /Users/fanghua/WorkBuddy/harmonyos-next-book \
  --inputs "目标章节.md" \
  --json

# 全量复检
NODE_OPTIONS="" node /Users/fanghua/.workbuddy/skills/fbs-bookwriter/scripts/quality-auditor-lite.mjs \
  --book-root /Users/fanghua/WorkBuddy/harmonyos-next-book \
  --inputs-file /tmp/fbs-chapters.txt \
  --json
```

### 质量指标

- **合格线**：7.5 / 10
- **检测维度**：
  - **S 层（句级）**：AI 奔放词检测（如"生态"、"维度"、"驱动"、"赋能"）、过度强度词（"非常"、"完全"、"高度"）、破折号密度
  - **P 层（段级）**：代码示例与正文比例（单章代码示例建议不超过 10 个，每个 20 行以内）
  - **C 层（章级）**：结尾是否有行动指引（"本章成果"）
  - **B 层（篇级）**：词汇密度（避免用词重复）

### 优先修复策略

- 🔴 高优先级：影响及格（得分 < 7.5）——清理 AI 奔放词、补充本章成果、精简代码示例
- 🟡 中优先级：接近及格线（6.9 ~ 7.3）——提升词汇密度、优化过渡段落
- 🟢 低优先级：已及格（≥ 7.5）——文笔润色、清理冗余表达

---

## 构建与输出流程

### 当前状态

本项目**没有传统的 package.json / Makefile / Cargo.toml** 等工程构建文件。它是一个纯 Markdown 书稿仓库，构建与输出依赖 **WorkBuddy 技能市场**中的插件：

- **DOCX 输出**：`minimax-docx` 或 `docx` 插件
- **PDF 输出**：`minimax-pdf` 或 `nano-pdf` 插件
- **PPTX 输出**：`pptx-generator` 或 `deck-generator` 插件

当前宿主环境中，`pptx`、`pdf`、`docx`、`xlsx` 插件处于 **missing** 状态，若用户需要导出，可能需要先安装对应插件。

### 手动构建建议

如需将书稿转换为可交付格式，优先路径：

1. **单章审校**：先通过 quality-auditor-lite 检查目标章节
2. **格式导出**：调用 WorkBuddy 对应 skill 将 Markdown 转为 DOCX / PDF
3. **术语一致性检查**：使用全局搜索确认术语锁定记录中的标准写法无违规

---

## 测试策略

本项目没有单元测试 / 集成测试。"测试"指**内容质量测试**：

1. **自动化质检**：运行 `quality-auditor-lite.mjs` 生成 JSON 报告
2. **人工复核**（G 门禁）：
   - 事实核查（数据、日期、版本号）
   - 版权核查（引用、图片来源）
   - 承诺兑现率（正文中的承诺是否在后续章节兑现）
3. **术语扫描**：全局搜索禁用变体，确保全部替换为标准写法
4. **链接/截图有效性**：环境搭建、API 申请等实操章节中的外部链接需定期验证

---

## 安全与合规考量

- **API Key 安全**：ch30（申请大模型 API）和项目实战章节中，所有示例代码中的 API Key 必须使用占位符（如 `'YOUR_API_KEY_HERE'`），**禁止**提交真实密钥
- **隐私政策合规**：ch35（应用上架流程）涉及隐私政策模板，需注明"模板仅供参考，请根据实际情况调整"
- **版权材料**：引用官方文档、第三方 SDK 时，需注明出处；图片素材需确认可商用
- **广告变现合规**：ch36（应用运营与商业化）中提到的广告平台（穿山甲、优量汇）需提醒读者遵守平台政策和当地法律法规

---

## 关键约束与红线

1. **大纲冻结**：`outline-freeze.md` 已锁定 v1.0。如需修改大纲，必须走变更流程（记录变更 → 说明原因 → 用户确认 → 更新冻结记录）
2. **章数下限**：全书不少于 35 章
3. **实战占比**：Part 7（项目实战）不少于总字数 25%
4. **AI 融合完整性**：Part 8（ch29-ch33）必须完整覆盖，不得删除
5. **变现闭环**：Part 9-10 必须包含实际变现方法，不得仅停留在技术层面
6. **禁止直接修改 `.fbs/*.json`**：这些文件由 FBS 运行时自动生成

---

## 人物与故事资源

全书使用 5 个预制人物作为案例主角，定义在 `.fbs/character-registry.md`：

- **小王（王浩然）**：22 岁大学生，零基础，代表核心读者
- **张姐（张丽华）**：40 岁个体老板，完全不懂技术，想自己做 App
- **小林（林志鹏）**：28 岁前端工程师，想转鸿蒙赛道
- **老陈（陈伟强）**：32 岁技术博主，想做独立开发者变现
- **小美（李小美）**：26 岁产品经理，想做副业

**使用规则**：
- 正文示例优先使用小王和张姐
- 代码注释使用小王的视角
- 每个项目必须回答"这个 App 能赚钱吗？怎么赚？"
- 所有示例必须有真实场景，禁止凭空捏造需求

---

## 常用操作速查

| 操作 | 命令 / 路径 |
|------|------------|
| 查看章节状态 | `.fbs/chapter-status.md` |
| 查看大纲 | `.fbs/outline-draft-v1.md` |
| 查看术语标准 | `.fbs/术语锁定记录.md` |
| 查看人物设定 | `.fbs/character-registry.md` |
| 查看故事案例 | `.fbs/story-bank.md` |
| 运行单章质检 | `node .../quality-auditor-lite.mjs --inputs "章节.md" --json` |
| 查看全量质检报告 | `全书质量巡检报告-20260508.md` |
| 查看归档说明 | `archive-prev-version/README-归档说明.md` |

---

## 联系与上下文

- 本书由 AI 辅助撰写，用户（作者）拥有最终决策权。
- 所有修改以用户本轮口述为准；若与磁盘状态冲突，先向用户确认再改稿。
- 用户可随时说「继续上次」「加载记忆」「重置记忆」来触发记忆恢复/重置流程。

---

*AGENTS.md 版本：v1.0*  
*基于项目实际内容生成，生成时间：2026-05-09*
