# Aike-website
一个以 **KDE Konsole 终端窗口** 为视觉风格的个人主页，使用原生 HTML、CSS 和 JavaScript 编写，无需安装依赖或进行构建。
页面包含个人信息、常用链接、友情链接、可拖动和缩放的终端窗口、根据访客公网 IP 自动定位的天气组件，以及支持自动播放的音乐播放器。

## 功能特点
- KDE Plasma / Konsole 风格界面
- 自动跟随系统深色或浅色模式
- 桌面端窗口拖动、缩放与点击置顶
- 移动端和小屏幕响应式布局
- 根据访客公网 IP 自动显示所在城市天气（无需 API Key）
- 右下角音乐播放器（移动端自动固定在底部），支持封面展示、自动播放、默认 50% 音量、进度拖动、单曲循环与收起模式
- 纯静态项目，无框架、无构建步骤
- 可直接部署到 GitHub Pages、Cloudflare Pages 或任意静态网站服务

## 技术栈
- HTML5
- CSS3
- 原生 JavaScript
- Fira Code 字体
- TianqiAPI 天气小组件

## 项目结构
```text
Aike-website/
├── index.html
├── README.md
├── favicon.ico
├── css/
│   ├── FiraCode.css
│   └── nutssss.css
├── img/
│   ├── bg.png
│   ├── head.png
│   └── ...
├── music/
│   ├── 01 - 星降る海.mp3
│   └── Folder.jpg
└── docs/
    ├── WEATHER-SETUP.md
    └── WEATHER-PROVIDER-SWITCH.md
```

## 本地运行
这是一个纯静态项目，可以直接双击打开 `index.html`。
如果你想查看正式部署环境的效果，可以在项目目录启动本地 HTTP 服务进行多设备测试：
```bash
python3 -m http.server 8000
```
然后访问：
```text
http://127.0.0.1:8000/
```
Windows 也可以使用：
```powershell
py -m http.server 8000
```

## 个性化修改
### 修改网页标题和简介
编辑 `index.html`：
```html
<title>Aike | 一个热爱计算机的咸鱼</title>
<meta name="description" content="你的网页简介">
```
### 修改个人信息
在 `index.html` 中找到：
```html
<div class="meBox-title">
    <p>I'm Aike</p>
</div>
```
以及：
```html
<div class="meBox-text">
    <p>一个计算机系的孤独大学生</p>
    <p>喜欢音游、Apex、我的世界等</p>
</div>
```
替换成自己的内容即可。

### 修改头像和背景
- 头像：`img/head.png`
- 页面背景：`img/bg.png`
- 网站图标：`favicon.ico`
也可以在 `css/nutssss.css` 中修改对应路径：
```css
:root {
    --bg-image: url(../img/bg.png);
}
.headPhoto {
    background: url(../img/head.png);
}
```

### 修改社交链接
在 `index.html` 的 `./links.sh` 区域修改：
```html
<ul class="ul">
    <li><a href="https://github.com/你的用户名" target="_blank">GitHub</a></li>
    <li><a href="你的抖音链接" target="_blank">DouYin</a></li>
    <li><a href="你的哔哩哔哩链接" target="_blank">BiliBili</a></li>
</ul>
```

### 修改音乐播放器曲目
将音频文件和封面图放入 `music/` 目录（如果部署在 Cloudflare Pages，请注意单个文件不要超过 **25 MiB**，建议使用 320 kbps MP3 等格式），然后在 `index.html` 底部的 `setupMusicPlayer()` 中修改 `TRACK` 配置：
```js
var TRACK = {
    title: "星降る海",
    artist: "Aqu3ra / 月見ヤチヨ(cv.早見沙織) / 超かぐや姫！",
    album: "超かぐや姫！",
    durationFallback: 253.44,
    audioSegments: ["music", "01 - 星降る海.mp3"],
    coverSegments: ["music", "Folder.jpg"]
};
```

## 天气组件
天气显示使用：
```text
https://widget.tianqiapi.com/
```
当前特点：
- 不需要 API Key
- 不传入 `city` 时，根据访客公网 IP 自动定位
- 使用 iframe，不受普通跨域请求限制
- 根据 `prefers-color-scheme` 切换深色和浅色文字
主要参数在 `index.html` 底部的 `setupWeatherTheme()` 中配置：
```js
var params = new URLSearchParams({
    style: "tv",
    skin: "pitaya",
    align: "left",
    color: isDark ? "EFF0F1" : "272727",
    fontsize: "16",
    paddingtop: "0"
});
```
需要固定城市时，可以加入：
```js
city: "上海"
```
详细说明见：
- [`docs/WEATHER-SETUP.md`](./docs/WEATHER-SETUP.md)
- [`docs/WEATHER-PROVIDER-SWITCH.md`](./docs/WEATHER-PROVIDER-SWITCH.md)

## 深色与浅色模式
主题使用系统设置自动切换：
```css
@media (prefers-color-scheme: dark) {
    :root {
        /* 深色主题变量 */
    }
}
```
主要颜色变量位于 `css/nutssss.css` 顶部，可以统一修改个人卡片、终端窗口、文字和链接颜色。

## 浏览器兼容性
建议使用较新的浏览器：
- Chrome / Chromium
- Microsoft Edge
- Firefox
- Safari
天气内容由第三方服务提供。如果天气接口暂时不可用、访客使用代理或服务无法识别其公网 IP，天气可能无法正确显示。

## 更新日志

### 2026-12-04
- 新增右下角音乐播放器（移动端固定在屏幕底部），支持专辑封面、曲目信息、进度控制、单曲循环、默认 50% 音量及自动播放（含首次交互解锁回退）
- 将背景音乐转为 320 kbps MP3，适配 Cloudflare Pages 单文件 25 MiB 限制并优化加载速度
- 新增友情链接列表并修正链接地址
- 更新页面背景图与 README 文档

## 许可说明
本仓库目前未附带开源许可证。在添加许可证前，默认保留项目代码和素材的相关权利。
项目中使用的第三方字体、图片和天气服务，分别遵循其原作者或服务提供方的使用条款。
