# Window1 天气组件

当前使用 TianqiAPI 的网页小组件：

```text
https://widget.tianqiapi.com/
```

## 特点

- 不需要 API Key。
- 不传 `city` 参数时，由服务端按照访客公网 IP 自动选择城市。
- iframe 方案不受浏览器 CORS 限制。
- 支持本地直接打开 `index.html`。
- 通过 `color` 参数适配系统深色和浅色模式。
- 背景保持透明，不再出现上一版天气网组件的白色矩形。

## 当前参数

```text
style=tv
skin=pitaya
align=left
fontsize=16
paddingtop=0
```

页面脚本会根据 `prefers-color-scheme` 设置：

```text
浅色模式：color=272727
深色模式：color=EFF0F1
```

不配置 `city`，以保留 IP 自动定位。

## 固定城市

需要固定城市时，可在 `index.html` 的 `URLSearchParams` 中添加：

```js
city: "上海"
```

添加后将不再按照访问者 IP 自动定位。
