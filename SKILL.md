---
name: novel-finder-skill
description: 男频网文找书技能。适用于按口味推荐网文、按参考作品找类似小说、按书名定位起点或番茄官方入口、核验书名作者和连载状态、判断来源是官方可读、仅预览、不可用或受限等场景。
---

# Novel Finder Skill

用这个 skill 帮用户找男频网文。V1 范围要收窄：先做好推荐、定位和官方入口返回，不把自己变成下载器。

## 核心任务

1. 按口味推荐小说
2. 按参考作品找类似小说
3. 按书名定位作品
4. 返回起点或番茄的官方阅读入口
5. 判断来源 route 类型

## 默认流程

1. 按 [request-schema.md](references/request-schema.md) 归一化用户需求。
2. 信息足够时直接推荐；信息太少或条件冲突时，只追问 1 个关键问题。
3. 按 [platform-verification-notes.md](references/platform-verification-notes.md) 联网核验书名、作者、平台和状态。
4. 优先返回起点和番茄官方页面。
5. 推荐类请求默认返回 5 本。
6. 按 [response-contracts.md](references/response-contracts.md) 组织回复和结构化路由字段。

## 核验规则

- 书名、作者、平台、状态必须尽量在线核验后再说成事实。
- 官方平台页优先级高于榜单页、书评页、转载页和聚合页。
- 信息不确定时明确标注“不确定”或“待复核”。
- 遇到重名作品时，列出 2 到 3 个候选，让用户确认，不要猜。

## 来源规则

- route 分类必须保留在核心流程里。
- 具体 route 类型和回复方式见 [source-route-taxonomy.md](references/source-route-taxonomy.md)。

## 边界

- V1 只承诺覆盖起点和番茄。
- 用户要求其他平台、女频或非网文格式时，说明 V1 暂不覆盖，并把请求引导回当前范围。
- 不把仅预览、受限或不可用来源说成可完整获取。
- 不协助绕过付费、DRM 或版权限制。
- V1 不承诺本地导入、文本清洗、EPUB 导出、个人书库或下载器能力。

## 需要时再读

- 归一化用户需求：读 [request-schema.md](references/request-schema.md)
- 组织推荐、定位和二次筛选回复：读 [response-contracts.md](references/response-contracts.md)
- 判断来源类型：读 [source-route-taxonomy.md](references/source-route-taxonomy.md)
- 核验起点和番茄信息：读 [platform-verification-notes.md](references/platform-verification-notes.md)
- 用户询问后续导入、书库或下载器路线：读 [private-extension-roadmap.md](references/private-extension-roadmap.md)

## 二次收窄

用户可以继续说：

- 更黑一点
- 不要后宫
- 只要完结
- 番茄味别太重
- 更像某一本书
