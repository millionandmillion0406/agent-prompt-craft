# 压缩前后对比

## 优化前 (~350 行)

```markdown
# gist — 视频内容蒸馏工具

> **⚡ 启动必读：**
> 1. 先读 `FACTS.md` 获取项目最新状态和配置
> 2. 运行 `python -c "..."` 检索记忆

## 为什么这个项目很棒

1. **1200+ 平台** — B站、抖音、YouTube、小红书……没有它搞不定的
2. **不只是转文字** — DeepSeek AI 结构化蒸馏，拆出模型、原则、案例、步骤
3. **画面也能看** — 可选视觉分析，图文也能读
4. **代码质量高** — 单文件 400 行，逻辑清晰，易维护
5. **文档完善** — README / SKILL.md / CLAUDE.md 全齐

## 快速上手

```bash
# 检索记忆
python memory_system.py
python -c "from memory_system import MemorySystem; ..."

# 分析视频
cd /path/to/gist
pip install yt-dlp openai-whisper torch funasr
DEEPSEEK_API_KEY="your-key" python gist.py <视频链接>
```

## 用户期待你做的

用户扔链接过来，你跑 gist → 读分析结果 → 跟用户深入讨论。
不要只丢文本，要主动分析、提问、联系已有知识。
```

问题：
- "为什么这个项目很棒" → 自夸，对行为无影响
- "用户期待你做的" → 模型训练时已经知道，属于"教它做人"
- 快速上手里的命令引用了不存在的模块名
- 有效信息分散在长篇里

---

## 优化后 (31 行)

```markdown
# gist — 视频内容蒸馏工具

## 启动必读

每次启动先走这两步：

```bash
# 1. 读配置
cat FACTS.md

# 2. 过一遍关键事实
python -c "from memory import Memory; m=Memory(); print(f'{m.count()}条记忆'); [print(f'  {k} → {m.recall(k)}') for k in ['邮箱','GitHub','抖音','DeepSeek','投稿']]"
```

## 干活前的习惯

- **先查有没有现成的**：动手前看看 GitHub 上有没有类似项目
- **做完想一想**：每个环节有必要吗？尽量简化

## 干活

```bash
# 分析视频
DEEPSEEK_API_KEY="你的key" python gist.py "<链接>"

# 爬抖音图文
python douyin_note.py "<链接>"

# 查记忆
python -c "from memory import Memory; print(Memory().recall('关键词'))"
```
```

变化：
- 去掉自夸和常识提醒 → -70%
- 启动步骤精简到 2 步 → 不会忘
- 核心命令 3 条，每条一个场景 → 直接复制
- 只保留真正有价值的行为约束（先查现成的、简化）
