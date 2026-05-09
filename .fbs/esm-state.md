# esm-state.md

> FBS 书稿阶段状态机（Environment State Machine）

---

## 当前阶段

```
phase: S3_in_progress
```

---

## S3 进度

| 指标 | 数值 |
|------|------|
| 总章数 | 38章 |
| 已完成 | 22章（ch01-ch22） |
| 进行中 | 0章 |
| 待启动 | 16章（ch23-ch38） |
| 归档（旧版ch22-24） | 3章 |
| 累计字数 | 约67.4万字（ch01-ch22实测） |

---

## 阶段历史

| 日期 | 阶段 | 动作 |
|------|------|------|
| 2026-05-08 | S0_done | 完成 author-meta.md、术语锁定记录.md、character-registry.md、commitments.md |
| 2026-05-08 | S3_in_progress | ch01-ch22成文，约67.4万字 |
| 2026-05-08 | 大纲同步 | 按 outline-draft-v1.md 调整章节结构；归档旧版ch22-24 |

---

## 书稿基本信息

| 字段 | 值 |
|------|---|
| 书名 | 《从零到独立开发者：HarmonyOS NEXT应用开发实战》 |
| bookRoot | /Users/fanghua/WorkBuddy/harmonyos-next-book |
| 目标读者 | 完全零基础的小白 |
| 核心主张 | 能够开发鸿蒙应用，并且能够利用鸿蒙应用赚钱 |
| 目标字数 | 约62万字 |
| 大纲版本 | v1.0（outline-draft-v1.md） |

---

## S0 阶段完成项

- [x] `author-meta.md` — 作者画像、核心主张、目标读者、声音标签
- [x] `术语锁定记录.md` — 14个核心术语锁定
- [x] `character-registry.md` — 5个预制案例人物（小王、张姐、小林、老陈、小美）
- [x] `commitments.md` — 空承诺注册表，待 ch00 完成后填充

---

## 归档说明

> 2026-05-08 18:23 完成归档操作：
> - `archive-prev-version/[S3-Ch22] 分布式应用开发.md` — 归档（63,609字）
> - `archive-prev-version/[S3-Ch23] SDK与第三方服务集成.md` — 归档（60,667字）
> - `archive-prev-version/[S3-Ch24] 性能优化与调试.md` — 归档（32,208字）
>
> 大纲v1.0要求的新结构：
> - ch22: 原子化服务开发（待写）
> - ch23: 分布式能力（待写）
> - ch24: 项目准备——如何从零设计一个App（待写）
> - ch25-38: 后续章节（待写）

---

## 下一步

**S3 成文进行中**（22/38 章完成）：
- 当前：ch23 分布式能力
- 按 Part 6 → Part 7 → Part 8 → Part 9 → Part 10 顺序继续写作
- ch25-ch27 三个完整项目每个目标 2.5-3万字
- 完成后进入 S4 质检

---

*S0 门禁：author-meta 核心主张已填写，character-registry ≥ 5人，术语 ≥ 10条。全部达标。*
