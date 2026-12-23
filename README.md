<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Gemini娘 Theme Logo" />
</p>

<h1 align="center">Gemini娘 · Antigravity Theme Plugin</h1>

<p align="center">
  融合 <strong>Gemini娘（小基米 / 哈基米）</strong> 拟人设定的 Antigravity 双模式（Dark + Light）UI 主题插件。
</p>
<p align="center">人类注释：只有这一行注释是人类写的，其余内容由Gemini 4 Neon自动完成。</p>

---

## 界面预览

> 以下为基于本主题真实配色 Token（`themes/*.json`）与内置壁纸资源（`assets/*`）渲染的 Antigravity UI 效果示意图。

### 首页与对话界面对比（Dark vs Light）

<table>
  <thead>
    <tr>
      <th align="center">🌙 星夜 Dark（<code>gemini-chan-dark</code>）</th>
      <th align="center">☀️ 晴空 Light（<code>gemini-chan-light</code>）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="docs/preview-home-dark.png" alt="星夜 Dark 首页界面示意图" width="100%" /><br />
        <sub><strong>首页视图（Home）</strong> · 暗夜极光插画自然渐隐 + 毛玻璃欢迎胶囊</sub>
      </td>
      <td align="center">
        <img src="docs/preview-home-light.png" alt="晴空 Light 首页界面示意图" width="100%" /><br />
        <sub><strong>首页视图（Home）</strong> · 晴空白云插画自然渐隐 + 清透高对比控件</sub>
      </td>
    </tr>
    <tr>
      <td align="center">
        <img src="docs/preview-chat-dark.png" alt="星夜 Dark 对话与语法高亮示意图" width="100%" /><br />
        <sub><strong>对话视图（Chat）</strong> · 动态星轨背景 + 粉/金流光阅读栏边线 + 语法高亮</sub>
      </td>
      <td align="center">
        <img src="docs/preview-chat-light.png" alt="晴空 Light 对话与语法高亮示意图" width="100%" /><br />
        <sub><strong>对话视图（Chat）</strong> · 晴空星轨背景 + 莓粉/琥珀金边线 + 语法高亮</sub>
      </td>
    </tr>
  </tbody>
</table>

### 双模式配色与语法高亮总览

<p align="center">
  <img src="docs/preview-palette.png" alt="星夜 Dark 与晴空 Light 双模式配色色卡" width="100%" />
</p>

<details>
<summary>点击展开查看首页插画原图（<code>assets/home-dark.jpg</code> / <code>assets/home-light.jpg</code>）</summary>
<br />
<table>
  <tr>
    <td align="center"><img src="assets/home-dark.jpg" alt="Dark 模式首页原图" width="100%" /><br /><sub>星夜 Dark 原图</sub></td>
    <td align="center"><img src="assets/home-light.jpg" alt="Light 模式首页原图" width="100%" /><br /><sub>晴空 Light 原图</sub></td>
  </tr>
</table>
</details>

## 视觉特色

- **双模式配套预设（`Gemini娘`）**：一套预设名同时提供 **星夜 Dark** 与 **晴空 Light** 两套方案，自动随应用深浅外观切换。
  - **星夜 Dark (`gemini-chan-dark`)**：深靛蓝夜空底色（`#101222`）+ 极光蓝紫主色（`#8B7CFF`）+ 蔷薇粉 / 鎏金异色瞳高光。
  - **晴空 Light (`gemini-chan-light`)**：云朵白裙底色（`#F8F9FF`）+ 晴空星靛紫主色（`#5B4CE6`）+ 莓粉 / 琥珀金高对比度点缀。
- **专属首页二次元插画 (`wallpapers.home`)**：深浅双版配套 Gemini娘 插画（蓝紫粉渐变长发、双丸子头、猫耳与猫尾、粉/金异色瞳、四芒星发饰），人物构图位于右上区域，底部自然融入界面底色。
- **柔和动态对话壁纸 (`wallpapers.chat` & `wallpapers.chatColumn`)**：手写矢量 SVG 星轨、闪烁四芒星、极简猫耳暗纹与贴合正文阅读栏两侧的粉/金流光边线，防拉伸变形，且完整支持系统 `prefers-reduced-motion` 减少动态效果设置。
- **可读性校准**：所有正文、主按钮、内联代码、链接、状态色与代码注释均按 WCAG AA 对比度校准，同时内置 Strong contrast 强对比度变体。

## 目录结构

```text
gemini-chan-theme/
├── plugin.json                    # 插件清单
├── themes/
│   ├── gemini-chan-dark.json      # 星夜 Dark 主题
│   └── gemini-chan-light.json     # 晴空 Light 主题
├── assets/
│   ├── logo.svg                   # 插件图标
│   ├── home-dark.jpg              # Dark 模式首页插画
│   ├── home-light.jpg             # Light 模式首页插画
│   ├── chat-dark.svg              # Dark 模式对话背景（动态 SVG）
│   ├── chat-column-dark.svg       # Dark 模式阅读栏流光边线（动态 SVG）
│   ├── chat-light.svg             # Light 模式对话背景（动态 SVG）
│   └── chat-column-light.svg      # Light 模式阅读栏流光边线（动态 SVG）
└── docs/
    ├── preview-home-dark.png      # Dark 首页 UI 示意图
    ├── preview-home-light.png     # Light 首页 UI 示意图
    ├── preview-chat-dark.png      # Dark 对话与代码高亮示意图
    ├── preview-chat-light.png     # Light 对话与代码高亮示意图
    └── preview-palette.png        # 双模式核心色与语法高亮色卡
```

## 安装方法（macOS / Windows 通用）

将本插件放到 Antigravity 的全局插件目录中即可，**无需针对系统做任何修改**：

> **注意**：请直接复制、解压或克隆整个目录，不要仅用符号链接指向外部图片文件（壁纸校验要求资源文件位于插件目录内部）。

### 方式一：下载 Release 压缩包（推荐）

前往 [Releases](https://github.com/KushinaShio/gemini-chan-theme/releases) 下载最新版本的 `gemini-chan-theme-v*.zip`，解压后将 `gemini-chan-theme` 目录放入：
- **macOS / Linux**：`~/.gemini/config/plugins/gemini-chan-theme`
- **Windows**：`%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme`

### 方式二：Git 克隆安装

#### macOS / Linux

```bash
git clone https://github.com/KushinaShio/gemini-chan-theme.git ~/.gemini/config/plugins/gemini-chan-theme
```

#### Windows (PowerShell)

```powershell
git clone https://github.com/KushinaShio/gemini-chan-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

## 启用主题

1. 在 Antigravity 中打开 **Plugins / Customizations**，进入 **Gemini娘** 插件详情页（如刚复制完未自动刷新，重启一次客户端即可）。
2. 在 **Themes** 卡片下方点击 **Apply** 应用主题。
3. 随时可在 **Settings > Appearance > Preset** 中切换其他预设或恢复为 `Default`。
