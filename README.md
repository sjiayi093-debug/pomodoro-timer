# 🍅 番茄钟 Pomodoro Timer

一个简洁、零依赖的番茄工作法计时器网页应用，单文件即可运行，支持深浅色主题与中英双语。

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
- 单文件交付（`pomodoro.html`），语义化标签，CSS 变量管理主题

## 🚀 本地运行

直接用浏览器打开即可：

```bash
open pomodoro.html
```

或启动一个本地静态服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000/pomodoro.html
```

## 🌐 在线预览

本项目通过 GitHub Pages 自动部署：

**https://&lt;你的 GitHub 用户名&gt;.github.io/pomodoro-timer/**

> 部署由 `.github/workflows/deploy.yml` 在推送到 `main` 分支时自动完成。

## 📁 项目结构

```
.
├── index.html           # 站点首页（与 pomodoro.html 完全一致的副本）
├── pomodoro.html        # 主应用（单文件，全部 HTML/CSS/JS）
├── pomodoro-site/
│   └── index.html       # 与 pomodoro.html 同步的站点副本
├── .nojekyll            # 禁用 Jekyll，静态文件直接发布
├── .github/
│   └── workflows/
│       └── deploy.yml   # GitHub Pages 自动部署工作流
└── README.md            # 仅作为仓库说明，不作为网站首页
```

## ⚙️ 部署说明

- 纯静态站点，构建步骤仅为将 `pomodoro.html` 复制为 `index.html`
- 推送到 `main` 分支后，GitHub Actions 自动发布到 GitHub Pages
- 仓库 Settings → Pages 中选择 **Source: GitHub Actions** 即可
