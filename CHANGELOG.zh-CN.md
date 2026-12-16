---
changelogVersion: 1
plugin: "visduo_kimi-request-guard"
version: "1.1.6"
locale: "zh-CN"
---
# Changelog

## [1.1.6]

### Added

- Messages 支持 `tool_choice.type` 为 `tool` 并指定已声明的工具名。

## [1.1.5]

### Changed

- 所有 Kimi 系列不再校验 `temperature` 的取值，客户端传什么就透传什么。
- K3 的 Chat Completions、Responses 和 Messages 支持 `none` 推理强度，客户端不传时仍默认补 `max`。

## [1.1.4]

### Changed

- 在 Chat Completions、Responses、Messages 和 Gemini 接口上，正文为空的消息在发往 Kimi 之前就会被拒绝，错误信息会指出消息位置和角色。
- 长工具调用历史里的空正文改写合并成一次 `messages` 替换，几百条工具调用的请求也不会超出网关 512 条操作的限额。
- 按 Moonshot flavored JSON Schema 子集校验 `type`，Kimi 原本会返回 `not a valid moonshot flavored json schema` 的 schema 现在会在本地被拒绝并指出路径。

### Fixed

- 不带 `tool_calls` 的 assistant 消息如果正文为空，不再透传到上游；此前 Kimi 会返回 `a message has empty content, please check the conversation history and retry`。
- 带 `tool_calls` 的 assistant 消息如果正文是 `null`、缺失或空白文本块，会改写为 `""`；客户端用 `content: null` 保存工具调用历史时不再被上游拒绝。
- 历史含内联媒体、改写操作超出网关限额时，返回明确的拒绝原因，不再以 `invalid_effect` 让实例失败。
- `properties` 里某个属性的 schema 不是对象时会被拒绝，Kimi 同样会以 flavored schema 错误返回。
