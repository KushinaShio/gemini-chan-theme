<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Gemini娘 Theme Logo" />
</p>

<h1 align="center">Gemini娘 · Antigravity Theme Plugin</h1>

<p align="center">
  融合 <strong>Gemini娘（小基米 / 哈基米）</strong> 拟人设定的 Antigravity 双模式（Dark + Light）UI 主题插件。
</p>
<p align="center">
  人类注释：只有这一行注释是人类写的，其余内容由Gemini 4 Neon自动完成。
</p>
---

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
└── assets/
    ├── logo.svg                   # 插件图标
    ├── home-dark.jpg              # Dark 模式首页插画
    ├── home-light.jpg             # Light 模式首页插画
    ├── chat-dark.svg              # Dark 模式对话背景（动态 SVG）
    ├── chat-column-dark.svg       # Dark 模式阅读栏流光边线（动态 SVG）
    ├── chat-light.svg             # Light 模式对话背景（动态 SVG）
    └── chat-column-light.svg      # Light 模式阅读栏流光边线（动态 SVG）
```

## 安装方法（macOS / Windows 通用）

将本仓库（除 `.git` 外的所有文件，或直接克隆整个目录）放到 Antigravity 的全局插件目录中即可，**无需针对系统做任何修改**：

> **注意**：请直接复制或克隆整个目录，不要仅用符号链接指向外部图片文件（壁纸校验要求资源文件位于插件目录内部）。

### macOS / Linux

```bash
git clone <你的仓库地址> ~/.gemini/config/plugins/gemini-chan-theme
```

或从本地仓库复制：

```bash
mkdir -p ~/.gemini/config/plugins/gemini-chan-theme
cp -R plugin.json themes assets ~/.gemini/config/plugins/gemini-chan-theme/
```

### Windows (PowerShell)

```powershell
git clone <你的仓库地址> "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

或从本地仓库复制：

```powershell
$dst = "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item -Recurse -Force plugin.json, themes, assets $dst
```

## 启用主题

1. 在 Antigravity 中打开 **Plugins / Customizations**，进入 **Gemini娘** 插件详情页（如刚复制完未自动刷新，重启一次客户端即可）。
2. 在 **Themes** 卡片下方点击 **Apply** 应用主题。
3. 随时可在 **Settings > Appearance > Preset** 中切换其他预设或恢复为 `Default`。
