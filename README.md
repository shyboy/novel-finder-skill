# novel-finder-skill

面向男频网文场景的找书 skill。它不是下载器，`V1` 只做三件事：理解口味、联网核验、返回官方入口。

## 这是什么

`novel-finder-skill` 用来处理 3 类核心请求：

1. 按口味推荐网文  
   例：`想看诡异修仙，压抑一点，别后宫，最好完结`
2. 按参考书找类似作品  
   例：`找类似《亏成首富从游戏开始》的书`
3. 按书名定位官方入口  
   例：`帮我找《道诡异仙》在哪看`

当前 `V1` 聚焦：

- 男频网文
- 起点 + 番茄
- 5 本默认推荐
- 官方入口优先
- 来源 route 分类

## 不做什么

这版明确不做：

- 模糊剧情反查书名
- 多平台大范围覆盖
- 盗版抓取
- 付费绕过
- 内置下载器
- 本地导入、清洗、EPUB 导出、个人书库

这些能力被留在后续私有扩展路线里，不混进 `V1`。

## 目录结构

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

## 核心行为

- 用户信息够用时，直接推荐
- 信息太少时，最多追问 1 个高价值问题
- 推荐默认返回 5 本
- 每本书包含：
  - title
  - author
  - platform
  - status
  - why it matches
  - one risk note
  - official entry URL
  - route type

## Route 类型

当前 skill 会把结果归进这些来源类型：

- `official_reading`
- `official_free_content`
- `authorized_download`
- `public_domain`
- `user_owned_file`
- `user_provided_allowed_url`
- `partial_preview`
- `unavailable`
- `unsupported_restricted`

其中 `V1` 真正承诺可直接返回的，是官方可读入口；其余类型主要用于说明边界和给后续扩展预留接口。

## 手动测试示例

显式调用时可以这样试：

```text
用 $novel-finder-skill 帮我找男频诡异修仙，压抑一点，别后宫，最好完结
```

```text
用 $novel-finder-skill 找类似《诡秘之主》的小说，但别太烧脑
```

```text
用 $novel-finder-skill 帮我找《道诡异仙》在哪看
```

## 相关文档

- 公开仓库只保留 skill 运行所需文件和项目说明。
- 设计 spec、实现计划、私有扩展草案不随这个独立仓库一起发布。

## 后续路线

后续如果继续做，建议按这个顺序扩展：

1. `core finder`
2. `local import / cleanup / EPUB`
3. `personal library`
4. `external tool routing`

## License

This repository is released under the MIT License.
