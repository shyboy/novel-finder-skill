# 来源 Route 分类

找到一本书后，用这个文件判断应该怎样向用户描述来源。

## Route 类型

- `official_reading`：官方阅读入口
- `official_free_content`：官方免费内容
- `authorized_download`：官方或授权下载
- `public_domain`：公版或明确公开授权内容
- `user_owned_file`：用户自己拥有的本地文件
- `user_provided_allowed_url`：用户提供且允许处理的链接
- `partial_preview`：只能预览部分内容
- `unavailable`：没有确认到可用入口
- `unsupported_restricted`：受限或不适合自动处理

## V1 行为

- `official_reading`：返回官方入口链接
- `official_free_content`：说明可读范围，后续私有扩展可考虑处理
- `authorized_download`：说明这是未来扩展方向，V1 不执行下载
- `public_domain`：说明这是未来扩展方向，V1 不处理导出
- `user_owned_file`：说明本地导入是未来私有扩展能力
- `user_provided_allowed_url`：说明用户授权链接处理是未来私有扩展能力
- `partial_preview`：标记为仅预览
- `unavailable`：说明未确认到可用入口
- `unsupported_restricted`：说明来源受限或不适合自动处理

## 硬规则

不要把仅预览、受限或不可用来源描述成完整可获取。
