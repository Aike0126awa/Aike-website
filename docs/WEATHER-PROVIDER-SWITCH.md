# 天气组件更换记录

## 原因

原 `i.tianqi.com` iframe 即使传入透明背景参数，实际内容仍可能渲染白色底块。由于 iframe 跨域，主页 CSS 不能进入 iframe 内部修正背景，深色模式下会非常突兀。

## 修改

- 服务商由 `i.tianqi.com` 更换为 `widget.tianqiapi.com`。
- 保留免 Key、IP 自动定位和本地 HTML 测试能力。
- 使用 `color` 参数分别输出浅色和深色文字。
- 不使用 CSS `filter: invert()`，避免天气图标颜色失真。
- iframe 宽度改为响应式，最大宽度 560px，高度 32px。
