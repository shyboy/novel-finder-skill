# novel-finder-skill

一个面向男频网文读者的 Codex skill，用来找书、找类似作品、定位官方阅读入口。

它的目标不是“列一堆热门书名”，而是把用户说不清的阅读口味翻译成可执行筛选条件，再返回少量、可解释、可核验的候选书。

## 适合什么场景

你可以这样问：

```text
用 $novel-finder-skill 帮我找男频诡异修仙，压抑一点，别后宫，最好完结
```

```text
用 $novel-finder-skill 找类似《亏成首富从游戏开始》的书，最好有游戏行业、反套路、轻松吐槽感
```

```text
用 $novel-finder-skill 帮我找《道诡异仙》在哪看
```

## 它会做什么

- 理解你的题材、气质、节奏、雷点和平台偏好
- 信息不够时，只追问 1 个关键问题
- 默认推荐 5 本书
- 优先核验起点和番茄官方入口
- 给每本书补一句匹配理由和一个风险提示
- 标记来源类型，例如官方可读、仅预览、不可用或受限

## 默认输出

推荐一本书时，通常会包含：

- 书名
- 作者
- 平台
- 连载或完结状态
- 为什么适合你
- 一个风险提示
- 官方入口链接
- route 类型

## 当前范围

V1 只承诺这几件事：

- 男频网文
- 起点和番茄
- 按口味推荐
- 按参考作品找类似书
- 按书名定位官方入口
- 返回结构化 route 字段，方便以后扩展

## 明确不做

- 不做盗版抓取
- 不绕过付费或版权限制
- 不承诺 TXT、EPUB 或全文下载
- 不把预览页说成完整可读来源
- 不承诺覆盖所有小说平台
- 不做“只记得剧情、忘了书名”的复杂反查

## 安装方式

把这个仓库放到 Codex 的 skills 目录里，例如：

```text
$CODEX_HOME/skills/novel-finder-skill/
```

目录结构应保持这样：

```text
novel-finder-skill/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── request-schema.md
    ├── response-contracts.md
    ├── source-route-taxonomy.md
    ├── platform-verification-notes.md
    └── private-extension-roadmap.md
```

重新打开会话或重载 Codex 后，可以显式调用：

```text
用 $novel-finder-skill 推荐几本类似《诡秘之主》的男频小说
```

## 文件说明

- `SKILL.md`：skill 的主入口和执行规则
- `agents/openai.yaml`：界面展示名称、简短说明和默认提示
- `references/request-schema.md`：如何理解用户需求
- `references/response-contracts.md`：推荐、定位、二次筛选的回复格式
- `references/source-route-taxonomy.md`：来源类型和边界说明
- `references/platform-verification-notes.md`：起点和番茄的信息核验规则
- `references/private-extension-roadmap.md`：后续私有扩展路线

## 后续路线

后续可以按这个顺序继续扩展：

1. 本地 TXT 或 HTML 导入
2. 文本清洗、分章和 EPUB 导出
3. 个人书库、阅读状态、评分和笔记
4. 与外部下载器或转换工具做显式路由

这些都不属于当前 V1 的承诺范围。

## License

MIT License
