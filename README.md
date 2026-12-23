**中文** | [English](README.en.md)

# 🍅 番茄钟 Pomodoro Timer

一个简洁、零依赖的番茄工作法计时器网页应用：打开浏览器就能用，不需要安装、登录或构建。

**项目定位：** 零依赖前端工具型小应用，用于展示网页实现、交互细节与视觉一致；在作品集中作为「其他 / 前端能力」项目。

![番茄钟界面](preview.png)

**在线体验：** [打开番茄钟 →](https://sjiayi093-debug.github.io/pomodoro-timer/)

## 🎯 设计取舍

- 目标：做一个打开浏览器就能用的番茄钟，不安装 App、不登录、不需要后端。
- 纯 HTML / CSS / JavaScript 单文件 `index.html`：零依赖、无需构建，直接打开即可运行。
- 数据只保存在当前浏览器的 `localStorage`：不需要账号，但换设备不会同步，清掉浏览器数据会丢失。
- 功能做了减法：没有任务清单、统计报表和消息通知；只保留专注 / 短休息 / 长休息、环形进度、快捷键、主题和中英双语。

## ✨ 功能

- **三种模式**：专注（25 分钟）／短休息（5 分钟）／长休息（15 分钟），时长可在设置面板中自定义
- **SVG 环形进度条**：颜色随模式切换（专注暖橙、短休绿、长休蓝），并支持 5 套配色主题
- **控制按钮**：开始 / 暂停 / 重置，图标 + 中文说明直接显示在按钮上
- **键盘快捷键**：`Space` 开始 / 暂停，`R` 重置
- **自动流转**：倒计时结束自动切换下一阶段，每完成 4 次专注自动进入长休息
- **深色 / 浅色主题**切换，跟随系统偏好
- **中英双语**，所有文案集中管理，一键切换
- **数据持久化**：设置、主题、语言、今日专注次数均保存在 `localStorage`
- **响应式布局**：自适应全屏显示，桌面与移动端均可使用

## 🛠 技术栈

- 纯 HTML / CSS / JavaScript，**零依赖、无需构建**
- 单文件交付（`index.html`），语义化标签，CSS 变量管理主题

## 🚀 本地运行

直接用浏览器打开 `index.html`，或启动一个本地静态服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000/
```

## 🌐 在线体验

👉 [https://sjiayi093-debug.github.io/pomodoro-timer/](https://sjiayi093-debug.github.io/pomodoro-timer/)

由 GitHub Actions 在推送到 `main` 分支时自动部署到 GitHub Pages。

## 📁 项目结构

```
.
├── index.html               # 番茄钟单文件应用
├── preview.png              # README 预览截图
├── .nojekyll                # 禁用 Jekyll
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Pages 自动部署工作流
├── .gitignore
└── README.md
```

## ⚙️ 部署说明

- 纯静态站点，无构建步骤；workflow 把 `index.html` 复制到 `_site/` 后发布
- 推送到 `main` 分支后，GitHub Actions 自动部署到 GitHub Pages
- 仓库 Settings → Pages 中选择 **Source: GitHub Actions** 即可
