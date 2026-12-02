# 领英冷启动 Skill

给外贸人的领英内容助手。不是让你「多发帖」，是帮你先搞清楚 **Profile 哪里让人不敢回你**，再给能直接复制去发的东西。

---

## 安装

复制这一行，丢给任何支持 Agent Skills 的 AI 助手（Claude Code / Codex / Cursor / OpenCode 等）：

```bash
npx skills add joyewang0-gif/Skill-LinkedIn-Post-Creator
```

装好后对它说一句就能触发：

> 用领英冷启动 skill，帮我看看我的领英主页

---

## 它到底做什么

分四条路线，按你的阶段走，不硬套模板：

| 路线 | 你现在的情况 | 它给你什么 |
|---|---|---|
| **A** | 有主页，但没人回 | Profile 逐条诊断 + 可直接替换的改写版 |
| **B** | 主页刚建，还是空的 | 从 0 搭 Headline / About / 经历 |
| **C** | 主页还行，不知道发什么 | 从可查证据 + 你的现场素材出选题 |
| **D** | 有选题，写不出来 | 「故事型 / 分析型」两条路径出中英文稿 |

**核心原则：**

- 不做人群抓取、不做批量加人 —— 会触发领英风控，收益抵不上代价
- 每条诊断必须**指到原文** + 说清后果，不给你「建议优化」这种废话
- 出的稿子过一遍**去 AI 味检查表**，不是把逻辑捋齐就交差

---

## 目录

```
skills/linkedin-coldstart/
├── SKILL.md                  主流程（四条路线 + 报告格式）
└── reference/
    ├── reading-profile.md    怎么读一个公开主页
    ├── writing-structure.md  出稿结构与两种叙事路径
    ├── anti-ai-checklist.md  去 AI 味终检表
    ├── industry-sources.md   行业数据源清单
    ├── data-sources.md       需求与贸易数据源
    └── account-ops.md        账号运营与连接请求
```

`SKILL.md` 是入口，`reference/` 是按需加载的细则 —— Agent 只在走到那一步时才读，不占上下文。

---

## 适合谁

- 刚开始做领英，不知道 Profile 该怎么写
- 发了很久，曝光和回复都很差
- 想写但写不出来，或者写出来自己都觉得像 AI

不适合：想要「一键群发 500 个连接」的人。

---

## 一句话

**这个 skill 的价值不在 AI 会不会写，在踩过的坑和判断被写进去了。**

---

## English

A LinkedIn cold-start coach for export salespeople. It reads a public profile, diagnoses what makes buyers scroll past, then produces publishable posts in English and Chinese — with an anti-AI-tone pass at the end.

```bash
npx skills add joyewang0-gif/Skill-LinkedIn-Post-Creator
```

---

## 装不上？

- Node 版本要 ≥ 22.20.0（`node -v` 查）
- 仓库必须公开
- 想只装这一个 skill：加 `--skill linkedin-coldstart`
- 想全局可用（跨项目）：加 `-g`
